# Guía de estudio: IncidentApp

*Hecha a partir de tu código real (app Android + Flask en PythonAnywhere + MySQL). Examen: martes 24 de noviembre.*

## 1. El proyecto en un minuto

```
Celular (app Android, Java)
   |  Retrofit (HTTP + JSON)
   v
Flask en PythonAnywhere  (https://usatapp.pythonanywhere.com/)
   |  PyMySQL
   v
MySQL (empresas, usuarios, sucursales, activos_ti, incidentes, historial_estados, fotos_incidente, notificaciones_log...)

Servicios extra:  Firebase (push)  ·  Google Maps + GPS  ·  ML Kit (escáner QR)  ·  Room (base local en el celular)
```

**Idea clave:** el sistema es **multiempresa**. Cada usuario pertenece a una empresa (`id_empresa`) y el servidor filtra TODO por esa empresa, tomándola del token. Un usuario nunca ve datos de otra empresa.

**Roles (en la app):** Administrador, Técnico, Solicitante. Existe un cuarto, *Administrador General*, que solo usa el panel web (`templates/admin_general.html`) para gestionar empresas; no usa la app.

## 2. Mapa de archivos de Android

Carpeta base: `app/src/main/java/com/example/py_damb2026ii/`

### Arranque y sesión

| Archivo | Qué hace |
| --- | --- |
| `application/UsatApplication` | Se ejecuta primero al abrir la app. Crea el canal de notificaciones `incidentes`. |
| `SplashActivity` | Pantalla animada (3,5 s). Si hay token guardado va a `MainActivity`, si no a `LoginActivity`. |
| `LoginActivity` | Valida campos, llama a la API, guarda la sesión, registra el token FCM. |
| `MainActivity` | Contenedor de todo: barra inferior, banner offline, botón +, control de roles, abre el detalle desde una notificación. |
| `util/SesionHelper` | Cierra sesión cuando el token vence (error 401): borra caché, token FCM y vuelve al login. |

### Pantallas (Fragments)

| Archivo | Pantalla | Quién la ve |
| --- | --- | --- |
| `IncidentListFragment` | Lista con filtros, buscador y refresco | Todos (cada uno ve lo suyo) |
| `AddIncidentFragment` | Formulario de nuevo incidente (fotos, QR) | Solicitante (botón +) |
| `IncidentDetailFragment` (2490 líneas, el más grande) | Detalle, historial, SLA, fotos, cambio de estado, asignar técnico, QR, «Cómo llegar» | Todos, con botones distintos por rol |
| `MapFragment` | Mapa de sucursales y técnicos | Solo Administrador |
| `AlertsFragment` | Lista de notificaciones guardadas | Todos |
| `ProfileFragment` | Mi perfil + cerrar sesión | Todos |
| `BranchListFragment`, `AddBranchFragment`, `AddCollaboratorFragment` | Gestión de sucursales y colaboradores | Solo Administrador |
| `AdminReportsFragment` | Reportes y métricas con gráficos y fechas | Solo Administrador |

### Capas de datos

| Carpeta | Contenido |
| --- | --- |
| `Interface/JCPyAnyApi` | **Todos los endpoints** de Retrofit en un solo archivo. |
| `model/` | Clases `Requ...` (lo que se envía) y `Rpta...` (lo que responde el servidor). |
| `network/` | `IncidentEntry`, `SucursalEntry`, `NotificacionEntry`...: objetos que usa la interfaz. |
| `repository/IncidentRepository` | Decide si leer de Room o de la API, registra incidentes y sincroniza los pendientes. |
| `viewmodel/IncidentListViewModel` | Estados de la lista (LOADING, SUCCESS...). |
| `local/` | **Room**: `AppDatabase`, entidades y DAOs. |
| `util/` | `SlaHelper` (semáforo), `NetworkMonitor` (conexión), `QrHelper` (escáner), `RefrescoPeriodico` (timer), `WaveView` (animación del splash). |
| `MyFirebaseMessagingService` | Recibe las notificaciones push. |
| `UbicacionTecnicoService` | Servicio GPS del técnico (primer plano). |

### Archivos de recursos importantes (`res/`)

| Archivo | Para qué |
| --- | --- |
| `navigation/nav_graph.xml` | Lista de pantallas (Fragments) y el argumento `id_incidente` del detalle. |
| `layout/fragment_*.xml` | El diseño de cada pantalla. `fragment_incident_list.xml` ↔ `FragmentIncidentListBinding`. |
| `layout/usat_incident_card.xml` | La tarjeta de cada incidente en la lista. |
| `values/strings.xml` | Aquí está `dominioWS` = la URL del servidor. Si cambias de servidor, cambias esta línea. |
| `values/colors.xml`, `themes.xml` | Colores y tema. |
| `AndroidManifest.xml` | Permisos (internet, ubicación, notificaciones), Activities, servicios, la clave de Maps. |
| `app/build.gradle.kts` | Dependencias (Retrofit, Room, Firebase, Maps, Glide, ML Kit). |
| `app/google-services.json` | Conecta la app con tu proyecto Firebase. |

**View Binding:** en vez de `findViewById`, el código usa `binding.nombreDelId`. El nombre sale del `android:id` del XML. Para cambiar un botón: busca su id en el XML y luego `binding.ese_id` en el Java.

## 3. Arranque y sesión (SharedPreferences)

La sesión vive en un archivo llamado `USAT_SP` (SharedPreferences, guarda pares clave-valor en el celular).

| Clave | Qué guarda |
| --- | --- |
| `TOKEN_JWT` | El token. Si no está vacío, hay sesión. |
| `USER_ROLE` | Administrador, Técnico o Solicitante. Controla qué ve cada uno. |
| `USER_NAME` | Nombre visible. También se usa como identificador del caché Room. |
| `USER_ID`, `USER_ID_SUCURSAL`, `USER_SUCURSAL_NOMBRE` | Datos del usuario. |
| `FCM_TOKEN` | Token de notificaciones de este celular. |
| `PENDING_INCIDENT_ID` | Incidente al que ir si tocaron una notificación sin tener sesión. |

**Cerrar sesión** (`MainActivity.salir()` y `SesionHelper`): avisa al servidor que borre el token FCM, borra el token en Firebase, limpia el caché de historial, hace `prefs.edit().clear()`, detiene el servicio GPS y abre `LoginActivity` borrando la pila de pantallas (`FLAG_ACTIVITY_CLEAR_TASK`).

## 4. Login paso a paso

Archivo: `LoginActivity.java`, dentro de `binding.nextButton.setOnClickListener`.

1. Si ya hay `TOKEN_JWT` guardado, salta directo a `MainActivity` (por eso no pide login cada vez).
2. **Validación local:** si usuario o contraseña están vacíos muestra «Ingresa usuario y contraseña» y **no llama a la API**.
3. Deshabilita el botón y cambia el texto a «Ingresando...» (estado *Loading*).
4. Crea un `RequAuth` con `username` y `password` y llama a `api.auth(req)` (POST `/auth`).
5. Respuesta:
   - **401** → «Correo o contraseña incorrectos».
   - **403** → «Tu cuenta no tiene permiso».
   - **500 o más** → «El servidor no está disponible».
   - Sin internet (`onFailure`) → «No se pudo conectar».
   - **Éxito** → guarda token, rol, nombre, id y sucursal en SharedPreferences.
6. Lanza `sincronizarPendientes` (envía incidentes guardados offline), pide el token FCM a Firebase y lo registra en el servidor, y abre `MainActivity`.

**En el servidor** (`flask_app.py`): `authenticate()` busca el usuario por correo, comprueba que esté `activo` y compara la contraseña con `check_password_hash` (en la BD se guarda el hash, nunca la contraseña). Flask-JWT genera el token; `respuesta_auth` agrega al JSON el objeto `user` con el rol. El token dura 30 días (`JWT_EXPIRATION_DELTA`).

**Detalle que te pueden preguntar:** la app **no decodifica** el JWT; lee el rol del campo `user.rol` de la respuesta y lo guarda en `USER_ROLE`. Y el header que se envía es `Authorization: JWT <token>` (no `Bearer`), porque la librería usada es Flask-JWT.

## 5. Navegación y control por rol

`MainActivity` aloja un `NavHostFragment` y usa `nav_graph.xml`. La pantalla de inicio es `IncidentListFragment` (`startDestination`).

- **Barra inferior personalizada** (no es BottomNavigationView): botones `navIncidents`, `navMap`, `navManagement`, `navReports`, `navProfile`. Mapa, Gestión y Reportes se ponen `GONE` si el rol no es Administrador (`esAdministradorEmpresa`).
- `addOnDestinationChangedListener` decide en cada cambio de pantalla: qué botón se resalta, si se ve la toolbar o la barra inferior, el título, y si aparece el **botón + (FAB)**. El FAB solo se muestra en la lista y solo si el rol es Solicitante.
- Navegar a otra pantalla: `navController.navigate(R.id.AddIncidentFragment)`. Con argumento (detalle): `Bundle args` con `id_incidente`.

| Rol | Qué ve en la app |
| --- | --- |
| Solicitante | Sus incidentes, botón +, detalle de solo lectura, alertas, perfil. |
| Técnico | Solo los incidentes asignados a él; en el detalle: Cambiar estado, Verificar equipo (QR), Cómo llegar. |
| Administrador | Todos los de su empresa; en el detalle: asignar técnico, cambiar prioridad, cerrar o reabrir; además Mapa, Gestión (sucursales y colaboradores) y Reportes. |

**Importante:** el control por rol se hace en **dos sitios**. En la app (mostrar u ocultar botones) y en el servidor (cada endpoint revisa `current_identity.rol`). El servidor es el que realmente protege.

## 6. La capa de red (Retrofit)

- **`JCPyAnyApi`** es una interfaz: cada método es un endpoint. `@POST("auth")`, `@GET("api_obtenerIncidentes")`, `@PUT("api_cambiarEstadoIncidente/{p_id}")`, etc. Parámetros: `@Header` (token), `@Path` (en la URL), `@Body` (JSON), `@Multipart` + `@PartMap` + `@Part` (formulario con fotos).
- Cada llamada hace: `new Retrofit.Builder().baseUrl(getString(R.string.dominioWS)).addConverterFactory(GsonConverterFactory.create()).build().create(JCPyAnyApi.class)`. Gson convierte JSON a clases Java y viceversa.
- `call.enqueue(new Callback<>() {...})` ejecuta en segundo plano; `onResponse` y `onFailure` regresan en el hilo principal. `execute()` es la versión síncrona (solo se usa dentro del Repository, en un hilo aparte).

**Formato de respuesta del servidor (siempre igual):**

```
{ "code": 1, "data": {...}, "msge": "mensaje" }
```

`code = 1` éxito, `code = 0` error de validación (con `msge` explicando), `code = -1` excepción del servidor. Por eso en la app se ve siempre `response.isSuccessful() && body.getCode() == 1`.

**Manejo del 401:** si cualquier llamada devuelve 401 (token vencido), se llama `SesionHelper.cerrarSesionPorVencimiento()`.

## 7. Lista de incidentes (el flujo MVVM completo)

Es la **única pantalla que usa la arquitectura completa** Fragment → ViewModel → Repository → Room/Retrofit.

1. `IncidentListFragment.onResume()` llama `cargar()`: sincroniza pendientes y luego `viewModel.cargarIncidentes(token, userCacheId)`.
2. `IncidentListViewModel` pone el estado en `LOADING` y llama a `IncidentRepository.cargarIncidentes`.
3. **Repository (primero Room, luego API):**
   - Lee Room (`incidenteDao().getIncidentesPorUsuario`) y los pendientes offline. Si hay datos, los devuelve ya con `isFromCache = true`.
   - Llama a la API. Si responde bien: `deleteByUsuario` + `insertAll` en Room y devuelve datos con `isFromCache = false`.
   - Si la API falla: devuelve lo que había en caché con un mensaje de error.
4. El ViewModel traduce eso a un **estado** (`LOADING, SUCCESS, ERROR, EMPTY, MODO_CACHE, AUTH_EXPIRED`) y publica la lista en `LiveData`.
5. El Fragment **observa** el `LiveData` (`observe(getViewLifecycleOwner(), ...)`): al llegar datos los guarda en `datos` y llama a `filtrar()`.

**Filtros (se hacen en el celular, no en el servidor):** `filtroEstado`, `filtroPrioridad` y el buscador. `filtrar()` recorre `datos` y deja los que cumplan los tres a la vez; luego `adapter.updateData(salida)`. Si no queda ninguno muestra «No hay incidentes para mostrar» o «No hay coincidencias con los filtros». El buscador revisa título, descripción, código e id.

**Qué ve cada rol lo decide el servidor** (`api_obtenerIncidentes`): Técnico `id_tecnico = yo`, Solicitante `id_solicitante = yo`, Administrador todos los de su empresa.

**Refresco:** swipe para actualizar (`SwipeRefreshLayout`) y cada 30 s automático (`RefrescoPeriodico(30000, ...)`, que usa un Handler; se detiene en `onPause`).

**Adapter:** `IncidentCardRecyclerViewAdapter` infla `usat_incident_card.xml`, pinta prioridad, estado y semáforo SLA por cada fila, y al tocar abre el detalle con `id_incidente`.

## 8. Registro de un incidente

Archivo: `AddIncidentFragment.insertarIncidente()`.

**Validaciones en la app:**

| Qué | Cómo |
| --- | --- |
| Título y descripción | Si alguno está vacío: Snackbar «Complete el título y la descripción» y no envía. |
| Categoría y prioridad | Son Spinners (siempre tienen un valor). Prioridad «Media» por defecto; si el texto contiene Alta o Baja, la cambia. |
| Categoría «Otro» | El texto adicional se añade a la descripción. |
| Fotos | Máximo **2** (`MAX_FOTOS`), cada una comprimida a máximo **5 MB** (`comprimirFoto`). Cámara o galería. |
| Doble envío | El botón se deshabilita y cambia a «Enviando...». |

**QR:** botón «Escanear» → `QrHelper.escanearQr` (ML Kit, ver sección 12) → `consultarActivoQR(codigo)` → GET `api_obtenerActivoQR/{codigo}`. Si existe, guarda `idActivoSeleccionado` y muestra el nombre. Sin internet, guarda el texto del QR en `codigoQrPendiente` («se validará al sincronizar»).

**Envío:** `IncidentRepository.registrarIncidente` arma un multipart (`titulo, descripcion, categoria, prioridad, id_sucursal, id_activo` + partes `fotos`) y llama POST `api_registrarIncidente`. Éxito → Snackbar «Incidente registrado correctamente».

**Validaciones en el servidor** (`api_registrarIncidente`): solo rol Solicitante; título y descripción obligatorios; categoría y prioridad dentro de los valores permitidos; máximo 2 fotos; cada foto: extensión JPG/JPEG/PNG/WEBP, no vacía, máximo 5 MB y **se comprueba el contenido real del archivo** (firma de bytes), no solo la extensión. El código del ticket (`INC-0001`...) se genera por empresa con una tabla contador bloqueada (`FOR UPDATE`) para que no se repita.

**Detalle que te pueden preguntar:** el servidor **ignora la sucursal que manda la app** y usa la sucursal de la cuenta del solicitante (`current_identity.id_sucursal`). Si la cuenta no tiene sucursal, rechaza el registro.

## 9. Detalle del incidente y cambio de estado

Archivo: `IncidentDetailFragment`. Recibe `id_incidente` y llama GET `api_obtenerIncidente/{id}`, que devuelve incidente + historial + fotos + activo.

- **`mostrarIncidente()`** pinta todo y decide qué botones se ven según el rol (`USER_ROLE`) y el estado (`estadoActual`).
- **Historial:** línea de tiempo con estado anterior → nuevo, usuario, fecha y comentario (`mostrarHistorial`, `crearItemHistorial`). También se guarda en Room (`historialDao`) para verlo offline.
- **Fotos:** `mostrarFotos`; la URL se arma con `construirUrlFoto` (dominio + ruta guardada en el servidor).

### Cambio de estado del técnico (flujo que más te van a preguntar)

1. Botón «Cambiar estado» → `mostrarDialogoCambioEstado()`.
2. Calcula el siguiente estado: **Abierto → En proceso → Resuelto** (el técnico no puede saltar).
3. Muestra un diálogo con un campo de comentario. Al pulsar Guardar: **si el comentario está vacío** → `setError("El comentario es obligatorio")` y no avanza (validación local).
4. `enviarCambioEstado()` → PUT `api_cambiarEstadoIncidente/{id}` con `{estado, comentario}`.
5. Éxito: Snackbar y `cargarDetalle()` otra vez para refrescar.

**En el servidor** (`api_cambiarEstadoIncidente`), en este orden: comentario obligatorio, rol (Técnico o Administrador), empresa, estados permitidos (Técnico solo `En proceso` y `Resuelto`), el incidente existe en su empresa (`SELECT ... FOR UPDATE`), si es técnico debe ser **su** incidente, no puede repetir el mismo estado, un resuelto o cerrado ya no admite cambios del técnico, y el administrador puede reabrir **una sola vez**.

**Transacción (pregunta típica):** dentro del mismo bloque se hace `UPDATE incidentes` (estado y `fecha_resolucion`), `UPDATE ubicaciones_tecnicos` (deja de compartir GPS) e `INSERT historial_estados`, y recién entonces `objcon.commit()`. Si algo falla, el `except` hace `rollback()` y no se guarda nada. Después del commit se envían los push.

### Administrador

`guardarCambiosAdmin()` → asignar técnico (PUT `api_asignarTecnico/{id}`, lista de técnicos por `cargarTecnicosInline`), cambiar prioridad (PUT `api_cambiarPrioridadIncidente/{id}`), `cerrarIncidenteAdmin()` y `reabrirIncidenteAdmin()`. Un incidente Resuelto o Cerrado ya no se puede editar (`incidenteFinalizado()`).

## 10. Semáforo SLA

Archivo: `util/SlaHelper.java`. **Se calcula en el celular**, no en el servidor.

- `horasLimite(prioridad)`: **Alta 4 h, Media 24 h, Baja 72 h**.
- `calcularSla(prioridad, estado, fechaRegistro, ahora)`:
  - Si el estado es Resuelto o Cerrado → `SLA_FINALIZADO` (gris).
  - `restante = límite - (ahora - fechaRegistro)`.
  - `restante < 0` → **ROJO**. `restante < 25 % del límite` → **AMARILLO**. Si no → **VERDE**.
- `parsearFecha()` convierte la fecha del servidor (formato «Tue, 27 Oct 2026 10:24:00 GMT») a milisegundos.
- `textoSla()` arma el texto «SLA: quedan 2 h 15 min» o «SLA vencido hace...».

**Ejemplo:** prioridad Alta (4 h = 240 min), registrado hace 3 h 10 min → quedan 50 min. 25 % de 240 = 60 min, y 50 < 60 → **AMARILLO**.

Se usa en dos sitios: la tarjeta de la lista (`IncidentCardRecyclerViewAdapter`) y el detalle (`actualizarSlaDetalle`).

## 11. Room y modo offline

**Carpeta `local/`.** Room = base de datos SQLite dentro del celular, con tres piezas: **Entity** (la tabla), **DAO** (las consultas) y **Database** (junta todo).

| Entity (tabla) | Para qué |
| --- | --- |
| `IncidenteEntity` (`incidentes_cache`) | Copia de la lista para verla sin internet. |
| `HistorialEntity` | Copia del historial de cada incidente. |
| `SolicitudPendienteEntity` (`solicitudes_pendientes`) | Incidentes creados **sin conexión**, esperando enviarse. |
| `ActivoIncidenteEntity` (`activos_incidente_cache`) | Copia del equipo asociado a cada incidente. |

`AppDatabase` está en **versión 3** con dos migraciones: 1→2 creó la tabla de activos, 2→3 agregó la columna `codigo`. **Regla de examen:** si te piden agregar un campo a una Entity, tienes que subir `version`, escribir una `Migration` con `ALTER TABLE ... ADD COLUMN` y registrarla en `addMigrations(...)`. (Si no, la app se cierra al abrir porque Room detecta que el esquema cambió. Para pruebas rápidas también puedes desinstalar la app del celular.)

**Los DAO usan `@Query`** (ej. `SELECT * FROM incidentes_cache WHERE id_usuario_cache = :id`), `@Insert(onConflict = REPLACE)` y borrados. **Room no se puede usar en el hilo principal**, por eso el Repository tiene un `ExecutorService` de un solo hilo.

### Flujo offline de registro

1. El usuario envía el formulario sin internet → Retrofit falla (`onFailure`).
2. `guardarOffline()`: copia las fotos a `filesDir/pendientes/` y guarda una fila `SolicitudPendienteEntity` con estado `Pendiente`.
3. El usuario ve el mensaje «Sin conexión: se enviará automáticamente...». En la lista aparece como «Pendiente de sincronización».
4. **Cuándo se sincroniza** (`sincronizarPendientes`): al iniciar sesión, cuando `NetworkMonitor` detecta que volvió internet (en `MainActivity`), y al abrir la lista.
5. Por cada pendiente: marca `Enviando`, si guardó un QR sin `id_activo` lo consulta primero, arma el multipart y lo envía de forma síncrona. Éxito → borra fotos y fila. Falla de red → vuelve a `Pendiente` y detiene el ciclo. Rechazo del servidor → estado `Error: <mensaje>`. Un `AtomicBoolean isSyncing` evita dos sincronizaciones a la vez.

**Banner offline:** `util/NetworkMonitor` es un `LiveData<Boolean>` que usa `ConnectivityManager.NetworkCallback`. `MainActivity` lo observa y muestra u oculta `bannerOffline`.

## 12. Servicios externos

### Firebase (notificaciones push)

1. **Login:** `FirebaseMessaging.getInstance().getToken()` → se guarda en `FCM_TOKEN` y se envía a POST `api_registrarFcmToken`. El servidor lo guarda en `usuarios.fcm_token` (y se lo quita a otro usuario que lo tuviera, porque un celular pertenece al último que inició sesión). Si Firebase renueva el token, `MyFirebaseMessagingService.onNewToken` lo vuelve a registrar.
2. **Evento en el servidor:** al cambiar estado o asignar técnico se llaman `notificar_cambio_estado`, `notificar_asignacion` o `notificar_administradores` (`fcm_service.py`). `enviar_push` busca el token del usuario y envía un mensaje **solo de datos** (`id_incidente, titulo, cuerpo, tipo`) con prioridad alta. Guarda un registro en `notificaciones_log` y la notificación para la pantalla Alertas.
3. **En la app:** `onMessageReceived` lee los datos y construye la notificación en el canal `incidentes` (creado en `UsatApplication`). Como el mensaje es *solo de datos*, este método se ejecuta tanto en primer como en segundo plano.
4. **Al tocar la notificación:** un `PendingIntent` abre `MainActivity` con el extra `id_incidente`; `procesarIntentNotificacion()` navega a `IncidentDetailFragment`. Si no había sesión, guarda `PENDING_INCIDENT_ID` para ir al detalle después de iniciar sesión.
5. **Logout:** POST `api_eliminarFcmToken` y `deleteToken()`.

Piezas de configuración: `google-services.json`, plugin `google.gms.google-services`, el `<service>` en el Manifest, y el permiso `POST_NOTIFICATIONS` (Android 13+, se pide en `MainActivity.solicitarPermisoNotificaciones`). En el servidor, las credenciales de Firebase Admin están en `secrets/`.

### Google Maps y GPS

- **`MapFragment`** (solo Administrador): en `onMapReady` configura el mapa, aplica el estilo de `res/raw/map_style.json`, carga sucursales (`api_listarSucursales`) con marcadores, incidentes (para contar los abiertos por sucursal) y las ubicaciones de técnicos (`api_ubicacionesTecnicos`, se actualiza periódicamente). Al tocar un marcador, `setOnMarkerClickListener` muestra la tarjeta de esa sucursal o técnico.
- **Ubicación del técnico:** cuando el técnico pone un incidente **En proceso**, el detalle pide permiso y arranca `UbicacionTecnicoService`, un **servicio en primer plano** (con notificación fija, `foregroundServiceType=location`). Usa `FusedLocationProviderClient`: pide ubicación cada 30 s (mínimo 15 s, o 15 m de movimiento) y la envía con POST `api_actualizarUbicacionTecnico`. Se detiene al Resolver o Cerrar. *(Diferencia con el enunciado: es automático al pasar a En proceso, no un botón «compartir».)*
- **«Cómo llegar»** (`abrirRutaSucursal`): valida que existan las coordenadas de la sucursal y que estén en rango (lat -90..90, lon -180..180); luego lanza un `Intent ACTION_VIEW` con la URL `https://www.google.com/maps/dir/?api=1&destination=lat,lon`, que abre la app de Google Maps.

### Lector QR (ML Kit)

`util/QrHelper.escanearQr(context, listener)` usa `GmsBarcodeScanning` (librería `play-services-code-scanner`): abre el escáner de Google, sin permiso de cámara propio. Devuelve el texto del QR (`getRawValue`), que es el **código del activo** (por ejemplo ACT-001). Se usa en dos sitios:

- **Registro:** el código se consulta a la API y el activo queda asociado al incidente.
- **Detalle (técnico):** «Verificar equipo» → `verificarActivoEscaneado`: consulta el activo y compara `activo.id == idActivoEsperado`. Muestra «Equipo correcto: ...» o «El equipo escaneado no coincide con el del incidente».

## 13. Administración (sucursales, colaboradores, reportes)

| Pantalla | Validaciones |
| --- | --- |
| `AddBranchFragment` | Nombre y dirección obligatorios; latitud y longitud obligatorias, numéricas y en rango (-90..90 y -180..180). Error con `setError` en cada campo. |
| `AddCollaboratorFragment` | Nombre obligatorio; correo válido (`Patterns.EMAIL_ADDRESS`); contraseña de **mínimo 8 caracteres**. |
| `AdminReportsFragment` | Selector de fechas (`DatePickerDialog`) y filtro por sucursal; llama a `api_estadisticasAdministrador` con `fecha_inicio`, `fecha_fin`, `id_sucursal` y dibuja gráficos con esos datos. |

## 14. Backend Flask (PythonAnywhere)

Carpeta `mysite/home/UsatApp/mysite/`:

| Archivo | Qué contiene |
| --- | --- |
| `flask_app.py` | Crea la app, configura Flask-JWT (`authenticate`, `identity`), define `/` y `/panel` (panel web) e importa todos los controladores. |
| `bd.py` | `obtener_conexion()`: conexión a MySQL con PyMySQL. |
| `bd.sql` | Script que crea todas las tablas. |
| `controladores/incidentes_routes.py` | Incidentes, historial, notificaciones, estadísticas (el archivo más grande). |
| `controladores/usuarios_routes.py` | Alta, modificación, baja y reactivación de usuarios, búsqueda por rol, `api_miPerfil`. |
| `controladores/sucursales_routes.py`, `activos_routes.py`, `empresas_routes.py` | CRUD de sucursales, activos QR y empresas. |
| `controladores/ubicaciones_routes.py` | GPS de técnicos. |
| `controladores/fcm_routes.py`, `fcm_service.py` | Registro de token y envío de push con Firebase Admin. |
| `templates/admin_general.html`, `static/` | Panel web del Administrador General; `static/uploads/incidentes/` guarda las fotos. |

**Patrón de TODOS los endpoints:**

```
@app.route("/api_xxx", methods=['GET'])
@jwt_required()                      # exige token
def api_xxx():
    # 1) validar rol con current_identity.rol
    # 2) tomar id_empresa de current_identity
    # 3) cursor.execute(sql, (parametros))   <- parámetros %s, evita inyección SQL
    # 4) commit si escribe, rollback si falla
    # 5) return jsonify({"code":1, "data":..., "msge":...})
```

`current_identity` es el usuario dueño del token (lo reconstruye la función `identity()` leyendo la BD en cada petición).

**Endpoints que usa la app:** `auth`, `api_obtenerIncidentes`, `api_obtenerIncidente/<id>`, `api_registrarIncidente`, `api_cambiarEstadoIncidente/<id>`, `api_asignarTecnico/<id>`, `api_cambiarPrioridadIncidente/<id>`, `api_obtenerActivoQR/<codigo>`, `api_buscarUsuarioRol/<rol>`, `api_obtenerTecnicosIncidente/<id>`, `api_listarSucursales`, `api_insertarSucursal`, `api_eliminarSucursal/<id>`, `api_listarUsuarios`, `api_insertarUsuario`, `api_miPerfil`, `api_obtenerNotificaciones`, `api_contarNotificacionesPendientes`, `api_marcarNotificacionLeida/<id>`, `api_marcarNotificacionesLeidas`, `api_registrarFcmToken`, `api_eliminarFcmToken`, `api_actualizarUbicacionTecnico`, `api_ubicacionesTecnicos`, `api_estadisticasAdministrador`.

**Tablas:** `empresas`, `usuarios` (rol, `fcm_token`, `activo`), `sucursales` (latitud y longitud), `activos_ti` (`codigo_qr` único), `incidentes` (estado, prioridad, `id_tecnico`, `fecha_registro`, `fecha_resolucion`), `historial_estados`, `fotos_incidente`, `notificaciones_log`, `ubicaciones_tecnicos`, `secuencia_incidentes`. Las llaves foráneas compuestas `(id_empresa, id)` obligan a que solicitante, técnico, sucursal y activo sean de la **misma empresa** que el incidente.

## 15. Resumen: ¿dónde se valida cada cosa?

| Dato | En la app | En el servidor |
| --- | --- | --- |
| Login | Campos vacíos | Correo existe, usuario activo, hash de contraseña |
| Nuevo incidente | Título y descripción no vacíos, máx. 2 fotos, 5 MB | Rol Solicitante, título y descripción, categoría, prioridad, nº y contenido de fotos |
| Cambio de estado | Comentario no vacío, secuencia Abierto → En proceso → Resuelto | Comentario, rol, empresa, estado permitido, incidente del técnico, reaperturas |
| Colaborador | Nombre, correo con formato, contraseña mínimo 8 | (revisa `api_insertarUsuario`) |
| Sucursal | Nombre, dirección, coordenadas en rango | (revisa `api_insertarSucursal`) |
| Sesión | 401 → cierra sesión | `@jwt_required()` en cada ruta |

## 16. Recetas de cambios en vivo

Practica estas. Cada una dice **qué archivo y qué método** tocar.

1. **Cambiar las horas del SLA (ej. Alta = 2 h).** `util/SlaHelper.horasLimite()`. Para cambiar el 25 % del amarillo: `calcularSla()`, la línea `limiteMs * 0.25`.
2. **Agregar un filtro nuevo (ej. por categoría).** (a) `fragment_incident_list.xml`: copia un botón de prioridad y cambia el id; (b) `IncidentListFragment`: variable `filtroCategoria`, método `seleccionarCategoria()` copiando `seleccionarPrioridad()`, listener del botón en `onCreateView`; (c) en `filtrar()` agrega `boolean coincideCategoria` comparando `x.categoria` y súmalo al `if` final.
3. **Hacer el comentario más exigente (ej. mínimo 10 caracteres).** `IncidentDetailFragment.mostrarDialogoCambioEstado()`: junto a `comentario.isEmpty()` agrega `|| comentario.length() < 10`. Para que también lo exija el servidor: `api_cambiarEstadoIncidente`, paso 1 (validar comentario).
4. **Cambiar el mínimo de contraseña.** `AddCollaboratorFragment`: `password.length() < 8` y el texto del error de esa línea.
5. **Cambiar máximo de fotos o tamaño.** App: `AddIncidentFragment`, constantes `MAX_FOTOS` y `MAX_TAMANO_FOTO`. Servidor: `len(archivos) > 2` y `MAX_FOTO_INCIDENTE_BYTES` en `incidentes_routes.py`.
6. **Agregar una validación al registro (ej. título mínimo 5 letras).** `AddIncidentFragment.insertarIncidente()`, donde está `titulo.isEmpty() || descripcion.isEmpty()`.
7. **Cambiar cada cuánto se refresca la lista.** `IncidentListFragment`: `new RefrescoPeriodico(30000, ...)` (milisegundos). El contador de alertas está igual en `MainActivity`.
8. **Cambiar quién ve un botón o una pestaña.** `MainActivity` (`esAdministradorEmpresa` y `setVisibility`) para la barra inferior; `IncidentDetailFragment.mostrarIncidente()` para los botones del detalle.
9. **Cambiar el texto o el color de un mensaje.** Busca el texto con Ctrl+Shift+F. Colores del semáforo y prioridad: constantes `COLOR_*` en `SlaHelper`. Colores generales: `res/values/colors.xml`.
10. **Cambiar el intervalo del GPS.** `UbicacionTecnicoService.iniciarActualizacionesGPS()`: `30000L`, `setMinUpdateIntervalMillis(15000L)`, `setMinUpdateDistanceMeters(15f)`.
11. **Agregar un campo nuevo a incidentes (ej. «piso»), de punta a punta.** (1) MySQL: `ALTER TABLE incidentes ADD COLUMN piso ...`; (2) Flask: leerlo en `api_registrarIncidente` y devolverlo en los `SELECT`; (3) app: campo en el layout `fragment_add_incident.xml`, agregarlo al `campos.put(...)` del Repository, y propiedad en `IncidentEntry` y `RptaDetalleIncidente`; (4) si va a Room: campo en `IncidenteEntity`, subir la versión y escribir la `Migration`.
12. **Agregar un endpoint nuevo.** (1) Flask: función con `@app.route` y `@jwt_required()` en el controlador que corresponda; (2) app: crear las clases `Requ`/`Rpta` en `model/`; (3) agregar el método en `JCPyAnyApi` con `@GET`/`@POST`; (4) llamarlo con `api.xxx("JWT " + token).enqueue(...)`.
13. **Cambiar la URL del servidor.** `res/values/strings.xml`, `dominioWS`.
14. **Cambiar cuánto dura la sesión.** `flask_app.py`, `JWT_EXPIRATION_DELTA`.
15. **Agregar un estado o categoría nueva.** Hay que tocarlo en **tres sitios**: el `ENUM` de la BD (`bd.sql`), las listas de validación del servidor y los Spinners o filtros de la app.

**Método para cualquier cambio que no esté aquí:** (1) decide **qué pantalla** es; (2) abre su Fragment; (3) busca con Ctrl+Shift+F el **texto visible** o el id del botón; (4) si necesita datos, mira qué método de `JCPyAnyApi` llama; (5) si el cambio debe ser seguro, hazlo también en el endpoint de Flask.

## 17. Preguntas probables y cómo responderlas

1. **¿Qué arquitectura usa la app?** Capas: Fragment (UI) → ViewModel (estado con LiveData) → Repository (decide Room o API) → Room (local) y Retrofit (remoto). La lista de incidentes implementa el patrón completo.
2. **¿Cómo funciona el login con JWT?** La app envía correo y contraseña a `/auth`; Flask compara el hash, genera un token y devuelve token + datos del usuario; la app guarda el token en SharedPreferences y lo manda en el header `Authorization` de cada petición.
3. **¿Cómo sabe la app el rol?** Viene en `user.rol` de la respuesta del login, se guarda en `USER_ROLE` y se usa para mostrar u ocultar opciones. El servidor además valida el rol en cada endpoint.
4. **¿Qué pasa si vence el token?** El servidor responde 401, la app llama `SesionHelper.cerrarSesionPorVencimiento` y vuelve al login.
5. **¿Qué es LiveData y para qué sirve?** Un contenedor de datos observable que respeta el ciclo de vida: el Fragment se actualiza solo cuando llegan datos y no recibe cambios si ya fue destruido.
6. **¿Qué es un Adapter / RecyclerView?** Lista que reutiliza tarjetas; el Adapter convierte cada objeto `IncidentEntry` en una tarjeta (`usat_incident_card.xml`).
7. **¿Cómo funciona el modo offline?** La lista se lee primero de Room; los incidentes creados sin internet se guardan en `solicitudes_pendientes` y se envían al volver la conexión.
8. **¿Cuándo se sincroniza?** Al iniciar sesión, al recuperar conexión (`NetworkMonitor`) y al abrir la lista.
9. **¿Qué es una transacción y dónde la usas?** Varias operaciones SQL que se guardan juntas o no se guardan. En `api_cambiarEstadoIncidente`: actualizar incidente, cerrar el GPS e insertar historial, con `commit()` al final y `rollback()` si falla.
10. **¿Cómo se calcula el semáforo SLA?** En el cliente, con `SlaHelper`: límite según prioridad (4/24/72 h), tiempo transcurrido desde `fecha_registro`; rojo si venció, amarillo si queda menos del 25 %, verde si no.
11. **¿Cómo llega una notificación push?** Cambia el estado en el servidor → `fcm_service` envía mensaje de datos a Firebase usando el token del usuario → `MyFirebaseMessagingService.onMessageReceived` arma la notificación → al tocarla abre `MainActivity` y navega al detalle.
12. **¿Qué es un Service en primer plano?** Un servicio que sigue vivo con una notificación visible; lo usas para mandar el GPS del técnico mientras atiende el incidente.
13. **¿Cómo lee el QR?** Con ML Kit (`GmsBarcodeScanning`); el texto leído es el `codigo_qr` del activo y se consulta con `api_obtenerActivoQR`.
14. **¿Por qué hilos separados en Room?** Room no permite consultas en el hilo principal porque congelaría la pantalla; se usa un `ExecutorService`.
15. **¿Qué pasa si cambias una Entity de Room?** Hay que subir la versión de la base y escribir una `Migration`.
16. **¿Cómo evitas que un usuario vea datos de otra empresa?** Cada consulta SQL filtra por `id_empresa`, que sale del token (`current_identity`), no de lo que mande la app.
17. **¿Cómo evitas inyección SQL?** Con parámetros `%s` en `cursor.execute(sql, (valores))`.
18. **¿Cómo se guarda la contraseña?** Como hash (`generate_password_hash` / `check_password_hash`), nunca en texto plano.

## 18. Puntos débiles: conócelos antes que el profesor

Es mejor que los menciones tú con seguridad a que los descubra él.

- **Solo `IncidentListFragment` usa ViewModel.** Las demás pantallas (registro, detalle, alertas, mapa...) llaman a Retrofit directamente desde el Fragment. Si te preguntan: «la lista implementa el patrón completo; las demás pantallas llaman a la API directamente y migrarlas al ViewModel es la mejora pendiente».
- **No hay interceptor OkHttp.** El token se pasa a mano en cada llamada (`"JWT " + token`) y Retrofit se construye de nuevo cada vez. Un interceptor y un único `Retrofit` serían la mejora.
- **El paquete no está dividido en `ui/`.** Los Fragments están en la raíz del paquete; `model`, `network`, `repository`, `viewmodel`, `local` y `util` sí están separados.
- **El caché Room se identifica por `USER_NAME`** (nombre visible), no por el id de usuario.
- **Sobras de plantilla o pruebas** que no debes usar para explicar el proyecto: `FirstFragment`, `SecondFragment`, `HomeFragment`, `AddDiscFragment`, los `Disc*` y `Product*`, `ProductEntry`, `ImageRequester`, `products.json`. Los fragmentos `TecnicoHomeFragment` y `SolicitanteHomeFragment` casi no se usan (la pantalla real de cada rol es la lista).
- **La sucursal elegida en el formulario la ignora el servidor** (usa la de la cuenta). Si no hay sucursal cargada offline, la app usa el id 1 por defecto.

## 19. Seguridad: haz esto después del examen

En los archivos que subiste hay **datos secretos en texto plano**: la contraseña de la base MySQL (en `bd.py` y como comentario en `bd.sql`), el `SECRET_KEY` de Flask (`'super-secret'`) y el archivo de credenciales de Firebase Admin en `secrets/`. Las claves de `google-services.json` y de Maps también viajan en el proyecto. Para un trabajo de curso no es grave, pero:

- No vuelvas a pegar ni subir esos archivos a chats, GitHub público ni a nadie fuera del curso.
- Cuando termines la asignatura, cambia la contraseña de MySQL, genera una clave nueva de Firebase Admin y pon un `SECRET_KEY` aleatorio.

## Catálogo completo de funciones por archivo

### 1. Arranque, sesión y navegación principal

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `application/UsatApplication.java` | `getInstance()` | Devuelve la instancia singleton global de la aplicación. |
| `application/UsatApplication.java` | `getAppContext()` | Obtiene el contexto global de la aplicación. |
| `application/UsatApplication.java` | `setAppContext()` | Asigna el contexto global de la aplicación. |
| `application/UsatApplication.java` | `onCreate()` | Inicializa la aplicación al arrancar y crea el canal de notificaciones. |
| `application/UsatApplication.java` | `crearCanalNotificaciones()` | Registra en Android (API 26+) el canal `incidentes` de alta importancia para las notificaciones push. |
| `SplashActivity.java` | `onCreate()` | Inicializa la pantalla de carga en modo pantalla completa e inicia las animaciones. |
| `SplashActivity.java` | `iniciarAnimacion()` | Coordina la animación de las olas (`WaveView`), los tickets cayendo y la aparición del logotipo. |
| `SplashActivity.java` | `crearTicketsCayendo()` | Genera dinámicamente los íconos de tickets animados que caen en el fondo del splash. |
| `SplashActivity.java` | `revelarLogoYTextos()` | Anima la aparición escalonada del logotipo, el título y el subtítulo de la app. |
| `SplashActivity.java` | `navegarAFragmentODestino()` | Verifica si existe `TOKEN_JWT` guardado en `USAT_SP`; si existe navega a `MainActivity` (pasando `id_incidente` si venía de push), si no va a `LoginActivity`. |
| `SplashActivity.java` | `onDestroy()` | Detiene las animaciones y limpia callbacks pendientes al destruir la actividad. |
| `LoginActivity.java` | `onCreate()` | Comprueba sesión activa, configura los listeners del botón de ingreso y envía credenciales a `POST /auth`, guardando sesión, sincronizando pendientes y registrando el token FCM. |
| `LoginActivity.java` | `configurarTitulo()` | Aplica formato de color bicolor al título de la pantalla de inicio de sesión. |
| `LoginActivity.java` | `registrarFcmTokenServidor()` | Envía el token FCM obtenido de Firebase al servidor mediante `api_registrarFcmToken`. |
| `LoginActivity.java` | `mostrarError()` | Muestra mensajes de error de validación o autenticación en pantalla. |
| `MainActivity.java` | `onCreate()` | Configura la barra superior, navegación con `NavController`, barra inferior personalizada por rol, botón `+` (FAB), monitor de red (`NetworkMonitor`), sincronización automática y refresco periódico del contador de alertas. |
| `MainActivity.java` | `resaltarBotonNav()` | Cambia el estilo visual (color y fondo) del ícono activo en la barra de navegación inferior. |
| `MainActivity.java` | `esAdministradorEmpresa()` | Comprueba en `SharedPreferences` si el rol del usuario es `"Administrador"`. |
| `MainActivity.java` | `solicitarCerrarSesion()` | Expone públicamente el disparo del diálogo de confirmación para cerrar sesión. |
| `MainActivity.java` | `volverAIncidentes()` | Regresa en la pila de navegación hasta `IncidentListFragment`. |
| `MainActivity.java` | `aviso()` | Muestra un `AlertDialog` informativo genérico. |
| `MainActivity.java` | `mostrarPerfil()` | Muestra un diálogo rápido con el nombre y rol del usuario actual y la opción de cerrar sesión. |
| `MainActivity.java` | `confirmarSalir()` | Muestra el diálogo de confirmación «¿Deseas salir de IncidentApp?». |
| `MainActivity.java` | `salir()` | Elimina el token FCM en el servidor y en Firebase, borra caché de historial, limpia `SharedPreferences`, detiene `UbicacionTecnicoService` y redirige a `LoginActivity`. |
| `MainActivity.java` | `onNewIntent()` | Captura nuevos intents cuando la actividad ya está abierta (por ejemplo, al tocar una notificación push). |
| `MainActivity.java` | `procesarIntentNotificacion()` | Extrae `id_incidente` del intent y navega directamente a `IncidentDetailFragment`. |
| `MainActivity.java` | `solicitarPermisoNotificaciones()` | Solicita el permiso `POST_NOTIFICATIONS` en Android 13 o superior. |
| `MainActivity.java` | `onSupportNavigateUp()` | Gestiona el botón de retroceso en la barra superior usando `NavController`. |
| `MainActivity.java` | `abrirPerfil()` | Navega hacia `ProfileFragment` desde la barra inferior. |
| `MainActivity.java` | `actualizarContadorAlertas()` | Consulta `api_contarNotificacionesPendientes` y actualiza el badge numérico de alertas no leídas. |
| `MainActivity.java` | `onResume()` | Al volver a primer plano, actualiza el contador de alertas pendientes. |
| `util/SesionHelper.java` | `cerrarSesionPorVencimiento()` | Cierra sesión automáticamente ante un error HTTP 401: limpia tokens, caché local, detiene el GPS y redirige a `LoginActivity`. |
| `util/SesionHelper.java` | `eliminarFcmTokenServidor()` | Llama a `api_eliminarFcmToken` en segundo plano para desvincular el dispositivo del usuario. |
| `util/SesionHelper.java` | `borrarHistorialCache()` | Elimina el caché de historial en Room asociado al usuario que cierra sesión. |

---

### 2. Lista y tarjetas de incidentes (MVVM)

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `IncidentListFragment.java` | `onCreateView()` | Infla la vista, inicializa `RecyclerView`, `SwipeRefreshLayout`, buscador en tiempo real, botones de filtro, `IncidentListViewModel` y observadores de `LiveData`. |
| `IncidentListFragment.java` | `onResume()` | Inicia el refresco periódico cada 30 segundos y ejecuta `cargar()`. |
| `IncidentListFragment.java` | `onPause()` | Detiene el refresco periódico cuando el fragmento pasa a segundo plano. |
| `IncidentListFragment.java` | `onDestroyView()` | Detiene el refresco periódico y libera el `binding`. |
| `IncidentListFragment.java` | `iniciales()` | Calcula las iniciales del nombre del usuario para mostrarlas en el encabezado. |
| `IncidentListFragment.java` | `seleccionarEstado()` | Actualiza el filtro de estado activo (`Todos`, `Abierto`, `En proceso`, `Resuelto`, `Cerrado`), estila los botones y filtra. |
| `IncidentListFragment.java` | `seleccionarPrioridad()` | Actualiza el filtro de prioridad activo (`Todas`, `Alta`, `Media`, `Baja`), estila los botones y filtra. |
| `IncidentListFragment.java` | `estilizar()` | Aplica el color seleccionado o no seleccionado a los botones de filtro. |
| `IncidentListFragment.java` | `normalizarFiltro()` | Convierte cadenas a minúsculas sin espacios ni tildes para comparaciones consistentes. |
| `IncidentListFragment.java` | `filtrar()` | Filtra localmente la lista en memoria combinando estado, prioridad y texto de búsqueda (título, descripción, código o ID) y actualiza el adaptador. |
| `IncidentListFragment.java` | `cargar()` | Dispara la sincronización de incidentes offline pendientes y solicita al `ViewModel` recargar la lista. |
| `viewmodel/IncidentListViewModel.java` | `getState()` | Expone el `LiveData<State>` (`LOADING`, `SUCCESS`, `ERROR`, `EMPTY`, `MODO_CACHE`, `AUTH_EXPIRED`). |
| `viewmodel/IncidentListViewModel.java` | `getIncidentes()` | Expone el `LiveData<List<IncidentEntry>>` con los incidentes cargados. |
| `viewmodel/IncidentListViewModel.java` | `getMensajeError()` | Expone el `LiveData<String>` con mensajes de error o aviso de modo caché. |
| `viewmodel/IncidentListViewModel.java` | `getFinRefresco()` | Expone un timestamp en `LiveData` para detener la animación del `SwipeRefreshLayout`. |
| `viewmodel/IncidentListViewModel.java` | `cargarIncidentes()` | Cambia el estado a `LOADING` y delega la obtención de datos a `IncidentRepository`. |
| `IncidentCardRecyclerViewAdapter.java` | `updateData()` | Reemplaza la lista de incidentes del adaptador y refresca el `RecyclerView`. |
| `IncidentCardRecyclerViewAdapter.java` | `onCreateViewHolder()` | Infla el layout `usat_incident_card.xml` para cada tarjeta. |
| `IncidentCardRecyclerViewAdapter.java` | `onBindViewHolder()` | Rellena código, título, descripción, sucursal, fecha, chips de prioridad/estado, semáforo SLA y configura el clic para navegar al detalle. |
| `IncidentCardRecyclerViewAdapter.java` | `getItemCount()` | Devuelve el total de incidentes en la lista. |
| `IncidentCardRecyclerViewAdapter.java` | `valorSeguro()` | Evita valores nulos o vacíos devolviendo un texto por defecto. |
| `IncidentCardRecyclerViewAdapter.java` | `aplicarChipPrioridad()` | Aplica el color y texto correspondiente al chip de prioridad. |
| `IncidentCardRecyclerViewAdapter.java` | `aplicarChipEstado()` | Aplica el color y texto correspondiente al chip de estado (incluyendo pendientes offline). |
| `IncidentCardRecyclerViewAdapter.java` | `formatearFechaCliente()` | Formatea la fecha recibida de la API al formato local legible. |
| `IncidentCardRecyclerViewAdapter.java` | `aplicarSla()` | Calcula y pinta el indicador visual del semáforo SLA en la tarjeta usando `SlaHelper`. |

---

### 3. Registro de incidentes y confirmación

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `AddIncidentFragment.java` | `onCreate()` | Registra los launchers (`ActivityResultLauncher`) para tomar fotos con cámara y seleccionar imágenes de la galería. |
| `AddIncidentFragment.java` | `onCreateView()` | Configura spinners, botón de escaneo QR, botón de adjuntar fotos, botón de guardar y carga las sucursales. |
| `AddIncidentFragment.java` | `setupSpinners()` | Inicializa los selectores desplegables de categoría y prioridad, mostrando un campo extra si se elige «Otro». |
| `AddIncidentFragment.java` | `cargarSucursales()` | Obtiene las sucursales desde `api_listarSucursales` para poblar el selector; si falla, recurre a `usarSucursalOffline()`. |
| `AddIncidentFragment.java` | `usarSucursalOffline()` | Carga la sucursal guardada en `SharedPreferences` cuando no hay conexión a internet. |
| `AddIncidentFragment.java` | `insertarIncidente()` | Valida campos obligatorios, comprime fotos y envía el incidente (online o guardado offline) a través de `IncidentRepository.registrarIncidente()`. |
| `AddIncidentFragment.java` | `mostrarOpcionesFoto()` | Muestra un diálogo para elegir entre tomar foto con cámara o elegir desde galería (máximo 2 fotos). |
| `AddIncidentFragment.java` | `abrirCamara()` | Crea un archivo temporal en caché y lanza la aplicación de cámara con `FileProvider`. |
| `AddIncidentFragment.java` | `abrirGaleria()` | Abre el selector de imágenes del dispositivo (`image/*`). |
| `AddIncidentFragment.java` | `agregarFoto()` | Añade la URI de la foto seleccionada a la lista (respetando el límite `MAX_FOTOS = 2`) y actualiza las miniaturas. |
| `AddIncidentFragment.java` | `actualizarVistaFotos()` | Renderiza dinámicamente las miniaturas de las fotos adjuntas con su botón para eliminarlas. |
| `AddIncidentFragment.java` | `dp()` | Convierte unidades `dp` a píxeles. |
| `AddIncidentFragment.java` | `comprimirFoto()` | Redimensiona y comprime la imagen en formato JPEG iterando calidades hasta asegurar que pese menos de 5 MB. |
| `AddIncidentFragment.java` | `crearPartesFotos()` | Convierte las fotos comprimidas en objetos `MultipartBody.Part` listos para Retrofit. |
| `AddIncidentFragment.java` | `consultarActivoQR()` | Consulta `api_obtenerActivoQR` con el código escaneado; si existe vincula el activo y si no hay red guarda el código para validarlo al sincronizar. |
| `IncidentConfirmationFragment.java` | `onCreateView()` | Muestra la pantalla de confirmación post-registro con botones para ir a la lista de incidentes o volver al inicio. |

---

### 4. Detalle de incidente, historial, cambios de estado y acciones por rol

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `IncidentDetailFragment.java` | `onCreateView()` | Inicializa la vista, recupera `id_incidente`, configura botones de estado, técnico, prioridad, QR y ruta, y dispara la carga local y remota. |
| `IncidentDetailFragment.java` | `prepararDetalleVacio()` | Limpia y muestra placeholders de carga mientras se obtienen los datos del incidente. |
| `IncidentDetailFragment.java` | `cargarDetalle()` | Llama a `GET api_obtenerIncidente/{id}` para traer incidente, historial, fotos y activo; si falla, recurre al caché local en Room. |
| `IncidentDetailFragment.java` | `incidenteFinalizado()` | Verifica si el incidente está en estado `Resuelto` o `Cerrado`. |
| `IncidentDetailFragment.java` | `mostrarIncidente()` | Rellena todos los datos del incidente en pantalla y muestra u oculta paneles según el rol (`Administrador`, `Técnico`, `Solicitante`) y estado. |
| `IncidentDetailFragment.java` | `guardarHistorialLocal()` | Guarda en Room (`HistorialDAO`) la lista de cambios de estado del incidente para consulta offline. |
| `IncidentDetailFragment.java` | `cargarHistorialLocal()` | Lee desde Room el historial guardado cuando no hay conexión. |
| `IncidentDetailFragment.java` | `mostrarHistorial()` | Renderiza la línea de tiempo visual de cambios de estado en el contenedor del detalle. |
| `IncidentDetailFragment.java` | `crearItemHistorial()` | Construye cada nodo individual de la línea de tiempo (estado, fecha, responsable y comentario). |
| `IncidentDetailFragment.java` | `obtenerTituloHistorial()` | Genera el texto descriptivo de transición de estado (ej. `Abierto → En proceso`). |
| `IncidentDetailFragment.java` | `cargarTecnicosInline()` | Consulta `api_obtenerTecnicosIncidente` para listar los técnicos disponibles de la empresa al Administrador. |
| `IncidentDetailFragment.java` | `mostrarTecnicosInline()` | Dibuja las tarjetas seleccionables de técnicos disponibles en el panel de administración. |
| `IncidentDetailFragment.java` | `crearCardTecnico()` | Construye la vista de tarjeta individual para cada técnico (iniciales, nombre, carga de trabajo). |
| `IncidentDetailFragment.java` | `seleccionarPrioridad()` | Registra la nueva prioridad elegida por el Administrador en el detalle. |
| `IncidentDetailFragment.java` | `actualizarBotonesPrioridad()` | Actualiza el estado visual de los botones de prioridad (`Alta`, `Media`, `Baja`). |
| `IncidentDetailFragment.java` | `estilizarBotonPrioridad()` | Aplica colores de fondo y borde a cada botón de prioridad. |
| `IncidentDetailFragment.java` | `guardarCambiosAdmin()` | Coordina el guardado de cambios de prioridad y/o asignación de técnico hechos por el Administrador. |
| `IncidentDetailFragment.java` | `guardarPrioridadAdmin()` | Envía `PUT api_cambiarPrioridadIncidente/{id}` y, si corresponde, encadena la asignación de técnico. |
| `IncidentDetailFragment.java` | `cerrarIncidenteAdmin()` | Abre el diálogo de confirmación con comentario para pasar el incidente a `Cerrado`. |
| `IncidentDetailFragment.java` | `reabrirIncidenteAdmin()` | Abre el diálogo de confirmación con comentario para reabrir un incidente a `Abierto`. |
| `IncidentDetailFragment.java` | `mostrarDialogoCambioEstadoAdmin()` | Muestra un modal con campo de comentario obligatorio para cerrar o reabrir el incidente como Administrador. |
| `IncidentDetailFragment.java` | `mostrarDialogoCambioEstado()` | Calcula el siguiente estado permitido para el técnico (`Abierto → En proceso → Resuelto`) y exige un comentario obligatorio antes de enviar. |
| `IncidentDetailFragment.java` | `enviarCambioEstado()` | Llama a `PUT api_cambiarEstadoIncidente/{id}` con el nuevo estado y comentario, recargando el detalle al tener éxito. |
| `IncidentDetailFragment.java` | `enviarCambioEstadoDirecto()` | Envía el cambio de estado sin depender de un diálogo abierto. |
| `IncidentDetailFragment.java` | `asignarTecnico()` | Llama a `PUT api_asignarTecnico/{id}` para asignar el técnico seleccionado al incidente. |
| `IncidentDetailFragment.java` | `aplicarChipPrioridad()` | Colorea el badge de prioridad en la vista de detalle. |
| `IncidentDetailFragment.java` | `aplicarChipEstado()` | Colorea el badge de estado en la vista de detalle. |
| `IncidentDetailFragment.java` | `mostrarError()` | Muestra mensajes de error mediante `Snackbar`. |
| `IncidentDetailFragment.java` | `esAdministrador()` | Verifica si el rol activo en sesión es `Administrador`. |
| `IncidentDetailFragment.java` | `valorSeguro()` | Devuelve un valor por defecto si una cadena es nula o vacía. |
| `IncidentDetailFragment.java` | `obtenerIniciales()` | Extrae las dos primeras iniciales de un nombre completo. |
| `IncidentDetailFragment.java` | `formatearFechaCliente()` | Convierte la fecha GMT de la API al formato local legible. |
| `IncidentDetailFragment.java` | `solicitarPermisoYIniciarSeguimiento()` | Verifica permisos de ubicación (`ACCESS_FINE_LOCATION`) y arranca `UbicacionTecnicoService` cuando el técnico atiende un incidente `En proceso`. |
| `IncidentDetailFragment.java` | `iniciarServicioGPS()` | Inicia el servicio en primer plano `UbicacionTecnicoService` enviando el `id_incidente`. |
| `IncidentDetailFragment.java` | `detenerServicioGPS()` | Envía la acción de parada a `UbicacionTecnicoService` cuando el incidente ya no está en proceso. |
| `IncidentDetailFragment.java` | `onRequestPermissionsResult()` | Gestiona la respuesta del usuario al solicitar permisos de ubicación GPS. |
| `IncidentDetailFragment.java` | `construirUrlFoto()` | Combina la URL base del servidor con la ruta relativa de la evidencia fotográfica. |
| `IncidentDetailFragment.java` | `mostrarFotos()` | Carga y muestra las imágenes adjuntas del incidente usando Glide y permite ampliarlas al tocarlas. |
| `IncidentDetailFragment.java` | `dp()` | Convierte `dp` a píxeles. |
| `IncidentDetailFragment.java` | `verificarActivoEscaneado()` | Consulta `api_obtenerActivoQR` con el QR escaneado por el técnico y valida si su ID coincide con el activo registrado en el incidente. |
| `IncidentDetailFragment.java` | `actualizarSlaDetalle()` | Calcula y muestra el estado y tiempo restante/vencido del SLA en la cabecera del detalle. |
| `IncidentDetailFragment.java` | `abrirRutaSucursal()` | Valida las coordenadas de la sucursal y abre Google Maps en modo navegación hacia ese destino. |
| `IncidentDetailFragment.java` | `cargarResumenLocal()` | Lee de Room (`IncidenteDAO`) los datos básicos del incidente para mostrarlos de inmediato o sin internet. |
| `IncidentDetailFragment.java` | `mostrarResumenLocal()` | Pinta en pantalla los datos cacheados en Room del incidente. |
| `IncidentDetailFragment.java` | `guardarActivoLocal()` | Almacena en Room (`ActivoIncidenteDAO`) los datos del equipo TI asociado al incidente. |
| `IncidentDetailFragment.java` | `cargarActivoLocal()` | Recupera desde Room la información del equipo asociado cuando no hay conexión. |
| `IncidentDetailFragment.java` | `onDestroyView()` / `onDestroy()` | Libera el `binding` y cierra el `ExecutorService` local. |

---

### 5. Mapa, GPS y seguimiento de técnicos

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `MapFragment.java` | `onCreateView()` | Inicializa el fragmento de Google Maps (`SupportMapFragment`), el buscador de sucursales y las tarjetas inferiores de detalle. |
| `MapFragment.java` | `onMapReady()` | Configura el mapa, aplica el estilo personalizado `map_style.json`, define listeners de clics en marcadores y carga sucursales, incidentes y técnicos. |
| `MapFragment.java` | `cargarSucursales()` | Obtiene las sucursales de la empresa desde `api_listarSucursales`. |
| `MapFragment.java` | `filtrarSucursales()` | Filtra las sucursales por nombre o dirección y dibuja sus marcadores en el mapa. |
| `MapFragment.java` | `seleccionarSucursal()` | Centra la cámara en la sucursal seleccionada y muestra su tarjeta con dirección y cantidad de incidentes abiertos. |
| `MapFragment.java` | `cargarIncidentes()` | Consulta `api_obtenerIncidentes` para contabilizar los incidentes activos por sucursal. |
| `MapFragment.java` | `actualizarContadorSucursal()` | Calcula y actualiza cuántos incidentes abiertos/en proceso tiene la sucursal seleccionada. |
| `MapFragment.java` | `cargarUbicacionesTecnicos()` | Consulta `api_ubicacionesTecnicos` para obtener las coordenadas en tiempo real de los técnicos activos. |
| `MapFragment.java` | `dibujarMarcadoresTecnicos()` | Pinta o actualiza en el mapa los marcadores de los técnicos en campo. |
| `MapFragment.java` | `seleccionarTecnico()` | Muestra la tarjeta inferior con datos del técnico seleccionado, el incidente que atiende y la hora del último reporte GPS. |
| `MapFragment.java` | `actualizarTarjetaTecnico()` | Refresca los datos de la tarjeta del técnico activo cuando llegan nuevas coordenadas. |
| `MapFragment.java` | `abrirUbicacion()` | Abre Google Maps externo hacia las coordenadas del técnico o sucursal seleccionada. |
| `MapFragment.java` | `iniciarActualizacionUbicaciones()` | Arranca el ciclo periódico (`Handler`) para refrescar las posiciones GPS de los técnicos. |
| `MapFragment.java` | `detenerActualizacionUbicaciones()` | Detiene el ciclo periódico de actualización de ubicaciones. |
| `MapFragment.java` | `obtenerCodigoIncidente()` | Obtiene el código de ticket asociado al técnico en ruta. |
| `MapFragment.java` | `formatearFechaGps()` | Formatea la marca de tiempo de la última actualización GPS del técnico. |
| `MapFragment.java` | `mostrarMensaje()` / `dp()` | Muestra notificaciones `Snackbar` y convierte medidas `dp` a píxeles. |
| `MapFragment.java` | `onResume()` / `onPause()` / `onDestroyView()` | Gestionan el ciclo de vida de las actualizaciones periódicas del mapa y liberan recursos. |
| `UbicacionTecnicoService.java` | `onCreate()` | Inicializa `FusedLocationProviderClient` y el callback de ubicación. |
| `UbicacionTecnicoService.java` | `onStartCommand()` | Inicia el servicio en primer plano (`startForeground`) con notificación persistente o lo detiene si recibe la acción `ACTION_STOP`. |
| `UbicacionTecnicoService.java` | `iniciarActualizacionesGPS()` | Configura `LocationRequest` de alta precisión cada 30 segundos (mínimo 15 s o 15 m de desplazamiento). |
| `UbicacionTecnicoService.java` | `enviarUbicacion()` | Envía latitud, longitud e `id_incidente` al servidor mediante `POST api_actualizarUbicacionTecnico`. |
| `UbicacionTecnicoService.java` | `crearCanalNotificacion()` | Crea el canal de notificación de baja prioridad para el servicio en primer plano. |
| `UbicacionTecnicoService.java` | `crearNotificacion()` | Construye la notificación fija que indica que la ubicación se está compartiendo. |
| `UbicacionTecnicoService.java` | `detenerSeguimiento()` | Detiene las actualizaciones de `FusedLocationProviderClient`, limpia el estado y cierra el servicio en primer plano. |
| `UbicacionTecnicoService.java` | `onDestroy()` / `onBind()` | Limpia los listeners de ubicación al destruir el servicio. |

---

### 6. Alertas y notificaciones Push (Firebase)

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `MyFirebaseMessagingService.java` | `onNewToken()` | Se ejecuta cuando Firebase genera o renueva el token del dispositivo, guardándolo localmente y enviándolo al servidor. |
| `MyFirebaseMessagingService.java` | `enviarTokenServidor()` | Registra el nuevo token FCM en el backend mediante `POST api_registrarFcmToken`. |
| `MyFirebaseMessagingService.java` | `onMessageReceived()` | Recibe mensajes push de datos en primer o segundo plano, extrae título, cuerpo e `id_incidente`, y lanza una notificación en el canal `incidentes`. |
| `AlertsFragment.java` | `onCreateView()` | Configura la lista de notificaciones (`NotificacionAdapter`), el refresco deslizable y el botón «Marcar todas como leídas». |
| `AlertsFragment.java` | `onResume()` / `onPause()` / `onDestroyView()` | Carga las notificaciones al entrar y limpia referencias al salir. |
| `AlertsFragment.java` | `cargarNotificaciones()` | Llama a `GET api_obtenerNotificaciones` para listar el historial de alertas del usuario. |
| `AlertsFragment.java` | `marcarTodasLeidas()` | Llama a `PUT api_marcarNotificacionesLeidas` y recarga la lista y el contador global. |
| `AlertsFragment.java` | `abrirNotificacion()` | Marca una alerta individual como leída (`PUT api_marcarNotificacionLeida/{id}`) y navega al incidente relacionado. |
| `AlertsFragment.java` | `navegarAlIncidente()` | Abre `IncidentDetailFragment` pasando el `id_incidente` de la alerta pulsada. |
| `AlertsFragment.java` | `mostrarMensaje()` | Muestra avisos mediante `Snackbar`. |
| `NotificacionAdapter.java` | `actualizar()` | Actualiza la lista de notificaciones en el `RecyclerView`. |
| `NotificacionAdapter.java` | `onCreateViewHolder()` | Infla `item_notificacion.xml`. |
| `NotificacionAdapter.java` | `onBindViewHolder()` | Pinta título, mensaje, código de ticket, indicador visual de no leída, agrupación temporal y tiempo relativo. |
| `NotificacionAdapter.java` | `configurarIcono()` | Asigna ícono y color según el tipo de alerta (asignación, cambio de estado, nuevo incidente, etc.). |
| `NotificacionAdapter.java` | `convertirFecha()` | Parsea la fecha de la notificación a objeto `Date`. |
| `NotificacionAdapter.java` | `obtenerGrupo()` | Agrupa las alertas en encabezados («Hoy», «Ayer», «Anteriores»). |
| `NotificacionAdapter.java` | `mismoDia()` | Compara dos objetos `Calendar` para determinar si corresponden al mismo día. |
| `NotificacionAdapter.java` | `obtenerTiempo()` | Calcula el tiempo transcurrido en formato legible (ej. «Hace 5 min»). |

---

### 7. Administración, reportes y perfil

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `BranchListFragment.java` | `onCreateView()` | Inicializa la pantalla de gestión con pestañas para Sucursales y Colaboradores, buscador y botón para agregar nuevos registros. |
| `BranchListFragment.java` | `esAdministradorEmpresa()` | Valida que el usuario tenga rol `Administrador`. |
| `BranchListFragment.java` | `configurarEventos()` | Configura el cambio entre pestañas, la búsqueda en tiempo real y la navegación a `AddBranchFragment` o `AddCollaboratorFragment`. |
| `BranchListFragment.java` | `mostrarPestana()` | Alterna la visibilidad y datos mostrados entre la pestaña de sucursales y la de colaboradores. |
| `BranchListFragment.java` | `actualizarEstiloTab()` | Resalta visualmente la pestaña seleccionada. |
| `BranchListFragment.java` | `onResume()` | Recarga sucursales y colaboradores al volver a la pantalla. |
| `BranchListFragment.java` | `cargarSucursales()` | Obtiene el listado de sucursales desde `api_listarSucursales`. |
| `BranchListFragment.java` | `cargarColaboradores()` | Obtiene el listado de usuarios de la empresa desde `api_listarUsuarios`. |
| `BranchListFragment.java` | `renderizarSucursales()` | Filtra y muestra las sucursales en `BranchCardRecyclerViewAdapter`. |
| `BranchListFragment.java` | `renderizarColaboradores()` | Filtra y muestra los colaboradores en `CollaboratorCardRecyclerViewAdapter`. |
| `BranchListFragment.java` | `mostrarEstado()` | Muestra mensajes de estado vacío o de carga en pantalla. |
| `BranchCardRecyclerViewAdapter.java` | `onCreateViewHolder()` / `onBindViewHolder()` / `getItemCount()` | Infla `usat_branch_card.xml` y vincula nombre, dirección y coordenadas de cada sucursal. |
| `CollaboratorCardRecyclerViewAdapter.java` | `onCreateViewHolder()` / `onBindViewHolder()` / `getItemCount()` | Infla `usat_collaborator_card.xml` y vincula nombre, correo, rol, sucursal y estado activo de cada usuario. |
| `AddBranchFragment.java` | `onCreateView()` | Configura el formulario de creación de sucursal y su botón de guardado. |
| `AddBranchFragment.java` | `insertarSucursal()` | Valida nombre, dirección y rangos numéricos de latitud (-90..90) y longitud (-180..180), y envía `POST api_insertarSucursal`. |
| `AddCollaboratorFragment.java` | `onCreateView()` / `onResume()` | Configura el formulario de nuevo colaborador (rol, sucursal, datos personales) y carga las sucursales disponibles. |
| `AddCollaboratorFragment.java` | `cargarSucursales()` | Consulta `api_listarSucursales` para llenar el selector de sucursal asignada. |
| `AddCollaboratorFragment.java` | `registrarColaborador()` | Valida nombre, formato de correo electrónico y contraseña mínima de 8 caracteres, enviando `POST api_insertarUsuario`. |
| `AddCollaboratorFragment.java` | `mostrarMensaje()` / `onDestroyView()` | Muestra alertas de validación/resultado y limpia el `binding`. |
| `AdminReportsFragment.java` | `onCreateView()` | Inicializa el dashboard de reportes con selectores de fecha, filtro por sucursal y gráficos estadísticos. |
| `AdminReportsFragment.java` | `configurarFechasIniciales()` | Establece por defecto el rango de la semana actual (lunes a hoy). |
| `AdminReportsFragment.java` | `actualizarTextosFechas()` / `fechaVista()` | Formatea y muestra las fechas seleccionadas en los botones de filtro. |
| `AdminReportsFragment.java` | `mostrarSelectorFecha()` | Abre un `DatePickerDialog` validando que la fecha inicial no supere a la final. |
| `AdminReportsFragment.java` | `configurarEventos()` / `configurarSpinnerInicial()` | Configura el cambio de gráfico (por prioridad o estado), selección de sucursal y botón de actualizar. |
| `AdminReportsFragment.java` | `cargarSucursales()` | Carga las sucursales en el spinner de filtro del reporte. |
| `AdminReportsFragment.java` | `cargarEstadisticas()` | Consulta `GET api_estadisticasAdministrador` pasando `fecha_inicio`, `fecha_fin` e `id_sucursal`. |
| `AdminReportsFragment.java` | `actualizarMetricas()` | Actualiza los indicadores KPI (total de incidentes, resueltos, pendientes y tiempo promedio de resolución). |
| `AdminReportsFragment.java` | `convertirDatosGraficos()` | Transforma los conteos por prioridad y por estado en objetos `ChartItem` con sus colores. |
| `AdminReportsFragment.java` | `colorPrioridad()` / `colorEstado()` | Asigna colores específicos a cada categoría en los gráficos. |
| `AdminReportsFragment.java` | `configurarGrafico()` / `actualizarGraficoSeleccionado()` | Crea y actualiza la vista personalizada de gráfico circular (`DonutChartView`). |
| `AdminReportsFragment.java` | `actualizarEstiloBotonesGrafico()` | Alterna el estilo visual entre la vista «Por prioridad» y «Por estado». |
| `AdminReportsFragment.java` | `sumarTotales()` / `renderizarLeyenda()` | Calcula porcentajes y dibuja la leyenda detallada junto al gráfico de dona. |
| `AdminReportsFragment.java` | `renderizarBarrasSemana()` | Dibuja dinámicamente el gráfico de barras de incidentes registrados por día de la semana. |
| `AdminReportsFragment.java` | `DonutChartView.setItems()` / `onDraw()` | Renderiza en `Canvas` los arcos proporcionales y el hueco central del gráfico de dona. |
| `AdminReportsFragment.java` | `crearTexto()` / `dp()` / `mostrarMensaje()` | Helpers de construcción de UI y notificaciones en los reportes. |
| `ProfileFragment.java` | `onCreateView()` | Muestra los datos locales de sesión del usuario, configura el botón de cerrar sesión y consulta el perfil actualizado. |
| `ProfileFragment.java` | `cargarMiPerfil()` | Llama a `GET api_miPerfil` para obtener nombre, correo, rol, empresa y sucursal desde el servidor. |
| `ProfileFragment.java` | `valorPerfil()` / `obtenerIniciales()` | Formatea valores nulos y genera el avatar con iniciales. |
| `ProfileFragment.java` | `actualizarVisibilidadSucursal()` | Muestra u oculta el campo de sucursal según el rol del usuario. |
| `TecnicoHomeFragment.java` | `onCreateView()` / `consultarActivoTecnico()` | Pantalla auxiliar de accesos directos del técnico que permite escanear un QR y consultar `api_obtenerActivoQR` en un diálogo. |
| `SolicitanteHomeFragment.java` | `onCreateView()` | Pantalla auxiliar de accesos directos para el rol Solicitante. |

---

### 8. Repositorio, base de datos local (Room), utilidades y red (Retrofit)

| Archivo | Función | Qué hace |
| --- | --- | --- |
| `repository/IncidentRepository.java` | `getInstance()` | Devuelve la instancia singleton del repositorio. |
| `repository/IncidentRepository.java` | `cargarIncidentes()` | Implementa la estrategia *offline-first*: lee primero caché y pendientes de Room, luego consulta `api_obtenerIncidentes` y actualiza Room. |
| `repository/IncidentRepository.java` | `registrarIncidente()` | Envía el formulario multipart a `api_registrarIncidente`; si falla la red, guarda el incidente y sus fotos localmente mediante `guardarOffline()`. |
| `repository/IncidentRepository.java` | `guardarOffline()` | Copia las fotos a almacenamiento interno (`filesDir/pendientes/`) e inserta el registro en la tabla `solicitudes_pendientes`. |
| `repository/IncidentRepository.java` | `copiarFotoALocal()` | Guarda físicamente una copia de cada foto adjunta offline para que no se pierda antes de sincronizar. |
| `repository/IncidentRepository.java` | `sincronizarPendientes()` | Recorre las solicitudes pendientes en Room (usando `AtomicBoolean` para evitar duplicados), valida QR si falta `id_activo`, las envía síncronamente al servidor y borra los archivos locales al completarse. |
| `repository/IncidentRepository.java` | `crearPartesFotosFromUris()` | Convierte URIs o rutas locales en partes multipart comprimidas para su envío. |
| `repository/IncidentRepository.java` | `mapearEntitiesYPendientesAEntries()` | Combina incidentes cacheados y solicitudes offline pendientes en una sola lista de `IncidentEntry` para la UI. |
| `repository/IncidentRepository.java` | `mapearEntriesAEntities()` | Convierte objetos `IncidentEntry` recibidos de la API en entidades `IncidenteEntity` para guardarlos en Room. |
| `local/AppDatabase.java` | `getInstance()` | Crea o devuelve la instancia singleton de la base de datos SQLite Room (versión 3) aplicando las migraciones `MIGRATION_1_2` y `MIGRATION_2_3`. |
| `local/AppDatabase.java` | `incidenteDao()` / `historialDao()` / `solicitudPendienteDao()` / `activoIncidenteDao()` | Proveen acceso a los cuatro DAOs de la base de datos local. |
| `local/IncidenteDAO.java` | `insertAll()` / `getIncidentesPorUsuario()` / `deleteByUsuario()` / `deleteAll()` | Inserta, consulta por usuario y limpia la tabla `incidentes_cache`. |
| `local/HistorialDAO.java` | `insertAll()` / `getHistorialPorIncidente()` / `deleteByIncidenteUsuario()` / `deleteByUsuario()` / `deleteAll()` | Gestiona el almacenamiento y consulta offline del historial de estados (`historial_cache`). |
| `local/SolicitudPendienteDAO.java` | `insert()` / `getPendientesPorUsuario()` / `actualizarEstado()` / `resetearEnviando()` / `deleteById()` / `deleteByUsuario()` | Gestiona la cola de incidentes creados sin internet (`solicitudes_pendientes`) y sus estados (`Pendiente`, `Enviando`, `Error`). |
| `local/ActivoIncidenteDAO.java` | `guardar()` / `obtener()` / `eliminar()` / `eliminarPorUsuario()` | Guarda y consulta en caché local (`activos_incidente_cache`) el equipo TI vinculado a cada incidente. |
| `util/SlaHelper.java` | `horasLimite()` | Devuelve las horas límite del SLA según prioridad (`Alta` = 4 h, `Media` = 24 h, `Baja` = 72 h). |
| `util/SlaHelper.java` | `calcularSla()` | Evalúa el estado del semáforo SLA (`SLA_VERDE`, `SLA_AMARILLO` si queda <25 %, `SLA_ROJO` si venció, `SLA_FINALIZADO` si está resuelto/cerrado). |
| `util/SlaHelper.java` | `colorSla()` / `colorPrioridad()` | Devuelve el código de color hexadecimal correspondiente al estado del SLA o prioridad. |
| `util/SlaHelper.java` | `textoSla()` / `formatearDuracion()` | Construye textos legibles como «SLA: quedan 2 h 15 min» o «SLA vencido hace 1 h». |
| `util/SlaHelper.java` | `parsearFecha()` / `formatearFecha()` | Convierte fechas GMT de la API a milisegundos epoch y viceversa. |
| `util/NetworkMonitor.java` | `onAvailable()` / `onCapabilitiesChanged()` / `onLost()` / `checkState()` | Escucha cambios de conectividad con `ConnectivityManager.NetworkCallback` y publica en `LiveData<Boolean>` si hay acceso real a internet. |
| `util/QrHelper.java` | `escanearQr()` | Abre el escáner de códigos de Google ML Kit (`GmsBarcodeScanning`) y devuelve el texto leído mediante `OnQrScannedListener`. |
| `util/RefrescoPeriodico.java` | `iniciar()` / `detener()` / `run()` | Ejecuta una tarea repetitiva cada cierto intervalo de milisegundos usando un `Handler` del hilo principal. |
| `util/WaveView.java` | `startWaveAnimation()` / `stopAnimation()` / `onDraw()` / `buildWavePath()` | Vista personalizada que dibuja y anima tres ondas sinusoidales superpuestas en la pantalla de carga (`SplashActivity`). |
| `Interface/JCPyAnyApi.java` | `auth()` | `POST auth` — Inicia sesión y obtiene el JWT y datos del usuario. |
| `Interface/JCPyAnyApi.java` | `obtenerIncidentes()` | `GET api_obtenerIncidentes` — Lista los incidentes visibles según el rol del usuario. |
| `Interface/JCPyAnyApi.java` | `obtenerActivoQR()` | `GET api_obtenerActivoQR/{p_codigo_qr}` — Consulta los datos de un activo TI mediante su código QR. |
| `Interface/JCPyAnyApi.java` | `obtenerDetalleIncidente()` | `GET api_obtenerIncidente/{p_id}` — Obtiene detalle completo, historial, fotos y activo de un incidente. |
| `Interface/JCPyAnyApi.java` | `buscarUsuariosPorRol()` | `GET api_buscarUsuarioRol/{p_rol}` — Filtra usuarios de la empresa por rol. |
| `Interface/JCPyAnyApi.java` | `obtenerTecnicosPorIncidente()` | `GET api_obtenerTecnicosIncidente/{p_id}` — Obtiene los técnicos elegibles para asignar a un incidente. |
| `Interface/JCPyAnyApi.java` | `insertarIncidente()` | `POST api_registrarIncidente` — Registra un nuevo incidente con campos y fotos adjuntas (`@Multipart`). |
| `Interface/JCPyAnyApi.java` | `asignarTecnico()` | `PUT api_asignarTecnico/{p_id}` — Asigna un técnico responsable al incidente. |
| `Interface/JCPyAnyApi.java` | `cambiarPrioridadIncidente()` | `PUT api_cambiarPrioridadIncidente/{p_id}` — Modifica la prioridad del incidente. |
| `Interface/JCPyAnyApi.java` | `cambiarEstadoIncidente()` | `PUT api_cambiarEstadoIncidente/{p_id}` — Cambia el estado del incidente registrando un comentario obligatorio. |
| `Interface/JCPyAnyApi.java` | `actualizarUbicacionTecnico()` | `POST api_actualizarUbicacionTecnico` — Envía las coordenadas GPS actuales del técnico. |
| `Interface/JCPyAnyApi.java` | `obtenerUbicacionesTecnicos()` | `GET api_ubicacionesTecnicos` — Obtiene las ubicaciones activas de los técnicos de la empresa. |
| `Interface/JCPyAnyApi.java` | `buscarSucursalNombre()` | `GET api_buscarSucursalNombre/{p_nombre}` — Busca sucursales por nombre. |
| `Interface/JCPyAnyApi.java` | `obtenerSucursales()` | `GET api_listarSucursales` — Lista todas las sucursales de la empresa. |
| `Interface/JCPyAnyApi.java` | `insertarSucursal()` | `POST api_insertarSucursal` — Crea una nueva sucursal. |
| `Interface/JCPyAnyApi.java` | `eliminarSucursal()` | `DELETE api_eliminarSucursal/{p_id}` — Elimina una sucursal por ID. |
| `Interface/JCPyAnyApi.java` | `obtenerUsuarios()` | `GET api_listarUsuarios` — Lista todos los colaboradores de la empresa. |
| `Interface/JCPyAnyApi.java` | `insertarUsuario()` | `POST api_insertarUsuario` — Registra un nuevo usuario colaborador. |
| `Interface/JCPyAnyApi.java` | `obtenerNotificaciones()` | `GET api_obtenerNotificaciones` — Obtiene las notificaciones del usuario autenticado. |
| `Interface/JCPyAnyApi.java` | `contarNotificacionesPendientes()` | `GET api_contarNotificacionesPendientes` — Devuelve el número de alertas sin leer. |
| `Interface/JCPyAnyApi.java` | `marcarNotificacionLeida()` | `PUT api_marcarNotificacionLeida/{p_id}` — Marca una notificación específica como leída. |
| `Interface/JCPyAnyApi.java` | `marcarTodasNotificacionesLeidas()` | `PUT api_marcarNotificacionesLeidas` — Marca todas las notificaciones del usuario como leídas. |
| `Interface/JCPyAnyApi.java` | `registrarFcmToken()` | `POST api_registrarFcmToken` — Asocia el token FCM del celular al usuario actual. |
| `Interface/JCPyAnyApi.java` | `eliminarFcmToken()` | `POST api_eliminarFcmToken` — Desvincula el token FCM al cerrar sesión. |
| `Interface/JCPyAnyApi.java` | `obtenerEstadisticasAdministrador()` | `GET api_estadisticasAdministrador` — Obtiene métricas y datos agregados para los reportes del administrador. |
| `Interface/JCPyAnyApi.java` | `obtenerMiPerfil()` | `GET api_miPerfil` — Obtiene los datos completos del perfil del usuario autenticado. |