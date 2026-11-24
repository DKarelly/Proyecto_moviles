# Cambios que podría pedir el profesor – IncidentApp

Cada punto dice **qué cambiar**, **en qué archivo/método y línea** y **qué código poner**.
Los números de línea son los de tu zip (si aplicas varios cambios en un mismo archivo, ve de abajo hacia arriba).

> **Servidor:** el zip solo trae la app. Los nombres del lado Flask/MySQL (`flask_app.py`, `incidentes_routes.py`, `bd.sql`, `api_cambiarEstadoIncidente`, etc.) los tomo de tus apuntes; **no vi esos archivos**, así que ahí te indico qué buscar, no la línea.

---

## 1. Cambiar las horas del SLA (ej. Alta = 2 h) o el % del amarillo

**Archivo:** `util/SlaHelper.java`

**Horas:** método `horasLimite()`, líneas **29–32**.

```java
if ("Alta".equalsIgnoreCase(prioridad)) return 2;    // línea 29 (antes 4)
if ("Media".equalsIgnoreCase(prioridad)) return 24;  // línea 30
if ("Baja".equalsIgnoreCase(prioridad)) return 72;   // línea 31
return 24;                                           // línea 32 (por defecto)
```

**Amarillo:** método `calcularSla()`, línea **46**. Hoy avisa cuando queda menos del 25 %:

```java
} else if (restanteMs < limiteMs * 0.50) {   // amarillo desde el 50 %
```

> Opcional: actualiza el comentario de las líneas 11–12 para que diga lo mismo. Las etiquetas del semáforo (`textoSla`, línea 64) usan `horasLimite()`, así que se ajustan solas.

---

## 2. Agregar un filtro nuevo (ej. por categoría)

Las categorías ya existen: `AddIncidentFragment` línea **195** (`Red, Hardware, Software, Acceso, Impresora, Otro`) y `IncidentEntry.categoria`.

### (a) `res/layout/fragment_incident_list.xml`
**Dónde:** debajo de la línea **250** (`</HorizontalScrollView>` del filtro de prioridad). Copia ese bloque completo (el `HorizontalScrollView` que empieza ~línea 198, con el `TextView` título que tiene encima) y cambia los ids:

```xml
<com.google.android.material.button.MaterialButton
    android:id="@+id/btn_category_todas"
    style="@style/Widget.MaterialComponents.Button.OutlinedButton"
    android:layout_width="wrap_content"
    android:layout_height="40dp"
    android:text="Todas"
    android:textAllCaps="false"
    app:cornerRadius="14dp" />

<com.google.android.material.button.MaterialButton
    android:id="@+id/btn_category_red"
    style="@style/Widget.MaterialComponents.Button.OutlinedButton"
    android:layout_width="wrap_content"
    android:layout_height="40dp"
    android:layout_marginStart="5dp"
    android:text="Red"
    android:textAllCaps="false"
    app:cornerRadius="14dp" />

<!-- repite para Hardware, Software, Acceso, Impresora (btn_category_hardware, ...) -->
```

### (b) `IncidentListFragment.java`

**Variable** – debajo de la línea **39**:

```java
    private String filtroCategoria = "Todas";
```

**Listeners** – debajo del listener de Baja (línea **176**), en el mismo método donde están los demás:

```java
        binding.btnCategoryTodas.setOnClickListener(v -> seleccionarCategoria("Todas"));
        binding.btnCategoryRed.setOnClickListener(v -> seleccionarCategoria("Red"));
        binding.btnCategoryHardware.setOnClickListener(v -> seleccionarCategoria("Hardware"));
        binding.btnCategorySoftware.setOnClickListener(v -> seleccionarCategoria("Software"));
        binding.btnCategoryAcceso.setOnClickListener(v -> seleccionarCategoria("Acceso"));
        binding.btnCategoryImpresora.setOnClickListener(v -> seleccionarCategoria("Impresora"));
```

**Estado inicial** – debajo de la línea **196** (`seleccionarPrioridad("Todas");`):

```java
        seleccionarCategoria("Todas");
```

**Método nuevo** – debajo de `seleccionarPrioridad()` (línea **271**), copiado de ella:

```java
    private void seleccionarCategoria(String categoria) {

        if (binding == null) return;

        filtroCategoria = categoria;

        estilizar(binding.btnCategoryTodas, "Todas".equalsIgnoreCase(categoria));
        estilizar(binding.btnCategoryRed, "Red".equalsIgnoreCase(categoria));
        estilizar(binding.btnCategoryHardware, "Hardware".equalsIgnoreCase(categoria));
        estilizar(binding.btnCategorySoftware, "Software".equalsIgnoreCase(categoria));
        estilizar(binding.btnCategoryAcceso, "Acceso".equalsIgnoreCase(categoria));
        estilizar(binding.btnCategoryImpresora, "Impresora".equalsIgnoreCase(categoria));

        filtrar();
    }
```

### (c) `filtrar()` (líneas 293–371)

Debajo de la línea **305** (`String prioridadFiltro = ...`):

```java
        String categoriaFiltro = normalizarFiltro(filtroCategoria);
```

Debajo de `coincidePrioridad` (línea **324**):

```java
            boolean coincideCategoria =
                    "todas".equals(categoriaFiltro)
                            || normalizarFiltro(x.categoria).equals(categoriaFiltro);
```

En el `if` final (líneas **352–354**) súmalo:

```java
            if (coincideEstado
                    && coincidePrioridad
                    && coincideCategoria
                    && coincideTexto) {
```

---

## 3. Hacer el comentario más exigente (ej. mínimo 10 caracteres)

**Archivo:** `IncidentDetailFragment.java`. Hay **dos** diálogos con la misma validación:

- `mostrarDialogoCambioEstadoAdmin()` (cerrar / reabrir): líneas **1284–1288**
- `mostrarDialogoCambioEstado()` (técnico): líneas **1339–1341**

Cambia la condición y el mensaje en ambos:

```java
if (comentario.isEmpty() || comentario.length() < 10) {
    inputComentario.setError("El comentario debe tener al menos 10 caracteres");
    return;
}
```

**Servidor:** en `api_cambiarEstadoIncidente`, paso de validar `comentario`, agrega `or len(comentario.strip()) < 10` y devuelve el error con el mismo mensaje (si no, alguien puede saltarse la app).

---

## 4. Cambiar el mínimo de contraseña (o pedir un requisito más)

**Archivo:** `AddCollaboratorFragment.java`, líneas **231–236**.

```java
        if (password.length() < 10) {
            binding.tilCollaboratorPassword.setError(
                    "La contraseña debe tener al menos 10 caracteres"
            );
            return;
        }
```

Si piden también un número: debajo de la línea **236**:

```java
        if (!password.matches(".*\\d.*")) {
            binding.tilCollaboratorPassword.setError("Debe incluir al menos un número");
            return;
        }
```

---

## 5. Cambiar el máximo de fotos o su tamaño

**App – `AddIncidentFragment.java`:**
- Línea **84**: `MAX_FOTOS = 2` · Línea **85**: `MAX_TAMANO_FOTO = 5 * 1024 * 1024` (5 MB).
- Ojo: la línea **~496** tiene el texto fijo `"Solo puedes adjuntar 2 fotografías."`; cámbialo por:

```java
"Solo puedes adjuntar " + MAX_FOTOS + " fotografías."
```

- **Si subes de 2 a 3 fotos**, la cola offline también guarda solo dos: `local/SolicitudPendienteEntity.java` (`ruta_foto1`, `ruta_foto2`, líneas 17–18) y `IncidentRepository.java` (líneas ~330–337, donde arma `f1` y `f2`). Habría que agregar `ruta_foto3` y una `Migration` (ver punto 11).

**Servidor – `incidentes_routes.py`:** `len(archivos) > 2` y `MAX_FOTO_INCIDENTE_BYTES`.

---

## 6. Agregar una validación al registro (ej. título mínimo 5 letras)

**Archivo:** `AddIncidentFragment.java`, método `insertarIncidente()`. La validación actual está en las líneas **349–354** (`titulo.isEmpty() || descripcion.isEmpty()`). Debajo de la línea **354**:

```java
        if (titulo.length() < 5) {
            Snackbar.make(binding.getRoot(),
                    "El título debe tener al menos 5 caracteres",
                    Snackbar.LENGTH_LONG).show();
            return;
        }

        if (descripcion.length() < 10) {
            Snackbar.make(binding.getRoot(),
                    "La descripción debe tener al menos 10 caracteres",
                    Snackbar.LENGTH_LONG).show();
            return;
        }
```

---

## 7. Cambiar cada cuánto se refresca la lista

Todos usan `new RefrescoPeriodico(30000, ...)` (milisegundos; 30000 = 30 s):

| Pantalla | Archivo | Línea |
|----------|---------|-------|
| Lista de incidentes | `IncidentListFragment.java` | **43** |
| Alertas | `AlertsFragment.java` | **45** |
| Mapa | `MapFragment.java` | **1068** |
| Reportes | `AdminReportsFragment.java` | **65** |
| Contador de alertas (barra inferior) | `MainActivity.java` | **50** |

```java
new RefrescoPeriodico(10000, () -> {   // cada 10 s
```

---

## 8. Cambiar quién ve un botón o una pestaña

### Barra inferior – `MainActivity.java`
Hoy Reportes, Mapa y Gestión son solo del Administrador (líneas **216–236**); el botón "+" (FAB) es solo del Solicitante (líneas **383–392**).

**Ejemplo: que el Técnico también vea el Mapa.**

Debajo de la línea **210** (`String rol = ...`):

```java
        boolean esTecnico = "Técnico".equalsIgnoreCase(rol);
        boolean veMapa = esAdministradorEmpresa || esTecnico;
```

Línea **224–226**, línea **235–236** y el guard de la línea **263**: cambia `esAdministradorEmpresa` por `veMapa` en el mapa:

```java
        binding.navMap.setVisibility(veMapa ? View.VISIBLE : View.GONE);   // líneas 224-226
        binding.navMap.setEnabled(veMapa);                                  // línea 235
        binding.navMap.setClickable(veMapa);                                // línea 236
        // dentro de binding.navMap.setOnClickListener:
        if (!veMapa) return;                                                // línea 263
```

### Botones del detalle – `IncidentDetailFragment.mostrarIncidente()`
Un bloque por rol:
- Administrador: línea **346**
- Técnico: línea **397** (`btnCambiarEstado` visible según `puedeCambiar`, líneas 402–408)
- Solicitante: línea **412** (todo oculto: líneas 414–417)

**Ejemplo: que el Solicitante pueda ver el botón de cambiar estado** – línea **416**:

```java
            binding.btnCambiarEstado.setVisibility(View.VISIBLE);
```

---

## 9. Cambiar el texto o el color de un mensaje

- **Buscar un texto:** `Ctrl+Shift+F` y escribe el mensaje tal cual.
- **Colores del semáforo y de la prioridad:** `util/SlaHelper.java`, constantes `COLOR_*` (líneas **21–25**); `colorPrioridad()` en líneas 86–91.
- **Chip de prioridad en las tarjetas:** `IncidentCardRecyclerViewAdapter.aplicarChipPrioridad()` (línea **129**).
- **Colores generales de la app:** `res/values/colors.xml` (por ejemplo `colorPrimary` línea 4, `textDanger` línea 11).
- **Títulos de pantallas:** `MainActivity.java` líneas **399–428** (`"Mapa de empresas"`, `"Mi perfil"`, `"Gestión"`, …).
- **Mensaje de sesión vencida:** `util/SesionHelper.java` línea **68** (`"Tu sesión expiró. Inicia sesión nuevamente."`).

Ejemplo (rojo más oscuro en prioridad Alta): `SlaHelper.java` línea **23**:

```java
public static final int COLOR_ROJO = 0xFFB71C1C;
```

---

## 10. Cambiar el intervalo del GPS

**Archivo:** `UbicacionTecnicoService.java`, método `iniciarActualizacionesGPS()`, líneas **199–205**.

```java
        LocationRequest solicitud = new LocationRequest.Builder(
                Priority.PRIORITY_HIGH_ACCURACY,
                10000L                          // línea 201: cada cuánto pide ubicación (ms)
        )
                .setMinUpdateIntervalMillis(5000L)   // línea 203: lo más rápido permitido
                .setMinUpdateDistanceMeters(10f)     // línea 204: solo si se movió 10 m
                .build();
```

---

## 11. Agregar un campo nuevo a incidentes (ej. «piso»), de punta a punta

### Servidor
1. **MySQL:** `ALTER TABLE incidentes ADD COLUMN piso VARCHAR(20) NULL;`
2. **Flask:** en `api_registrarIncidente` leer `request.form.get('piso')` y agregarlo al `INSERT`; devolver `piso` en los `SELECT` de listado y de detalle.

### App – pantalla de registro
**`res/layout/fragment_add_incident.xml`:** debajo del bloque de descripción (el `TextInputLayout` `descripcion_incident_text_input`, línea **96**) copia ese bloque y cambia ids a `piso_incident_text_input` y `piso_edit_text`.

**`AddIncidentFragment.java`, `insertarIncidente()`:**
- Debajo de la línea **346**:

```java
        String piso = binding.pisoEditText.getText() != null
                ? binding.pisoEditText.getText().toString().trim() : "";
```

- Debajo de la línea **405** (`campos.put("prioridad", ...)`):

```java
        campos.put("piso", RequestBody.create(tipoTexto, piso));
```

- En la llamada `registrarIncidente(...)` (líneas **438–449**) agrega `piso,` después de `prioridad,` (línea 445).

### App – Repository (`repository/IncidentRepository.java`)
- Firma del método (líneas **132–135**): agrega `String piso,` después de `String prioridad,`.
- Debajo de la línea **150** (`campos.put("prioridad", ...)`):

```java
        campos.put("piso", RequestBody.create(tipoTexto, piso == null ? "" : piso));
```

- Si se guarda sin internet: debajo de la línea **218** (`entity.categoria = categoria;`) → `entity.piso = piso;` y debajo de la línea **320** (`campos.put("prioridad", ... sol.prioridad)`) → `campos.put("piso", RequestBody.create(tipoTexto, sol.piso == null ? "" : sol.piso));`
- Mapeos entre clases: agrega `piso` junto a `categoria` en las líneas **413**, **431** y **456**.

### App – modelos
- `network/IncidentEntry.java`, debajo de la línea **8**: `public String piso;`
- `model/RptaDetalleIncidente.java`, dentro de `Incidente`, debajo de la línea **42**: `public String piso;`
- Mostrarlo en el detalle: `IncidentDetailFragment.java`, debajo de la línea **275**:

```java
        binding.detailPiso.setText(valorSeguro(incidente.piso, "—"));
```

(y un `TextView` con id `detail_piso` en `fragment_incident_detail.xml`).

### App – Room (caché local)
- `local/IncidenteEntity.java`, debajo de la línea **13**: `public String piso;`
- `local/SolicitudPendienteEntity.java`, debajo de la línea **13**: `public String piso;`
- `local/AppDatabase.java`:
  - Línea **20**: `version = 4,`
  - Debajo de la línea **75** (cierre de `MIGRATION_2_3`):

```java
    private static final Migration MIGRATION_3_4 =
            new Migration(3, 4) {

                @Override
                public void migrate(@NonNull SupportSQLiteDatabase db) {
                    db.execSQL("ALTER TABLE `incidentes_cache` ADD COLUMN `piso` TEXT");
                    db.execSQL("ALTER TABLE `solicitudes_pendientes` ADD COLUMN `piso` TEXT");
                }
            };
```

  - Líneas **94–97**: `.addMigrations(MIGRATION_1_2, MIGRATION_2_3, MIGRATION_3_4)`

> Si olvidas subir la versión o escribir la migración, la app se cae al abrir la base (error de esquema de Room).

---

## 12. Agregar un endpoint nuevo (ej. eliminar un usuario)

1. **Flask:** función con `@app.route('/api_eliminarUsuario/<int:p_id>', methods=['DELETE'])` y `@jwt_required()` en el controlador de usuarios.
2. **Modelos (`model/`):** si la respuesta es `code/msge/data` puedes reutilizar `RptaInsertarUsuario`; si no, crea una clase `RptaEliminarUsuario` (copia `RptaInsertarUsuario`).
3. **`Interface/JCPyAnyApi.java`:** debajo de la línea **154** (después de `insertarUsuario`), copiando el patrón de `eliminarSucursal` (líneas **139–141**):

```java
    @DELETE("api_eliminarUsuario/{p_id}")
    Call<RptaInsertarUsuario> eliminarUsuario(
            @Header("Authorization") String authorization,
            @Path("p_id") int idUsuario
    );
```

4. **Llamarlo** (por ejemplo desde `AddCollaboratorFragment`, copiando cómo se llama `insertarUsuario`):

```java
api.eliminarUsuario("JWT " + token, idUsuario).enqueue(new Callback<RptaInsertarUsuario>() {
    @Override
    public void onResponse(@NonNull Call<RptaInsertarUsuario> call,
                           @NonNull Response<RptaInsertarUsuario> response) {
        if (!isAdded() || binding == null) return;
        if (response.isSuccessful() && response.body() != null && response.body().getCode() == 1) {
            mostrarMensaje("Usuario eliminado");
        } else {
            mostrarMensaje("No se pudo eliminar");
        }
    }

    @Override
    public void onFailure(@NonNull Call<RptaInsertarUsuario> call, @NonNull Throwable t) {
        if (!isAdded() || binding == null) return;
        mostrarMensaje("Sin conexión");
    }
});
```

---

## 13. Cambiar la URL del servidor

**Archivo:** `res/values/strings.xml`, línea **77**, `dominioWS`. Debe terminar en `/` (Retrofit lo exige).

```xml
<string name="dominioWS">https://tu-nuevo-dominio.com/</string>
```

---

## 14. Cambiar cuánto dura la sesión

**Servidor:** `flask_app.py`, `JWT_EXPIRATION_DELTA` (ej. `timedelta(hours=8)`; para probar en clase, `timedelta(minutes=1)`).

**App:** no hay que tocar nada. Cuando el token vence, el servidor responde 401 y la app llama a `SesionHelper.cerrarSesionPorVencimiento()`, que muestra el Toast de `SesionHelper.java` línea **68** y manda al login.

---

## 15. Agregar un estado o categoría nueva

### Categoría nueva (ej. «Redes sociales»)
- **BD:** si `categoria` es `ENUM` en `bd.sql`, agrega el valor con `ALTER TABLE ... MODIFY`.
- **Servidor:** la lista de categorías válidas en `api_registrarIncidente`.
- **App:** `AddIncidentFragment.java`, línea **195**:

```java
String[] categorias = {"Red", "Hardware", "Software", "Acceso", "Impresora", "Redes sociales", "Otro"};
```

  (déjala antes de `"Otro"`: el código de las líneas 367–376 trata `"Otro"` como categoría personalizada). Si hiciste el filtro del punto 2, agrega también su botón.

### Estado nuevo (ej. «En espera»)
- **BD:** `ENUM` del estado en `bd.sql`.
- **Servidor:** lista de estados válidos y transiciones en `api_cambiarEstadoIncidente`.
- **App:**
  - Filtro: botón nuevo en `fragment_incident_list.xml` (líneas 135–184), listener (líneas 139–156) y línea en `seleccionarEstado()` (líneas 227–249) de `IncidentListFragment`.
  - Transiciones del técnico: `IncidentDetailFragment.mostrarDialogoCambioEstado()` líneas **1306–1312**, y quién puede cambiar: `mostrarIncidente()` líneas **402–404**.
  - Si es un estado "final" (no cuenta para el SLA): `SlaHelper.calcularSla()` línea **37**.
  - Color/etiqueta del estado en las tarjetas: busca `"En proceso"` con `Ctrl+Shift+F` y copia cada ocurrencia.

---

## 16. Agregar una prioridad nueva (ej. «Crítica» = 1 h)

- **`SlaHelper.java`:** `horasLimite()` línea **29** (agrega `if ("Crítica".equalsIgnoreCase(prioridad)) return 1;`) y `colorPrioridad()` línea **87**.
- **`AddIncidentFragment.java`:** array de la línea **216** (`"🔴 Alta", ...`) y la conversión de las líneas **384–388** (hoy usa `contains("Alta")` / `contains("Baja")`; agrega `contains("Crítica")`).
- **`IncidentCardRecyclerViewAdapter.aplicarChipPrioridad()`** línea **129** (color del chip).
- **Filtro** del punto 2, pero para prioridad: botón nuevo + línea en `seleccionarPrioridad()` (líneas 252–271).
- **Servidor/BD:** el `ENUM` de prioridad y la lista de validación.

---

## 17. Cambiar la duración del Splash

**Archivo:** `SplashActivity.java`, línea **50**: `handler.postDelayed(finishRunnable, 3500);` (milisegundos). La animación del logo arranca en la línea **47** (`2100`); mantén ese valor menor que el de la línea 50.

```java
handler.postDelayed(finishRunnable, 2500);
```

---

## 18. Agregar un rol al registrar colaboradores

**Archivo:** `AddCollaboratorFragment.java`, línea **78**:

```java
Arrays.asList("Técnico", "Solicitante", "Administrador")
```

**Servidor:** el rol debe existir en la tabla de roles / `ENUM` y estar aceptado en `api_insertarUsuario`. En la app, los roles se comparan por texto (`"Administrador"`, `"Técnico"`, `"Solicitante"`) en `MainActivity` y `IncidentDetailFragment`, así que escribe el nombre exactamente igual.

---

# Más cambios (19–33)

## 19. Cambiar el color de una prioridad o de un estado

**De qué trata:** los colores están escritos **en tres lugares distintos** y no se comparten. Si el profesor pide "que Alta sea morada", hay que cambiarlos todos o la app se ve inconsistente.

| Dónde se ve | Archivo / método | Líneas |
|-------------|------------------|--------|
| Texto del semáforo SLA y `colorPrioridad()` | `util/SlaHelper.java` (`COLOR_ROJO`, `COLOR_NARANJA`, `COLOR_VERDE`) | **21–25**, **86–91** |
| Chip de prioridad en la tarjeta | `IncidentCardRecyclerViewAdapter.aplicarChipPrioridad()` | **129–145** |
| Chip de estado en la tarjeta | `IncidentCardRecyclerViewAdapter.aplicarChipEstado()` | **148–171** |
| Gráficos de Reportes | `AdminReportsFragment.colorPrioridad()` y `colorEstado()` | **597–634** |

**Ejemplo (Alta en morado):**

`IncidentCardRecyclerViewAdapter.java`, líneas **130–131** (el color por defecto es el de Alta):

```java
        int bg = Color.parseColor("#EDE7F6");
        int fg = Color.parseColor("#6A1B9A");
```

`AdminReportsFragment.java`, línea **600**:

```java
            return Color.parseColor("#6A1B9A");
```

`SlaHelper.java`, línea **87**:

```java
        if ("Alta".equalsIgnoreCase(prioridad)) return 0xFF6A1B9A;
```

---

## 20. Eliminar una sucursal (el endpoint ya existe, falta el botón)

**De qué trata:** `JCPyAnyApi.eliminarSucursal()` (líneas **139–141**) está declarado pero **ninguna pantalla lo llama**. Falta el botón en la tarjeta y la llamada.

### (a) `res/layout/usat_branch_card.xml`
**Dónde:** debajo de la línea **68** (`</LinearLayout>` interno) y antes de la línea **70**.

```xml
        <com.google.android.material.button.MaterialButton
            android:id="@+id/btn_delete_branch"
            style="@style/Widget.MaterialComponents.Button.TextButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="end"
            android:text="Eliminar"
            android:textAllCaps="false"
            android:textColor="@color/textDanger" />
```

### (b) `BranchCardViewHolder.java`
Debajo de la línea **13**: `public View branchDelete;`
Debajo de la línea **20**:

```java
        branchDelete = itemView.findViewById(R.id.btn_delete_branch);
```

### (c) `BranchCardRecyclerViewAdapter.java`
Reemplaza las líneas **15–19** (campo + constructor):

```java
    public interface OnEliminarListener {
        void onEliminar(SucursalEntry sucursal);
    }

    private final List<SucursalEntry> branchList;
    private final OnEliminarListener listener;

    public BranchCardRecyclerViewAdapter(List<SucursalEntry> branchList,
                                         OnEliminarListener listener) {
        this.branchList = branchList;
        this.listener = listener;
    }
```

Debajo de la línea **35** (`holder.branchId.setText(...)`), dentro del `if`:

```java
            holder.branchDelete.setOnClickListener(v -> {
                if (listener != null) listener.onEliminar(branch);
            });
```

### (d) `BranchListFragment.java`
Línea **433–434**, cambia la creación del adaptador:

```java
        BranchCardRecyclerViewAdapter adapter =
                new BranchCardRecyclerViewAdapter(filtradas, this::confirmarEliminarSucursal);
```

Métodos nuevos, debajo de `cargarSucursales()` (después de su cierre):

```java
    private void confirmarEliminarSucursal(SucursalEntry sucursal) {
        new androidx.appcompat.app.AlertDialog.Builder(requireContext())
                .setTitle("Eliminar sucursal")
                .setMessage("¿Eliminar \"" + sucursal.nombre + "\"?")
                .setNegativeButton("Cancelar", null)
                .setPositiveButton("Eliminar", (d, w) -> eliminarSucursal(sucursal))
                .show();
    }

    private void eliminarSucursal(SucursalEntry sucursal) {
        String token = sharedPref.getString("TOKEN_JWT", "");
        if (token.isEmpty()) return;

        api.eliminarSucursal("JWT " + token, sucursal.id)
                .enqueue(new Callback<RptaInsertarSucursal>() {
                    @Override
                    public void onResponse(@NonNull Call<RptaInsertarSucursal> call,
                                           @NonNull Response<RptaInsertarSucursal> response) {
                        if (!isAdded() || binding == null) return;

                        if (response.isSuccessful() && response.body() != null
                                && response.body().getCode() == 1) {
                            android.widget.Toast.makeText(requireContext(),
                                    "Sucursal eliminada", android.widget.Toast.LENGTH_SHORT).show();
                            cargarSucursales();
                        } else {
                            android.widget.Toast.makeText(requireContext(),
                                    "No se pudo eliminar (¿tiene incidentes asociados?)",
                                    android.widget.Toast.LENGTH_LONG).show();
                        }
                    }

                    @Override
                    public void onFailure(@NonNull Call<RptaInsertarSucursal> call,
                                          @NonNull Throwable t) {
                        if (!isAdded() || binding == null) return;
                        android.widget.Toast.makeText(requireContext(),
                                "Sin conexión", android.widget.Toast.LENGTH_SHORT).show();
                    }
                });
    }
```

Imports: `RptaInsertarSucursal` (`com.example.py_damb2026ii.model.RptaInsertarSucursal`).

> **Servidor:** en `api_eliminarSucursal` decide qué pasa si la sucursal tiene incidentes o usuarios (error 409 o eliminación en cascada). Si falla por clave foránea, la app mostrará el mensaje de la rama `else`.

---

## 21. Ampliar la búsqueda de la lista (por solicitante, técnico o sucursal)

**De qué trata:** hoy el buscador solo mira título, descripción, código e id (`filtrar()`, líneas **337–347**), aunque `IncidentEntry` ya trae `solicitante`, `tecnico` y `sucursal`.

**`IncidentListFragment.java`**

Debajo de la línea **341** (`String id = String.valueOf(x.id);`):

```java
            String solicitante = x.solicitante == null ? "" : x.solicitante.toLowerCase(Locale.ROOT);
            String tecnico = x.tecnico == null ? "" : x.tecnico.toLowerCase(Locale.ROOT);
            String sucursal = x.sucursal == null ? "" : x.sucursal.toLowerCase(Locale.ROOT);
```

En `coincideTexto`, debajo de la línea **346** (`|| codigo.contains(q)`):

```java
                    || solicitante.contains(q)
                    || tecnico.contains(q)
                    || sucursal.contains(q)
```

**Texto del buscador:** `res/layout/fragment_incident_list.xml`, línea **103**:

```xml
                android:hint="Buscar por ticket, título, solicitante o sucursal"
```

---

## 22. Ordenar la lista (por prioridad y antigüedad)

**De qué trata:** `filtrar()` entrega la lista en el orden que llega del servidor. Para ordenar por prioridad (Alta primero) y luego por fecha:

**`IncidentListFragment.java`**

Debajo de la línea **358** (cierre del `for`) y antes de `adapter.updateData(salida);` (línea **360**):

```java
        java.util.Collections.sort(salida, (a, b) -> {
            int pa = pesoPrioridad(a.prioridad);
            int pb = pesoPrioridad(b.prioridad);
            if (pa != pb) return Integer.compare(pa, pb);
            return Long.compare(
                    com.example.py_damb2026ii.util.SlaHelper.parsearFecha(a.fecha_registro),
                    com.example.py_damb2026ii.util.SlaHelper.parsearFecha(b.fecha_registro));
        });
```

Método nuevo, debajo de `normalizarFiltro()` (línea **289**):

```java
    private int pesoPrioridad(String prioridad) {
        if ("Alta".equalsIgnoreCase(prioridad)) return 0;
        if ("Media".equalsIgnoreCase(prioridad)) return 1;
        if ("Baja".equalsIgnoreCase(prioridad)) return 2;
        return 3;
    }
```

> Para "más recientes primero" cambia el último `Long.compare(a, b)` por `Long.compare(b, a)` (intercambia los dos argumentos).

---

## 23. Cambiar el rango de fechas inicial de Reportes

**De qué trata:** hoy abre en la **semana actual** (lunes a domingo). `AdminReportsFragment.configurarFechasIniciales()`, líneas **128–147**.

**Últimos 30 días:** reemplaza las líneas **130–138**:

```java
        Calendar fin = Calendar.getInstance();
        Calendar inicio = (Calendar) fin.clone();
        inicio.add(Calendar.DAY_OF_MONTH, -30);
```

**Mes actual:** reemplaza las líneas **130–138**:

```java
        Calendar inicio = Calendar.getInstance();
        inicio.set(Calendar.DAY_OF_MONTH, 1);

        Calendar fin = (Calendar) inicio.clone();
        fin.set(Calendar.DAY_OF_MONTH, fin.getActualMaximum(Calendar.DAY_OF_MONTH));
```

Las líneas 140–146 (formato y `actualizarTextosFechas()`) se quedan igual.

---

## 24. Mapa: colores de marcadores y zoom

**`MapFragment.java`**

| Qué | Línea(s) | Valor actual |
|-----|----------|--------------|
| Técnico en campo | **460–461** | `HUE_RED` |
| Técnico seleccionado | **476–478** | `HUE_ORANGE` |
| Sucursal | **651–652** | `HUE_AZURE` |
| Sucursal al deseleccionar | **749–750** | `HUE_AZURE` (debe coincidir con la 651) |
| Sucursal seleccionada | **762–763** | `HUE_GREEN` |
| Zoom al acercar a un técnico | **534** | `16f` |
| Zoom con una sola sucursal | **714** | `15f` |
| Zoom de respaldo | **729** | `12f` |
| Margen al ajustar varias sucursales | **723** | `150` px |

Ejemplo (técnicos en violeta):

```java
.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_VIOLET))
```

---

## 25. Cambiar el formato de fecha

- **Tarjetas de la lista:** `IncidentCardRecyclerViewAdapter.formatearFechaCliente()`, línea **186** (`"dd MMM yyyy · h:mm a"`) y línea **189** (reemplazo de AM/PM). Para 24 horas:

```java
            SimpleDateFormat salida =
                    new SimpleDateFormat("dd/MM/yyyy HH:mm", new Locale("es", "PE"));

            return salida.format(fecha);   // reemplaza líneas 188-191
```

- **Detalle y otros textos:** `SlaHelper.formatearFecha()`, línea **115** (`"dd/MM/yyyy HH:mm"`).
- **Zona horaria:** el servidor envía la fecha en GMT; el adaptador la interpreta así en la línea **179** y la muestra en la hora del teléfono.

---

## 26. Limitar la longitud del título (con contador)

**Archivo:** `res/layout/fragment_add_incident.xml`

En el `TextInputLayout` del título (`titulo_incident_text_input`), agrega estos atributos en la línea **82** (antes del `>`):

```xml
            app:counterEnabled="true"
            app:counterMaxLength="60"
```

En el `TextInputEditText` (`titulo_edit_text`), debajo de la línea **90**:

```xml
                android:maxLength="60"
```

**Servidor/BD:** la columna `titulo` debe tener al menos ese largo (`VARCHAR(60)` o más) y validar `len(titulo) <= 60` en `api_registrarIncidente`.

---

## 27. Cambiar la calidad o resolución de las fotos

**`AddIncidentFragment.comprimirFoto()`**
- Resolución máxima: líneas **736–737** (`1600` px).
- Calidades JPEG que prueba: línea **763** (`{85, 75, 65}`).

> **Ojo, hay un detalle importante:** en la línea **419** se llama `crearPartesFotos()` (que usa `comprimirFoto`), pero el resultado `partesFotos` no se vuelve a usar; a `registrarIncidente` le pasas `fotosSeleccionadas` (los `Uri`, línea **449**) y `IncidentRepository.crearPartesFotosFromUris()` (líneas **383–400**) lee el archivo **original sin comprimir**. Por eso cambiar la calidad en `AddIncidentFragment` solo sirve de validación, no cambia lo que se sube.

Para que el envío use la foto comprimida:

### Archivo nuevo `util/FotoHelper.java`

```java
package com.example.py_damb2026ii.util;

import android.content.Context;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.net.Uri;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;

public final class FotoHelper {

    public static final int MAX_LADO_PX = 1600;
    public static final int MAX_BYTES = 5 * 1024 * 1024;
    private static final int[] CALIDADES = {85, 75, 65};

    private FotoHelper() { }

    public static byte[] comprimir(Context ctx, Uri uri) throws IOException {
        BitmapFactory.Options op = new BitmapFactory.Options();
        op.inJustDecodeBounds = true;
        try (InputStream in = ctx.getContentResolver().openInputStream(uri)) {
            BitmapFactory.decodeStream(in, null, op);
        }
        if (op.outWidth <= 0 || op.outHeight <= 0) {
            throw new IOException("La imagen no es válida.");
        }

        int muestra = 1;
        while (op.outWidth / muestra > MAX_LADO_PX || op.outHeight / muestra > MAX_LADO_PX) {
            muestra *= 2;
        }
        op.inJustDecodeBounds = false;
        op.inSampleSize = muestra;

        Bitmap bmp;
        try (InputStream in = ctx.getContentResolver().openInputStream(uri)) {
            bmp = BitmapFactory.decodeStream(in, null, op);
        }
        if (bmp == null) throw new IOException("No se pudo procesar la fotografía.");

        ByteArrayOutputStream out = new ByteArrayOutputStream();
        for (int calidad : CALIDADES) {
            out.reset();
            bmp.compress(Bitmap.CompressFormat.JPEG, calidad, out);
            if (out.size() <= MAX_BYTES) break;
        }
        bmp.recycle();

        if (out.size() > MAX_BYTES) throw new IOException("La fotografía supera el límite de 5 MB.");
        return out.toByteArray();
    }
}
```

### `repository/IncidentRepository.java`
Dentro de `crearPartesFotosFromUris()`, reemplaza las líneas **389–397** (de `InputStream is = ...` a `RequestBody body = ...`):

```java
                byte[] imagen = com.example.py_damb2026ii.util.FotoHelper.comprimir(context, uri);
                RequestBody body = RequestBody.create(MediaType.parse("image/jpeg"), imagen);
```

(la línea 398, `partes.add(...)`, se queda igual).

---

## 28. Validar mejor los datos de una sucursal (ej. coordenadas dentro de Perú)

**`AddBranchFragment.java`**

**Nombre mínimo** – cambia la condición de la línea **63**:

```java
        if (nombre.length() < 3) {
            binding.nombreSucursalInput.setError("El nombre debe tener al menos 3 caracteres");
            return;
        }
```

**Coordenadas de Perú (aproximado)** – reemplaza los rangos de las líneas **84** y **89**:

```java
            if (latitud < -18.5 || latitud > 0.1) {                 // línea 84
                binding.latitudSucursalInput.setError("La latitud debe estar dentro de Perú");
                return;
            }

            if (longitud < -81.5 || longitud > -68.5) {             // línea 89
                binding.longitudSucursalInput.setError("La longitud debe estar dentro de Perú");
                return;
            }
```

---

## 29. Que «Administrador General» tenga los mismos permisos que «Administrador»

**De qué trata:** `ProfileFragment` ya reconoce el rol `"Administrador General"` (líneas **177** y **185**), pero el resto de la app solo compara con `"Administrador"`: `MainActivity` (líneas **213** y **442–445**), `IncidentDetailFragment` (líneas **346** y **1650–1653**) e `IncidentListFragment` (línea **87**). Con ese rol no verías Reportes, Mapa ni Gestión.

### Archivo nuevo `util/RolHelper.java`

```java
package com.example.py_damb2026ii.util;

public final class RolHelper {

    private RolHelper() { }

    public static boolean esAdministrador(String rol) {
        return "Administrador".equalsIgnoreCase(rol)
                || "Administrador General".equalsIgnoreCase(rol);
    }
}
```

### Reemplazos
- `MainActivity.java`, línea **212–213**: 

```java
        boolean esAdministradorEmpresa = RolHelper.esAdministrador(rol);
```

- `MainActivity.java`, línea **444**: `return RolHelper.esAdministrador(rol);`
- `IncidentDetailFragment.java`, línea **346**: `if (RolHelper.esAdministrador(rol)) {` y línea **1652**: `return RolHelper.esAdministrador(rol);`
- `IncidentListFragment.java`, línea **87**: `RolHelper.esAdministrador(rol) ? "Todos los incidentes" : ...`

Import en cada archivo: `import com.example.py_damb2026ii.util.RolHelper;`

---

## 30. Alertas: cambiar el ícono/color por tipo o agregar un tipo nuevo

**Archivo:** `NotificacionAdapter.java`, método que asigna el ícono (líneas **142–191**). El tipo viene del servidor en `item.getTipo()`.

Ejemplo, tipo nuevo `"comentario"`: **reemplaza la línea 182** (la `}` que cierra el bloque `sla`) por este bloque, que ya incluye el cierre:

```java
        } else if (tipo.contains("comentario")) {

            simbolo = "✎";
            fondo = Color.parseColor("#EFE7F6");
            texto = Color.parseColor("#7E57C2");

        }
```

Para cambiar uno existente, edita los colores de cada rama: asignación (líneas **154–158**), estado resuelto/cerrado (**162–167**), otros cambios de estado (**169–174**), SLA (**176–180**).

**Servidor:** el tipo nuevo debe guardarse en la tabla de notificaciones con ese texto (`"comentario"`).

---

## 31. Validar que el usuario del login sea un correo

**Archivo:** `LoginActivity.java`, línea **94–98** (validación actual de campos vacíos). Debajo de la línea **98**:

```java
            if (!android.util.Patterns.EMAIL_ADDRESS.matcher(usuario).matches()) {
                binding.txtRptaJson.setText("Ingresa un correo válido");
                return;
            }
```

---

## 32. Cambiar qué roles ven la sucursal en «Mi perfil»

**Archivo:** `ProfileFragment.java`, método `actualizarVisibilidadSucursal()`, líneas **257–259**. Hoy la sucursal se muestra solo a Técnico y Solicitante.

```java
        boolean mostrar =
                "Técnico".equalsIgnoreCase(rol)
                        || "Solicitante".equalsIgnoreCase(rol)
                        || "Administrador".equalsIgnoreCase(rol);
```

Los textos por defecto (`"Sin sucursal fija"`, `"No asignada"`) están en las líneas **175–188**.

---

## 33. Cambiar el texto o la importancia de las notificaciones push

- **Texto por defecto** (cuando el servidor no manda título o cuerpo): `MyFirebaseMessagingService.java`, líneas **81–82**:

```java
        if (titulo == null) titulo = "IncidentApp";
        if (cuerpo == null) cuerpo = "Tienes una nueva notificación de incidente.";
```

- **Prioridad de la notificación en pantalla:** misma clase, línea **112** (`PRIORITY_HIGH`). Para que no haga sonido ni salte arriba usa `NotificationCompat.PRIORITY_DEFAULT`.
- **Canal (importancia en Android 8+):** `application/UsatApplication.java`, línea **40** (`IMPORTANCE_HIGH`) y id/nombre del canal en las líneas **38–39**.
  Después de cambiarlo **desinstala la app** o borra sus datos: Android conserva la configuración del canal ya creado y no aplica el cambio.
- **Ícono de la notificación:** `MyFirebaseMessagingService.java`, línea **108** (`R.drawable.usat_app_logo`).
