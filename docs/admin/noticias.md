# Gestión de Noticias

Documentación técnica del módulo de noticias y avisos: creación, edición, programación de publicación, imagen ilustrativa y eliminación desde el panel del administrador. Volver al [índice de documentación](../README.md).

---

## 1. Estado Actual

**Implementado y en funcionamiento.** El administrador gestiona las noticias desde el panel y los visitantes las consultan en la página pública `/news` (ver [`paginas-publicas-y-errores.md`](./paginas-publicas-y-errores.md)).

| Pantalla | Ruta | Descripción |
|---|---|---|
| Bandeja de Noticias y Avisos | `/admin/news` | Listado paginado con pestañas por estado y contadores. |
| Creación de un Nuevo Aviso | `/admin/news/create` | Formulario de alta con recorte de imagen y programación. |
| Editar Noticia o Aviso | `/admin/news/{id}/edit` | Formulario de edición con reajuste o eliminación de la imagen. |
| Vista Previa del Aviso | `/admin/news/{id}` | Presentación de la noticia como se redactó. |

| Característica | Valor |
|---|---|
| Controlador | `NewsController` |
| Modelo y tabla | `News` (`news`) |
| Estados | `publicado`, `programado`, `borrador` |
| Categorías ofrecidas | General, Académico, Mantenimiento, Eventos |
| Imagen | Opcional, recorte 16:9 en el navegador (Cropper.js 1.5.13), JPEG de 1200 × 675 px |
| Publicación programada | Comando `news:publish-scheduled` cada minuto, más comprobación al abrir el listado y la página pública |
| Protección de las rutas | `can:manage-users` (solo administrador) |

Consideraciones de estado:

- La vista previa del administrador (`show.blade.php`) imprime el contenido con `{!! $news->content !!}`, es decir, sin escapar el HTML. En la página pública el contenido se muestra como texto plano.
- Una noticia guardada con estado `programado` pero sin fecha queda en ese estado y no es publicada por el comando, que solo procesa registros con `scheduled_at` definido.
- Al editar, si el campo de fecha se deja vacío se conserva la fecha anterior (ver 4.4).
- El modelo `News` no define casts: `scheduled_at` se maneja como texto y se convierte con Carbon donde se necesita.

---

## 2. Propósito del Componente

Permitir al administrador comunicar avisos, novedades y eventos a la comunidad desde un solo lugar, con control del momento de publicación.

| Necesidad | Cómo la resuelve |
|---|---|
| Publicar un aviso | Formulario con título, categoría, extracto, contenido e imagen. |
| Preparar contenido sin mostrarlo | Estado `borrador`. |
| Publicar en una fecha futura | Fecha de programación y estado `programado`. |
| Mantener un aspecto uniforme | Recorte de la imagen en proporción 16:9. |
| Ordenar el trabajo | Pestañas por estado con contador. |

Rol destinatario: **administrador**. Rol beneficiado: **visitantes y usuarios**, que consultan las noticias publicadas.

---

## 3. Estructura Interna

### 3.1 Controlador

`app/Http/Controllers/NewsController.php`

| Método | Función |
|---|---|
| `index` | Publica las noticias vencidas, filtra por pestaña, pagina (10) y calcula contadores. |
| `create` | Muestra el formulario de alta. |
| `store` | Valida y crea la noticia. |
| `show` | Vista previa de una noticia. |
| `edit` | Muestra el formulario de edición con la fecha en formato de campo `datetime-local`. |
| `update` | Valida y actualiza la noticia, con gestión de imagen y programación. |
| `destroy` | Elimina la noticia y su imagen. |
| `publicIndex` | Listado público de noticias publicadas (documentado en [`paginas-publicas-y-errores.md`](./paginas-publicas-y-errores.md)). |

### 3.2 Modelo

`app/Models/News.php`

| Elemento | Detalle |
|---|---|
| Campos asignables | `title`, `category`, `excerpt`, `content`, `image`, `status`, `scheduled_at`, `user_id` |
| Relación | `user()`: pertenece a `User` (autor) |
| Casts | Ninguno |

### 3.3 Comando relacionado

`app/Console/Commands/PublishScheduledNews.php` (`news:publish-scheduled`): ver [`tareas-programadas.md`](./tareas-programadas.md).

### 3.4 Vistas

| Vista | Función |
|---|---|
| `resources/views/admin/news/index.blade.php` | Bandeja con pestañas, tabla de noticias y paginación. |
| `resources/views/admin/news/create.blade.php` | Formulario de creación con recorte de imagen. |
| `resources/views/admin/news/edit.blade.php` | Formulario de edición. |
| `resources/views/admin/news/show.blade.php` | Vista previa. |
| `resources/views/news/index.blade.php` | Página pública de noticias. |

### 3.5 Assets

| Archivo | Función |
|---|---|
| `resources/css/dashboard.css` | Estilos del panel. |
| `resources/js/news-cropper.js` | Recorte de la imagen en los formularios de crear y editar. |
| `resources/js/news-modal.js` | Ventana modal de lectura en la página pública. |
| Cropper.js 1.5.13 (CDN `cdnjs.cloudflare.com`) | Biblioteca de recorte (hoja de estilos y script cargados en crear y editar). |

### 3.6 Almacenamiento

| Ruta (disco `public`) | Contenido |
|---|---|
| `storage/app/public/news-images/` | Imágenes de noticias con nombre `news_{uuid}.jpg`. |

La imagen se sirve desde `storage/{ruta}` mediante el enlace simbólico `php artisan storage:link`.

---

## 4. Flujo de Funcionamiento

### 4.1 Listado y filtros

1. El administrador abre "Gestión de Noticias" (`GET /admin/news`).
2. Antes de consultar, `index` publica las noticias vencidas: las que tienen `status = programado` y `scheduled_at` menor o igual a la fecha actual pasan a `publicado` y su `scheduled_at` queda en nulo.
3. Lee el parámetro `tab` (`all`, `publicado`, `programado` o `borrador`; cualquier otro valor equivale a todas) y lista las noticias de la más reciente a la más antigua, 10 por página, conservando la pestaña en la paginación.
4. Calcula los contadores de las cuatro pestañas.

La tabla muestra:

| Columna | Contenido |
|---|---|
| Estado | Distintivo Publicado (verde), Programado (amarillo con reloj) o Borrador (gris). |
| Título del aviso | Título de la noticia. |
| Autor | Nombre del usuario creador o "Administrador" si no hay relación. |
| Programación / Emisión | `scheduled_at` si existe; en caso contrario la fecha de creación. Formato `d/m/Y H:i`. |
| Acciones | Ver, Editar y Eliminar (con confirmación). |

### 4.2 Crear una noticia

1. El administrador pulsa el botón de nuevo aviso (`GET /admin/news/create`).
2. Completa el formulario:

| Campo | Obligatorio | Validación |
|---|:---:|---|
| Título | Sí | Texto, máximo 255 caracteres. |
| Categoría | Sí | Texto, máximo 100 caracteres. El formulario ofrece General, Académico, Mantenimiento y Eventos. |
| Resumen / extracto | No | Texto, máximo 300 caracteres. |
| Contenido detallado | Sí | Texto, sin límite de longitud definido. |
| Imagen ilustrativa | No | Se recorta en el navegador (ver 4.3). |
| Fecha y hora de publicación | No | Campo `datetime-local`. |
| Estado | Sí | `publicado`, `borrador` o `programado`. |

3. `POST /admin/news` ejecuta `store`:
   - Si se recibió `cropped_image`, decodifica la imagen en base64 y la guarda como `news-images/news_{uuid}.jpg` en el disco `public`.
   - Si se indicó una fecha, la normaliza al formato `Y-m-d H:i:s`. Si esa fecha es futura, fuerza el estado `programado`, sin importar el estado elegido.
   - Crea la noticia con el ID del administrador autenticado como autor.
4. Redirige al listado con el mensaje "¡Aviso guardado exitosamente!".

**Resultado según estado y fecha**

| Estado elegido | Fecha de programación | Estado final | `scheduled_at` |
|---|---|---|---|
| `publicado` | Vacía | `publicado` | Nulo |
| `publicado` | Pasada | `publicado` | La fecha indicada |
| `publicado` o `borrador` | Futura | `programado` | La fecha indicada |
| `borrador` | Vacía | `borrador` | Nulo |
| `programado` | Futura | `programado` | La fecha indicada |
| `programado` | Vacía | `programado` | Nulo (el comando no la publica) |

### 4.3 Imagen ilustrativa

1. El administrador selecciona un archivo (`png`, `jpg`, `jpeg` o `webp`).
2. `news-cropper.js` lo muestra en Cropper.js con proporción 16:9.
3. Al pulsar "Aplicar Recorte" se genera un lienzo de 1200 × 675 px, se codifica como JPEG con calidad 0,9 en base64 y se guarda en el campo oculto `cropped_image`; se muestra una miniatura de 90 px de alto.
4. "Cancelar" descarta el recorte.
5. Al guardar, el servidor decodifica la cadena y la almacena. El archivo original no se envía: el selector de archivo no tiene atributo `name`.
6. En la edición, el botón "Reajustar" reabre el recorte sobre la imagen existente.

El servidor no valida el tipo ni el tamaño de la cadena `cropped_image`; la restricción de formato (`png`, `jpg`, `jpeg`, `webp`) la aplica el atributo `accept` del selector de archivo en el navegador.

### 4.4 Editar una noticia

1. El administrador pulsa "Editar" (`GET /admin/news/{id}/edit`). `edit` convierte `scheduled_at` al formato `Y-m-d\TH:i` para el campo de fecha.
2. Envía el formulario con `PUT /admin/news/{id}`. Las validaciones de campos son las mismas de la creación.
3. **Imagen:**
   - Si marca "Eliminar imagen" (`remove_image = 1`), borra el archivo del disco y deja `image` en nulo.
   - Si hay un nuevo recorte (`cropped_image`), elimina el archivo anterior y guarda el nuevo.
4. **Programación:** si el campo de fecha tiene valor, se normaliza y reemplaza a la anterior; si está vacío, se conserva `scheduled_at` actual. Si la fecha resultante es futura, el estado final es `programado`, aunque se haya elegido otro.
5. Actualiza la noticia (el autor original no cambia) y redirige con el mensaje "¡Noticia actualizada correctamente!".

Consecuencia: una noticia con fecha futura sigue programada mientras no se cambie la fecha por una pasada o actual, aunque el estado seleccionado sea `publicado`; dejar el campo de fecha vacío no elimina la programación.

### 4.5 Vista previa

`GET /admin/news/{id}` muestra categoría, título, imagen (si existe), autor, fecha de creación y el contenido. Es una vista de apoyo del administrador; el contenido se imprime sin escapar (ver sección 1).

### 4.6 Eliminar una noticia

1. El administrador pulsa "Eliminar" y confirma ("¿Estás seguro de eliminar esta noticia?").
2. `DELETE /admin/news/{id}` ejecuta `destroy`: elimina el archivo de imagen del disco (si existe) y luego la fila.
3. Redirige al listado con el mensaje "¡Noticia eliminada correctamente!".

### 4.7 Publicación automática y consulta pública

1. La publicación de las noticias programadas ocurre en tres puntos: el comando `news:publish-scheduled` (cada minuto), la apertura del listado del panel y la apertura de la página pública `/news` (ver [`tareas-programadas.md`](./tareas-programadas.md), sección 4.4).
2. La página pública muestra solo noticias con `status = publicado`, de la más reciente a la más antigua, 9 por página, con ventana modal de lectura (ver [`paginas-publicas-y-errores.md`](./paginas-publicas-y-errores.md), sección 4.4).

---

## 5. Rutas y Permisos

### 5.1 Rutas de administración

| Método | URI | Nombre | Controlador | Middleware |
|---|---|---|---|---|
| GET | `/admin/news` | `admin.news.index` | `NewsController@index` | `auth`, `verified`, `can:manage-users` |
| GET | `/admin/news/create` | `admin.news.create` | `NewsController@create` | `auth`, `verified`, `can:manage-users` |
| POST | `/admin/news` | `admin.news.store` | `NewsController@store` | `auth`, `verified`, `can:manage-users` |
| GET | `/admin/news/{news}` | `admin.news.show` | `NewsController@show` | `auth`, `verified`, `can:manage-users` |
| GET | `/admin/news/{news}/edit` | `admin.news.edit` | `NewsController@edit` | `auth`, `verified`, `can:manage-users` |
| PUT | `/admin/news/{news}` | `admin.news.update` | `NewsController@update` | `auth`, `verified`, `can:manage-users` |
| DELETE | `/admin/news/{news}` | `admin.news.destroy` | `NewsController@destroy` | `auth`, `verified`, `can:manage-users` |

### 5.2 Ruta pública

| Método | URI | Nombre | Controlador | Middleware |
|---|---|---|---|---|
| GET | `/news` | `news.index` | `NewsController@publicIndex` | Ninguno |

### 5.3 Permisos

| Capacidad | Visitante | Estudiante | Docente | Administrador |
|---|:---:|:---:|:---:|:---:|
| Ver noticias publicadas (`/news`) | Sí | Sí | Sí | Sí |
| Ver borradores y programadas | No | No | No | Sí |
| Crear, editar y eliminar noticias | No | No | No | Sí |

Los parámetros `{news}` se resuelven por ID (*route model binding*); un ID inexistente responde 404.

---

## 6. Datos

### 6.1 Tabla `news`

| Campo | Tipo | Nulo | Por defecto | Restricción |
|---|---|---|---|---|
| `id` | bigint unsigned | No | Autoincremental | Clave primaria |
| `title` | varchar(255) | No | | |
| `content` | text | No | | |
| `category` | varchar(255) | No | `General` | |
| `excerpt` | text | Sí | | Validado hasta 300 caracteres |
| `image` | varchar(255) | Sí | | Ruta relativa al disco `public` |
| `status` | varchar(255) | No | `publicado` | `publicado`, `programado` o `borrador` |
| `scheduled_at` | datetime | Sí | | Fecha de publicación programada |
| `user_id` | bigint unsigned | No | | Clave foránea a `users.id`, `ON DELETE CASCADE` |
| `created_at`, `updated_at` | timestamp | Sí | | |

La eliminación de un usuario elimina en cascada sus noticias (ver [`base-datos.md`](./base-datos.md), sección 4.4). Las migraciones asociadas son `create_news_table`, `add_fields_to_news_table` (categoría, extracto e imagen) y `add_scheduled_at_to_news_table`.

### 6.2 Estados

| Estado | Visible al público | Cómo se alcanza |
|---|:---:|---|
| `publicado` | Sí | Elegido por el administrador, o por vencimiento de una noticia programada. |
| `programado` | No | Fecha de programación futura, o elegido por el administrador. |
| `borrador` | No | Elegido por el administrador. |

### 6.3 Parámetros operativos

| Parámetro | Valor |
|---|---|
| Registros por página (panel) | 10 |
| Registros por página (público) | 9 |
| Proporción y tamaño de la imagen | 16:9, 1200 × 675 px, JPEG con calidad 0,9 |
| Nombre de archivo | `news_{uuid}.jpg` |
| Directorio de imágenes | `news-images/` en el disco `public` |
| Formato de fecha almacenada | `Y-m-d H:i:s` |
| Formato de fecha en el campo del formulario | `Y-m-d\TH:i` |
| Frecuencia de publicación automática | Cada minuto |

### 6.4 Mensajes del sistema

| Acción | Mensaje |
|---|---|
| Crear | ¡Aviso guardado exitosamente! |
| Actualizar | ¡Noticia actualizada correctamente! |
| Eliminar | ¡Noticia eliminada correctamente! |
