# Gestión de Correos IMAP

Documentación técnica de la bandeja de correos de soporte del administrador: recepción de mensajes por IMAP, lectura, respuesta y eliminación. Volver al [índice de documentación](../README.md).

---

## 1. Estado Actual

**Implementado y en funcionamiento.** La bandeja muestra los correos que el comando programado `mail:receive` sincroniza desde el buzón de soporte, y permite leerlos, responderlos y eliminarlos desde el panel.

| Pantalla | Ruta | Descripción |
|---|---|---|
| Bandeja de Entrada (IMAP) | `/admin/correos` | Lista paginada (10 por página) de los mensajes recibidos, con estado Leído o No leído. |
| Detalle de Mensaje | `/admin/correos/{id}` | Lectura completa del mensaje, con acciones de responder y eliminar. |

| Característica | Valor |
|---|---|
| Controlador | `ReceivedEmailController` |
| Modelo y tabla | `ReceivedEmail` (`received_emails`) |
| Protocolo de recepción | IMAP, mediante `webklex/laravel-imap` |
| Sincronización | Automática, comando `mail:receive` cada minuto (ver [`tareas-programadas.md`](./tareas-programadas.md)) |
| Respuesta | Correo de texto plano enviado por SMTP con la configuración de correo de la aplicación |
| Retención | 7 días desde la fecha de recepción |

Consideraciones de estado:

- La bandeja no incluye un botón de sincronización manual; la importación de mensajes depende del comando programado.
- La ruta `GET /admin/check-imap` está registrada y apunta a `ContactController::validateImapConnection`, método que no está definido en el controlador actual.
- Responder un mensaje envía el correo, pero la respuesta no se guarda en la base de datos ni cambia el estado de lectura.
- Eliminar un correo borra únicamente la fila de `received_emails`; el mensaje permanece en el buzón IMAP (marcado como leído).
- El correo de soporte que recibe los mensajes del formulario de contacto está definido directamente en `ContactController` (`edunivelamsoporte@gmail.com`).

---

## 2. Propósito del Componente

Centralizar en el panel del administrador los correos recibidos por el canal de soporte, para consultarlos y responderlos sin acceder directamente al servidor de correo.

| Necesidad | Cómo la resuelve |
|---|---|
| Ver los mensajes de contacto del sitio | Lista ordenada del más reciente al más antiguo, con indicador de lectura. |
| Leer un mensaje con claridad | Vista de detalle con el texto limpio, sin etiquetas HTML ni encabezados de la plantilla. |
| Atender al usuario | Respuesta por correo desde un formulario modal, con protecciones de seguridad. |
| Mantener la bandeja ordenada | Eliminación manual y purga automática a los 7 días. |

Rol destinatario: **administrador**.

---

## 3. Estructura Interna

### 3.1 Controlador

`app/Http/Controllers/ReceivedEmailController.php`

| Método | Función |
|---|---|
| `index` | Lista los correos ordenados por `received_at` descendente, 10 por página. |
| `show` | Muestra un correo y lo marca como leído si no lo estaba. |
| `reply` | Valida y envía la respuesta al remitente. |
| `destroy` | Elimina el correo de la bandeja. |

### 3.2 Modelo

`app/Models/ReceivedEmail.php`

| Elemento | Detalle |
|---|---|
| Campos asignables | `message_id`, `from_email`, `from_name`, `subject`, `body`, `received_at`, `is_read` |
| Casts | `received_at` como fecha, `is_read` como booleano |
| Accesor `display_message` | Devuelve el texto legible del cuerpo (ver 4.3) |

### 3.3 Componentes relacionados

| Elemento | Archivo | Función |
|---|---|---|
| Comando de sincronización | `app/Console/Commands/ReceiveEmails.php` | Importa los correos desde IMAP y purga los de más de 7 días. |
| Formulario público | `ContactController` | Genera el mensaje que llega al buzón de soporte. |
| Correo del formulario | `app/Mail/ContactMessage.php`, `resources/views/emails/contact.blade.php` | Asunto "Nuevo mensaje: {motivo}", con `replyTo` del visitante. |
| Configuración IMAP | `config/imap.php` | Cuenta `default`, con variables `IMAP_*` (ver [`tareas-programadas.md`](./tareas-programadas.md), sección 3.4). |

### 3.4 Vistas

| Vista | Función |
|---|---|
| `resources/views/admin/emails/index.blade.php` | Tarjetas de correo, ventanas modales de respuesta (una por correo), mensajes de éxito o error y paginación. |
| `resources/views/admin/emails/show.blade.php` | Cabecera con acciones, datos del remitente, contenido del mensaje y ventana modal de respuesta. |
| `resources/views/layouts/partials/sidebar.blade.php` | Opción del menú lateral hacia la bandeja (`admin.emails.index`). |

### 3.5 Assets (Vite)

| Archivo | Función |
|---|---|
| `resources/css/dashboard.css`, `resources/css/login.css` | Diseño base del panel. |
| `resources/css/email-admin.css` | Estilos de la bandeja: tarjetas (`inbox-card`), resaltado de no leídos (`is-unread`), acciones y paginación. |

---

## 4. Flujo de Funcionamiento

### 4.1 Origen de los mensajes

1. Un visitante envía el formulario de `/contact` (ver [`paginas-publicas-y-errores.md`](./paginas-publicas-y-errores.md)).
2. `ContactController::store` envía `ContactMessage` al correo de soporte. El remitente del correo es la dirección configurada en `MAIL_FROM_ADDRESS` y el correo del visitante se incluye como `Reply-To`.
3. El comando `mail:receive` lee el buzón por IMAP, guarda cada mensaje nuevo en `received_emails` con `is_read = false` y lo marca como leído en el servidor.
4. El mensaje aparece en la bandeja del administrador.

El remitente almacenado (`from_email`, `from_name`) corresponde al encabezado `From` del mensaje; la sincronización no lee el encabezado `Reply-To`.

### 4.2 Listado

1. El administrador abre "Buzón IMAP" en el menú lateral (`GET /admin/correos`).
2. `index` obtiene los correos de la tabla, del más reciente al más antiguo, con paginación de 10.
3. Cada tarjeta muestra:
   - Distintivo "No leído" (azul, con tarjeta resaltada) o "Leído" (gris).
   - Asunto (o "Sin asunto").
   - Remitente (nombre, o correo si no hay nombre; "Desconocido" si no hay ninguno) y fecha con formato `d/m/Y H:i`.
   - Botones "Ver", "Responder" y "Eliminar".
4. Si no hay correos, se muestra "No hay correos recibidos en la base de datos."

### 4.3 Lectura de un mensaje

1. El administrador pulsa "Ver" (`GET /admin/correos/{id}`). Si el ID no existe, se responde 404.
2. `show` marca el correo como leído (`is_read = true`) si no lo estaba.
3. La vista muestra asunto, fecha, remitente (`nombre <correo>`) y el contenido mediante el accesor `display_message`, que:
   - Convierte `<br>` y los cierres de párrafo, división, lista y encabezado en saltos de línea.
   - Elimina las etiquetas HTML y decodifica las entidades.
   - Si el texto contiene "Mensaje detallado:" (encabezado de la plantilla `emails.contact`), conserva solo lo que sigue a esa etiqueta.
   - Quita espacios iniciales de cada línea y reduce tres o más saltos de línea seguidos a dos.
4. Si el resultado queda vacío, se muestra "No hay contenido disponible."

El controlador calcula además una variable `clean_message` (elimina etiquetas y el texto fijo del pie del correo automático); la vista usa `display_message`.

### 4.4 Responder un mensaje

1. El administrador pulsa "Responder" y escribe el texto en la ventana modal (`POST /admin/correos/{id}/reply`).
2. **Límite de envíos:** se permiten 3 respuestas por cada 10 minutos por IP (clave `admin-reply-{IP}`). Si se supera, se informa el tiempo de espera en minutos. El intento se cuenta antes de validar.
3. **Validación:** `reply_message` es obligatorio, de tipo texto y de máximo 2000 caracteres.
4. **Comprobación de seguridad:** el correo del remitente debe pertenecer a un usuario registrado (`users.email`). Si no, se rechaza con el mensaje "Seguridad activada: El remitente no pertenece a un usuario registrado válido en la plataforma."
5. Se envía un correo de texto plano al remitente con asunto "Respuesta de Soporte: {asunto original}" (o "EduNivelam" si no tenía asunto).
6. Se informa el éxito ("¡Respuesta enviada exitosamente a {correo}!") o el error de envío con el detalle de la excepción.

Para los mensajes generados por el formulario de contacto, el remitente almacenado es la dirección de envío de la aplicación (ver 4.1); la comprobación del paso 4 se evalúa contra ese correo.

### 4.5 Eliminar un correo

1. El administrador pulsa "Eliminar" y confirma en el navegador (`DELETE /admin/correos/{id}`).
2. `destroy` elimina la fila de `received_emails` y redirige a la bandeja con el mensaje "¡El correo ha sido eliminado de la bandeja exitosamente!".
3. Si ocurre un error, vuelve a la pantalla con el detalle.

### 4.6 Retención y limpieza

Cada ejecución de `mail:receive` elimina los registros con `received_at` anterior a 7 días y no importa mensajes con más de 7 días de antigüedad. El detalle del comando está en [`tareas-programadas.md`](./tareas-programadas.md), sección 4.2.

### 4.7 Comprobación de la conexión IMAP

`GET /admin/check-imap` (`admin.check.imap`) está registrada dentro del grupo de administración con `auth` y `verified`, y apunta a `ContactController::validateImapConnection`. Ese método no existe en el controlador actual, por lo que la ruta no ejecuta una comprobación.

---

## 5. Rutas y Permisos

### 5.1 Rutas

| Método | URI | Nombre | Controlador | Middleware |
|---|---|---|---|---|
| GET | `/admin/correos` | `admin.emails.index` | `ReceivedEmailController@index` | `auth`, `verified` |
| GET | `/admin/correos/{id}` | `admin.emails.show` | `ReceivedEmailController@show` | `auth`, `verified` |
| POST | `/admin/correos/{id}/reply` | `admin.emails.reply` | `ReceivedEmailController@reply` | `auth`, `verified` |
| DELETE | `/admin/correos/{id}` | `admin.emails.destroy` | `ReceivedEmailController@destroy` | `auth`, `verified` |
| GET | `/admin/check-imap` | `admin.check.imap` | `ContactController@validateImapConnection` | `auth`, `verified` |

### 5.2 Permisos

| Capacidad | Estudiante | Docente | Administrador |
|---|:---:|:---:|:---:|
| Ver la opción en el menú lateral | No | No | Sí |
| Acceder a la bandeja, leer, responder y eliminar | Sesión verificada | Sesión verificada | Sí |

Estas rutas usan únicamente `auth` y `verified`; no incluyen `can:manage-users` y `ReceivedEmailController` no verifica el rol dentro de sus métodos (ver [`seguridad.md`](./seguridad.md), sección 5.3). El menú lateral muestra la opción solo al administrador.

### 5.3 Protecciones

| Control | Detalle |
|---|---|
| CSRF | Los formularios de respuesta y eliminación incluyen `@csrf`. |
| Límite de respuestas | 3 por 10 minutos por IP. |
| Destinatarios válidos | Solo remitentes que sean usuarios registrados. |
| Longitud de la respuesta | Máximo 2000 caracteres. |
| Salida | El contenido se imprime escapado con `{{ }}`; el texto del mensaje se muestra sin etiquetas HTML. |

---

## 6. Datos

### 6.1 Tabla `received_emails`

| Campo | Tipo | Nulo | Por defecto | Restricción | Uso en el módulo |
|---|---|---|---|---|---|
| `id` | bigint unsigned | No | Autoincremental | Clave primaria | Identificador en las rutas. |
| `message_id` | varchar(255) | No | | Único | Evita duplicados al sincronizar. |
| `from_email` | varchar(255) | No | | | Remitente; destino de la respuesta. |
| `from_name` | varchar(255) | Sí | | | Nombre visible del remitente. |
| `subject` | varchar(255) | Sí | | | Asunto en la lista y en la respuesta. |
| `body` | longtext | Sí | | | Contenido (HTML o texto) del que se obtiene `display_message`. |
| `received_at` | timestamp | Sí | | | Fecha mostrada, orden y criterio de purga. |
| `is_read` | boolean | No | `false` | | Se cambia a `true` al abrir el detalle. |
| `created_at`, `updated_at` | timestamp | Sí | | | Fechas del registro. |

### 6.2 Parámetros operativos

| Parámetro | Valor |
|---|---|
| Registros por página | 10 |
| Límite de respuestas | 3 por 10 minutos por IP |
| Longitud máxima de la respuesta | 2000 caracteres |
| Retención | 7 días |
| Clave de caché del límite | `admin-reply-` seguido de la IP |
| Asunto de las respuestas | `Respuesta de Soporte: {asunto original}` |

### 6.3 Variables de entorno

| Grupo | Variables |
|---|---|
| IMAP | `IMAP_DEFAULT_ACCOUNT`, `IMAP_HOST`, `IMAP_PORT`, `IMAP_PROTOCOL`, `IMAP_ENCRYPTION`, `IMAP_VALIDATE_CERT`, `IMAP_USERNAME`, `IMAP_PASSWORD`, `IMAP_AUTHENTICATION` |
| Envío de correo | `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` |
