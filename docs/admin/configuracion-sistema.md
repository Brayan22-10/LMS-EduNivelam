# Configuración del Sistema

Documentación técnica del Centro de Comando y Mantenimiento Avanzado: herramientas de servidor del administrador (mantenimiento, diagnóstico, respaldos, logs, correo de prueba, caché, optimización de la base de datos y variables de entorno). Volver al [índice de documentación](../README.md).

Las secciones personales de la misma pantalla (perfil, contraseña, apariencia, privacidad y ayuda) se documentan en [`configuracion-usuario.md`](./configuracion-usuario.md).

---

## 1. Estado Actual

**Implementado y en funcionamiento.** Las herramientas se encuentran en la pestaña "Configuración del Servidor" de `/settings`, que se renderiza únicamente cuando el usuario autenticado tiene rol `admin`.

| Herramienta | Función |
|---|---|
| Estado de Mantenimiento Global | Activa o desactiva el modo mantenimiento para estudiantes y docentes. |
| Diagnóstico de Red y Base de Datos | Informe de conexión a la base de datos, con opción de simular un fallo. |
| Copias de Seguridad (Backups) | Descarga de un archivo `.sql` con los datos de todas las tablas. |
| Control de Errores y Logs | Consulta de las últimas 100 líneas del log y vaciado del archivo. |
| Administrador de Correo de Prueba (SMTP) | Envío de un correo de prueba a una dirección indicada. |
| Optimización y Caché Granular | Optimización de tablas, inspección y purga de caché de rutas, vistas y configuración. |
| Variables de Entorno del Servidor (.env) | Edición de `APP_NAME`, `APP_DEBUG` y `MAIL_MAILER`. |
| Almacenamiento en Disco | Espacio usado por los avatares y botón para limpiar la caché general y los archivos temporales. |

| Característica | Valor |
|---|---|
| Controlador | `SettingsController` |
| Protección de las rutas | `can:manage-users` más `authorizeAdmin()` en cada acción (HTTP 403 si el rol no es `admin`) |
| Registro de acciones | `user_activity_logs` (ver 4.11) |
| Resultados | Mensajes de sesión y ventanas modales dentro de la misma pantalla |

Consideraciones de estado:

- El diagnóstico de red y base de datos comprueba la conexión PDO, el nombre y el controlador de la base de datos, la latencia y el número de tablas. El campo "servicio_imap" del informe es un texto fijo ("Conectado y Sincronizado"); no realiza una conexión IMAP real.
- La limpieza de la caché general (`cache:clear` y `optimize:clear`) vacía el almacén de caché configurado. Con `CACHE_STORE=database` esto elimina también la clave `system_maintenance` (el modo mantenimiento se desactiva) y los contadores de intentos de inicio de sesión y de límites de solicitudes.
- La optimización de tablas (`OPTIMIZE TABLE`) se ejecuta solo si el controlador de base de datos es `mysql`; con otros controladores el informe indica el total de tablas sin ejecutar la sentencia.
- El indicador de "Almacenamiento en Disco" suma únicamente los archivos de la carpeta `avatars` del disco `public`.
- La ruta `GET /admin/system/config` no abre una vista propia: redirige a `/settings`. La vista `admin/system-config.blade.php` y el método `DashboardController::clearSystemCache` no están conectados a ninguna ruta.

---

## 2. Propósito del Componente

Dar al administrador herramientas de operación y mantenimiento de la plataforma desde la propia interfaz web, sin acceso directo al servidor.

| Necesidad | Herramienta |
|---|---|
| Detener el acceso de usuarios mientras se hace una intervención | Modo mantenimiento |
| Comprobar que la base de datos responde | Diagnóstico |
| Conservar una copia de los datos | Respaldo SQL |
| Revisar errores recientes | Visor y limpieza de logs |
| Verificar el envío de correos | Prueba SMTP |
| Resolver problemas de rendimiento o configuración cacheada | Optimización y caché granular |
| Ajustar el nombre de la aplicación, la depuración y el motor de correo | Editor de variables de entorno |

Rol destinatario: **administrador**.

---

## 3. Estructura Interna

### 3.1 Controlador

`app/Http/Controllers/SettingsController.php` (acciones de servidor):

| Método | Función |
|---|---|
| `index` | Carga la pantalla; para el administrador calcula `isAdmin`, el estado de mantenimiento y el uso de almacenamiento. |
| `toggleMaintenance` | Activa o desactiva el modo mantenimiento. |
| `testEmailConnection` | Informe de diagnóstico de red y base de datos. |
| `generateBackup` | Genera y descarga el respaldo SQL. |
| `viewLogs` | Devuelve las últimas 100 líneas de `storage/logs/laravel.log`. |
| `clearLogs` | Vacía el archivo de log. |
| `testSmtp` | Envía un correo de prueba. |
| `inspectCache` | Informa el tamaño y la descripción de un tipo de caché. |
| `clearGranularCache` | Purga un tipo de caché. |
| `clearSystemCache` | Ejecuta `optimize:clear`. |
| `optimizeDatabase` | Ejecuta la optimización de tablas. |
| `updateEnv` | Modifica variables del archivo `.env`. |
| `authorizeAdmin`, `getStorageUsage`, `getDirectorySize`, `logActivity` (privados) | Verificación de rol, cálculo de tamaños y registro de actividad. |

### 3.2 Componentes relacionados

| Elemento | Archivo | Función |
|---|---|---|
| Middleware `maintenance` | `app/Http/Middleware/CheckSystemMaintenance.php` | Lee la clave de caché `system_maintenance` y bloquea los paneles de estudiante y docente. |
| `Gate manage-users` | `app/Providers/AppServiceProvider.php` | Autoriza las rutas del módulo. |
| Tabla `user_activity_logs` | Base de datos | Registro de las acciones ejecutadas. |

### 3.3 Vistas y assets

| Archivo | Función |
|---|---|
| `resources/views/settings/index.blade.php` | Pestaña del servidor y cuatro ventanas modales informativas: `diagnosticModal`, `logModal`, `cacheInspectModal` y `dbReportModal`. |
| `resources/js/settings/server-actions.js` | Reabre la pestaña "Servidor" después de cada acción (cuando `data-server-active` es verdadero). |
| `resources/css/settings/settings.css` | Estilos de la pantalla. |

La vista activa `data-server-active` cuando la sesión contiene un mensaje de éxito o alguno de los resultados de las herramientas (`cache_modal`, `db_report_modal`, `log_modal`, `diagnostic_modal`).

### 3.4 Archivos y comandos que utiliza

| Recurso | Uso |
|---|---|
| `.env` | Lectura y escritura de `APP_NAME`, `APP_DEBUG` y `MAIL_MAILER`. |
| `storage/logs/laravel.log` | Consulta y vaciado. |
| `bootstrap/cache/routes-v7.php` y `bootstrap/cache/config.php` | Tamaño de las cachés de rutas y de configuración. |
| `storage/framework/views` | Tamaño de las vistas compiladas. |
| `storage/framework/cache/data` | Directorio inspeccionado para la caché general. |
| `route:clear`, `view:clear`, `config:clear`, `cache:clear`, `optimize:clear` | Comandos Artisan invocados desde la interfaz. |

---

## 4. Flujo de Funcionamiento

### 4.1 Acceso a las herramientas

1. El administrador abre Configuración (`GET /settings`) y selecciona la pestaña "Configuración del Servidor" ("Centro de Comando y Mantenimiento Avanzado").
2. Cada botón envía un formulario `POST` con el token CSRF. La petición pasa por `auth`, `verified` y `can:manage-users`; el controlador repite la verificación con `authorizeAdmin()`.
3. Tras la acción, el controlador regresa a la pantalla con el resultado (mensaje o ventana modal) y la pestaña del servidor se reabre automáticamente.

### 4.2 Modo mantenimiento

1. La tarjeta "Estado de Mantenimiento Global" muestra el botón "Activar Modo Mantenimiento" (con confirmación) o "Desactivar Mantenimiento", según el estado actual leído de `Cache::get('system_maintenance', false)`.
2. `POST /admin/system/maintenance` recibe `action`:
   - `down`: guarda `system_maintenance = true` en la caché sin fecha de vencimiento y muestra "¡Modo mantenimiento activado para estudiantes y docentes!".
   - Cualquier otro valor (el formulario envía `up`): guarda `false` y muestra "¡El sistema ha salido del modo mantenimiento!".
3. Mientras está activo, `CheckSystemMaintenance` aplica el bloqueo a las rutas `/student/dashboard` y `/teacher/dashboard`. Un administrador autenticado pasa sin restricción. Una solicitud que espera JSON recibe un error con HTTP 503 y las demás reciben la vista `errors.maintenance` (ver [`paginas-publicas-y-errores.md`](./paginas-publicas-y-errores.md)).
4. Las páginas públicas y las rutas de administración no están afectadas.

Esta acción no genera registro en `user_activity_logs`.

### 4.3 Diagnóstico de red y base de datos

1. El administrador pulsa el botón de diagnóstico (`POST /admin/system/test-email`) o el de simulación (envía `simular_falla = 1`, con confirmación).
2. El controlador obtiene la conexión PDO, el nombre y el controlador de la base de datos y el número de tablas, y mide la latencia.
3. Sin simulación, la ventana modal "Informe de Diagnóstico: Sistema Estable" (verde) muestra:

| Dato | Contenido |
|---|---|
| `estado` | ESTABLE (Operación Normal) |
| `driver_bd`, `base_datos` | Controlador y nombre de la base de datos |
| `latencia_conexion` | Milisegundos |
| `tablas_activas` | Cantidad de tablas |
| `servicio_imap` | Texto fijo "Conectado y Sincronizado" |
| `memoria_sistema` | Memoria en uso (MB) |
| `timestamp` | Fecha y hora |

4. Si ocurre una excepción (o con la simulación), la ventana es roja con el estado "ANORMAL / CRÍTICO", el error detectado, la latencia, el servicio IMAP como "Desconectado / Error de Autenticación" y la fecha. Ambos casos se registran en `user_activity_logs`.

### 4.4 Respaldo de la base de datos

1. El administrador pulsa el botón de respaldo (`POST /admin/system/backup`).
2. `generateBackup` recorre las tablas con `Schema::getTables()`, omitiendo `migrations`, `sqlite_sequence` e `historias`.
3. Por cada fila genera una sentencia `INSERT INTO` con columnas entre acentos graves y valores escapados con `addslashes` (`NULL` para valores nulos).
4. El archivo incluye un encabezado con la base de datos, el controlador, la fecha y el ID del administrador.
5. Se entrega como descarga `backup_edunivelam_completo_AAAA-MM-DD_HH-MM-SS.sql` (`Content-Type: application/sql`) y se registra la acción.

El archivo contiene solo datos (no la estructura), incluye todas las tablas con registros (por ejemplo `users` con los hashes de contraseña y `sessions`) y se genera en memoria; debe tratarse como información sensible.

### 4.5 Logs del sistema

| Acción | Ruta | Comportamiento |
|---|---|---|
| Ver registros | `POST /admin/system/logs/view` | Lee `storage/logs/laravel.log`, toma las últimas 100 líneas y las muestra en la ventana "Registro de Errores del Servidor". Si el archivo no existe o está vacío, muestra "El archivo de registro (log) está vacío o no existe." |
| Vaciar logs | `POST /admin/system/logs/clear` | Con confirmación en el navegador, escribe el archivo vacío y registra "Limpieza del archivo laravel.log". |

### 4.6 Correo de prueba (SMTP)

1. El administrador escribe un correo destinatario y pulsa enviar (`POST /admin/system/smtp/test`).
2. Se valida `test_email` (obligatorio, formato de correo).
3. Se envía un correo de texto plano con asunto "Prueba de Conectividad SMTP - EduNivelam" usando la configuración de correo vigente.
4. Si el envío funciona, se registra la acción y se muestra "¡Correo de prueba enviado con éxito a {correo}!"; si falla, se muestra "Fallo al enviar correo SMTP:" con el detalle de la excepción (sin registro de actividad).

### 4.7 Caché

**Inspección** (`POST /admin/system/cache/inspect`, con `type`)

| Tipo | Recurso medido |
|---|---|
| `route` | `bootstrap/cache/routes-v7.php` |
| `view` | `storage/framework/views` |
| `config` | `bootstrap/cache/config.php` |
| Otro valor (general) | `storage/framework/cache/data` |

La ventana "Inspección de Caché" muestra el título, la descripción y el tamaño en KB o MB (MB si supera 1 MB). La pantalla ofrece botones de inspección para rutas, vistas y configuración. Con `CACHE_STORE=database`, la caché general reside en la tabla `cache` y no en `storage/framework/cache/data`, por lo que el tamaño que se muestra para el tipo general no refleja los datos de esa tabla.

**Purga granular** (`POST /admin/system/cache/granular`, desde la ventana de inspección)

| Tipo | Comando ejecutado |
|---|---|
| `route` | `route:clear` |
| `view` | `view:clear` |
| `config` | `config:clear` |
| Otro valor (general) | `cache:clear` |

Se mide el tamaño antes de purgar, se registra "Purgado granular de caché ({tipo}) - Liberados: {tamaño}" y se informa el espacio liberado aproximado.

**Limpieza general** (`POST /admin/system/clear-cache`, botón "Limpiar Caché" junto al uso de almacenamiento): ejecuta `optimize:clear` (caché de aplicación, configuración, rutas y vistas) y registra "Limpieza de caché general y archivos temporales del sistema".

### 4.8 Optimización de la base de datos

1. El administrador ejecuta la acción (`POST /admin/system/db/optimize`).
2. Si el controlador es `mysql`, se ejecuta `OPTIMIZE TABLE` por cada tabla; las que fallan se omiten sin interrumpir el proceso. Con otro controlador, el contador es el total de tablas.
3. La ventana "Reporte de Optimización SQL" muestra `tablas_procesadas`, `driver_bd` y `estado`, y se registra "Mantenimiento de base de datos ejecutado ({CONTROLADOR})".

### 4.9 Variables de entorno

1. El formulario muestra los valores vigentes de `APP_NAME`, `APP_DEBUG` y `MAIL_MAILER` (`config('app.name')`, `config('app.debug')`, `config('mail.default')`).
2. Al pulsar "Actualizar Entorno" (con confirmación), `POST /admin/system/env/update` valida:

| Campo | Regla |
|---|---|
| `app_name` | Obligatorio, texto, máximo 50 caracteres. |
| `app_debug` | Obligatorio, `true` o `false`. |
| `mail_mailer` | Obligatorio, uno de `smtp`, `log`, `mailgun` o `ses`. |

3. El controlador lee `.env`; reemplaza cada variable existente (o la agrega al final) y escribe el archivo. `APP_NAME` se guarda entre comillas dobles.
4. Ejecuta `config:clear`, registra "Actualización de variables de entorno (.env)" y muestra "¡Variables de entorno actualizadas y caché de configuración refrescada!". Si no existe `.env`, responde "No se localizó el archivo .env en el servidor.".

### 4.10 Almacenamiento en disco

`SettingsController::index` calcula, solo para el administrador, el tamaño total de los archivos de la carpeta `avatars` del disco `public` y lo muestra en MB con dos decimales.

### 4.11 Registro de actividad

| Acción | Registro en `user_activity_logs` |
|---|---|
| Diagnóstico (éxito o anomalía) | Sí |
| Respaldo SQL | Sí |
| Vaciado de logs | Sí |
| Correo de prueba (éxito) | Sí |
| Optimización de base de datos | Sí |
| Purga granular de caché | Sí |
| Limpieza general de caché | Sí |
| Actualización de `.env` | Sí |
| Activar o desactivar mantenimiento | No |
| Ver logs | No |
| Inspeccionar caché | No |
| Correo de prueba (fallo) | No |

Cada registro guarda el ID del administrador, la descripción y la IP.

---

## 5. Rutas y Permisos

### 5.1 Rutas

Todas pertenecen al grupo `auth` y `verified`, con el middleware `can:manage-users`.

| Método | URI | Nombre | Acción |
|---|---|---|---|
| POST | `/admin/system/maintenance` | `admin.system.maintenance` | `toggleMaintenance` |
| POST | `/admin/system/test-email` | `admin.system.testemail` | `testEmailConnection` |
| POST | `/admin/system/backup` | `admin.system.backup` | `generateBackup` |
| POST | `/admin/system/clear-cache` | `admin.system.clearcache` | `clearSystemCache` |
| POST | `/admin/system/logs/view` | `admin.system.logs.view` | `viewLogs` |
| POST | `/admin/system/logs/clear` | `admin.system.logs.clear` | `clearLogs` |
| POST | `/admin/system/smtp/test` | `admin.system.smtp.test` | `testSmtp` |
| POST | `/admin/system/db/optimize` | `admin.system.db.optimize` | `optimizeDatabase` |
| POST | `/admin/system/cache/inspect` | `admin.system.cache.inspect` | `inspectCache` |
| POST | `/admin/system/cache/granular` | `admin.system.cache.granular` | `clearGranularCache` |
| POST | `/admin/system/env/update` | `admin.system.env.update` | `updateEnv` |
| GET | `/admin/system/config` | `admin.system.config` | Redirige a `settings.index` |

Todas las acciones están en `SettingsController`.

### 5.2 Permisos

| Capacidad | Estudiante | Docente | Administrador |
|---|:---:|:---:|:---:|
| Ver la pestaña "Configuración del Servidor" | No | No | Sí |
| Ejecutar las acciones de servidor | No (403) | No (403) | Sí |

Las acciones están protegidas en dos niveles: `can:manage-users` en la ruta y `authorizeAdmin()` en el método, que responde HTTP 403 con el mensaje "Acción no autorizada. Esta herramienta es exclusiva para administradores.".

---

## 6. Datos

### 6.1 Tabla `user_activity_logs`

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | bigint unsigned | Clave primaria. |
| `user_id` | bigint unsigned | Administrador que ejecutó la acción (`ON DELETE CASCADE`). |
| `action` | varchar(255) | Descripción de la acción. |
| `ip_address` | varchar(45) | IP de origen. |
| `created_at`, `updated_at` | timestamp | Fecha del registro. |

### 6.2 Datos de caché utilizados

| Elemento | Contenido |
|---|---|
| Clave `system_maintenance` | `true` o `false` en el almacén de caché configurado, sin vencimiento. |

### 6.3 Datos temporales de la sesión (resultados)

| Clave de sesión | Contenido |
|---|---|
| `diagnostic_modal`, `diagnostic_status`, `diagnostic_title`, `diagnostic_data` | Informe de diagnóstico. |
| `log_modal`, `log_content` | Últimas 100 líneas del log. |
| `cache_modal`, `cache_type`, `cache_title`, `cache_desc`, `cache_size`, `cache_bytes` | Resultado de la inspección de caché. |
| `db_report_modal`, `db_report_data` | Informe de optimización. |
| `success`, `error` | Mensajes de resultado. |

### 6.4 Variables de entorno editables

| Variable | Valores permitidos |
|---|---|
| `APP_NAME` | Texto de hasta 50 caracteres |
| `APP_DEBUG` | `true` o `false` |
| `MAIL_MAILER` | `smtp`, `log`, `mailgun`, `ses` |

### 6.5 Parámetros operativos

| Parámetro | Valor |
|---|---|
| Líneas mostradas del log | Últimas 100 |
| Tablas excluidas del respaldo | `migrations`, `sqlite_sequence`, `historias` |
| Formato del archivo de respaldo | `backup_edunivelam_completo_AAAA-MM-DD_HH-MM-SS.sql` |
| Tipos de caché administrables | `route`, `view`, `config`, general |
| Controlador con optimización real | `mysql` |
| Carpeta medida para el almacenamiento | `avatars` (disco `public`) |
