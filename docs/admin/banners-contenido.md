# Gestión de Banners y Contenido del Sitio

Documentación técnica del módulo de banners: textos e imagen de encabezado configurables por página desde el panel del administrador. Volver al [índice de documentación](../README.md).

---

## 1. Estado Actual

**Implementado y en funcionamiento** en el panel de administración. La configuración se guarda para las seis páginas públicas del sitio, y el **Home** es la página que actualmente muestra el banner configurado.

| Pantalla | Ruta | Descripción |
|---|---|---|
| Gestión de Banners y Encabezados | `/admin/banners` | Listado con pestañas Todas, Activas y Ocultas. |
| Configurar Encabezado de Página | `/admin/banners/create` | Alta de un banner para una página que aún no tiene uno. |
| Editar Configuración de Sección | `/admin/banners/{id}/edit` | Edición de textos, imagen y visibilidad. |

| Característica | Valor |
|---|---|
| Controlador | `Admin/BannerController` (recurso REST) |
| Modelo y tabla | `Banner` (`banners`) |
| Páginas configurables | `home`, `about`, `news`, `courses`, `instructors`, `contact` |
| Banners por página | Uno (`page_identifier` es único) |
| Imagen | Solo para la página Home; `jpeg`, `png`, `jpg` o `webp`, hasta 2 MB |
| Protección de las rutas | `can:manage-users` (solo administrador) |

Consideraciones de estado:

- Solo `PageController::home` consulta el modelo `Banner`. Del banner del Home se muestran el título, el subtítulo y la imagen. Para `about`, `news`, `courses`, `instructors` y `contact` el panel permite guardar la configuración, pero esas vistas usan textos propios definidos en la plantilla y no leen la tabla `banners`.
- Los campos `badge_text` (etiqueta) y `content_text` no se muestran en ninguna vista pública actualmente. `content_text` existe en la tabla y en `$fillable`, pero ningún formulario ni controlador lo escribe.
- La imagen del Home se muestra con `asset('storage/{ruta}')`, es decir, a través del disco `public`. El formulario del administrador resuelve la imagen con el disco definido en `BANNERS_DISK`.
- `Route::resource` registra también `GET /admin/banners/{banner}` (`show`), pero `BannerController` no define ese método.

---

## 2. Propósito del Componente

Permitir que el administrador modifique los textos y la imagen principal de las páginas del sitio sin editar código.

| Necesidad | Cómo la resuelve |
|---|---|
| Cambiar el mensaje de bienvenida del Home | Título, subtítulo e imagen del banner `home`. |
| Mostrar u ocultar un banner | Interruptor de estado activo (`is_active`). |
| Evitar configuraciones inconsistentes | Un banner por página y campos habilitados según la página elegida. |
| Evitar pérdidas de trabajo | Confirmación al cambiar de página y aviso al salir con cambios sin guardar. |

Rol destinatario: **administrador**. Rol beneficiado: **visitantes** (Home).

---

## 3. Estructura Interna

### 3.1 Controlador

`app/Http/Controllers/Admin/BannerController.php`

| Método | Función |
|---|---|
| `index` | Lista los banners con filtro por estado (10 por página) y contadores. |
| `create` | Muestra el formulario e indica las páginas que ya tienen banner. |
| `store` | Valida y crea el banner. |
| `edit` | Muestra el formulario de edición. |
| `update` | Valida y actualiza el banner (la página no cambia). |
| `destroy` | Elimina el banner y su imagen. |
| `fieldRules`, `payloadFor`, `storeImage`, `disk`, `messages` (privados) | Reglas de validación, filtrado de campos permitidos por página, almacenamiento de imagen, disco y mensajes de error. |

### 3.2 Modelo

`app/Models/Banner.php`

| Elemento | Detalle |
|---|---|
| Campos asignables | `page_identifier`, `title`, `subtitle`, `badge_text`, `content_text`, `image_path`, `is_active` |
| Casts | `is_active` booleano |
| Constante `PAGES` | Define, por página, la etiqueta, los campos editables (`fields`) y el texto de ayuda (`help`) |
| `pageKeys()` | Devuelve las claves de página válidas |
| `fieldsFor($page)` | Devuelve los campos editables de una página |
| Accesor `image_url` | URL pública de la imagen según el disco configurado, o nulo si no hay imagen |

### 3.3 Configuración

`config/banners.php`

| Clave | Valor | Variable de entorno |
|---|---|---|
| `disk` | `public` | `BANNERS_DISK` |
| `directory` | `banners` | No aplica |

### 3.4 Vistas

| Vista | Función |
|---|---|
| `resources/views/admin/banners/index.blade.php` | Pestañas, tabla de banners y paginación. |
| `resources/views/admin/banners/create.blade.php` | Pantalla de alta; informa cuando todas las páginas ya tienen banner. |
| `resources/views/admin/banners/edit.blade.php` | Pantalla de edición. |
| `resources/views/admin/banners/_form.blade.php` | Formulario compartido por alta y edición, con campos dinámicos. |
| `resources/views/page/home.blade.php` | Consume el banner activo del Home. |

### 3.5 Assets

| Archivo | Función |
|---|---|
| `resources/css/dashboard.css` | Estilos del panel. |
| `resources/js/banner-form.js` | Comportamiento dinámico del formulario (ver 4.2). |

### 3.6 Almacenamiento

| Ubicación | Contenido |
|---|---|
| `storage/app/public/banners/` (disco `BANNERS_DISK`, directorio `banners`) | Imágenes de banner con nombre generado por Laravel (`store`). |

---

## 4. Flujo de Funcionamiento

### 4.1 Listado

1. El administrador abre "Gestión de Banners" (`GET /admin/banners`).
2. `index` lee la pestaña `tab` (`all`, `active` o `hidden`; cualquier otro valor equivale a `all`).
3. Lista los banners del más reciente al más antiguo, 10 por página, conservando los parámetros de la consulta.
4. Calcula los contadores: todas, activas y ocultas.

La tabla muestra: página (identificador), título principal, estado (Activo u Oculto) y acciones (Editar y Eliminar con confirmación). Si no hay resultados, el mensaje depende de la pestaña activa.

### 4.2 Crear un banner

1. El administrador pulsa el botón de nuevo banner (`GET /admin/banners/create`).
2. En el selector "Página" las opciones ya configuradas aparecen deshabilitadas con la etiqueta "(ya configurada)". Si las seis páginas tienen banner, se muestra un aviso para editar o eliminar alguno.
3. `banner-form.js` lee la configuración enviada en el atributo `data-config` y, al elegir una página:
   - Habilita el contenedor de campos y muestra el texto de ayuda de la página.
   - Muestra únicamente los campos de esa página y deshabilita los demás, de modo que no se envían.
   - Si ya hay datos escritos y se cambia de página, solicita confirmación ("Los datos escritos en el formulario se perderán") y, al aceptar, limpia los campos.
4. Campos editables por página:

| Página | Etiqueta | Título | Subtítulo | Imagen | Descripción de la sección |
|---|:---:|:---:|:---:|:---:|---|
| `home` | Sí | Sí | Sí | Sí | Sección principal (hero) del Home. |
| `about` | Sí | Sí | Sí | No | Acerca de: etiqueta, título y propósito. |
| `news` | No | Sí | Sí | No | Encabezado del feed de noticias. |
| `courses` | Sí | Sí | Sí | No | Encabezado del catálogo de cursos. |
| `instructors` | Sí | Sí | Sí | No | Encabezado del cuerpo docente. |
| `contact` | No | Sí | Sí | No | Encabezado de ayuda y soporte. |

5. Validación (`POST /admin/banners`):

| Campo | Regla |
|---|---|
| `page_identifier` | Obligatorio, uno de los seis valores válidos y único en la tabla. |
| `title` | Obligatorio, texto, máximo 255 caracteres. |
| `subtitle` | Opcional, texto, máximo 1000 caracteres. |
| `badge_text` | Opcional, texto, máximo 150 caracteres. |
| `image_path` | Opcional, imagen `jpeg`, `png`, `jpg` o `webp`, máximo 2 MB. |
| `is_active` | Interruptor; si no se envía, se guarda como falso. |

6. `payloadFor` conserva solo los campos permitidos para la página; los demás se guardan como nulo. La imagen solo se almacena si la página admite `image_path` (únicamente `home`).
7. Se crea el registro y se redirige al listado con el mensaje "¡Banner y sección configurados exitosamente!".

Al guardar, el botón de envío se deshabilita y cambia a "Guardando...". Si hay cambios sin guardar, el navegador advierte antes de abandonar la página.

### 4.3 Editar un banner

1. El administrador pulsa "Editar" (`GET /admin/banners/{id}/edit`). El selector de página queda deshabilitado: la página de un banner no se puede cambiar.
2. Envía el formulario (`PUT /admin/banners/{id}`) con las mismas reglas de campo, sin `page_identifier`.
3. Si se carga una nueva imagen y la página admite imagen, el archivo se guarda y, una vez actualizado el registro, se elimina la imagen anterior del disco.
4. Se actualiza el estado `is_active` según el interruptor y se redirige con el mensaje "¡Banner actualizado correctamente!".

La edición no ofrece una opción para quitar la imagen sin reemplazarla; la imagen se elimina al borrar el banner.

### 4.4 Eliminar un banner

1. El administrador pulsa "Eliminar" y confirma ("¿Estás seguro de eliminar este banner?").
2. `DELETE /admin/banners/{id}` elimina la imagen del disco (si existe) y el registro.
3. Se redirige al listado con el mensaje "¡Banner eliminado correctamente!". La página queda disponible para configurar un nuevo banner.

### 4.5 Uso del banner en el Home

1. `PageController::home` busca el banner con `page_identifier = home` y `is_active = true`.
2. Si existe, la vista usa:
   - **Título:** se escapa con `e()` y la palabra "universitaria" se resalta con color.
   - **Subtítulo:** texto escapado.
   - **Imagen:** `asset('storage/' . image_path)`.
3. Si no existe un banner activo, el Home usa los textos predeterminados incluidos en la vista.

Ocultar un banner (`is_active = false`) o eliminarlo devuelve el Home a sus textos predeterminados.

---

## 5. Rutas y Permisos

### 5.1 Rutas

Definidas con `Route::resource('/admin/banners', BannerController::class)->names('admin.banners')` y el middleware `can:manage-users`, dentro del grupo `auth` y `verified`.

| Método | URI | Nombre | Acción | Observación |
|---|---|---|---|---|
| GET | `/admin/banners` | `admin.banners.index` | `index` | |
| GET | `/admin/banners/create` | `admin.banners.create` | `create` | |
| POST | `/admin/banners` | `admin.banners.store` | `store` | |
| GET | `/admin/banners/{banner}` | `admin.banners.show` | `show` | El controlador no define este método. |
| GET | `/admin/banners/{banner}/edit` | `admin.banners.edit` | `edit` | |
| PUT, PATCH | `/admin/banners/{banner}` | `admin.banners.update` | `update` | |
| DELETE | `/admin/banners/{banner}` | `admin.banners.destroy` | `destroy` | |

El parámetro `{banner}` se resuelve por ID (*route model binding*); un ID inexistente responde 404.

### 5.2 Permisos

| Capacidad | Visitante | Estudiante | Docente | Administrador |
|---|:---:|:---:|:---:|:---:|
| Ver el banner del Home | Sí | Sí | Sí | Sí |
| Listar, crear, editar y eliminar banners | No | No (403) | No (403) | Sí |

---

## 6. Datos

### 6.1 Tabla `banners`

| Campo | Tipo | Nulo | Por defecto | Restricción |
|---|---|---|---|---|
| `id` | bigint unsigned | No | Autoincremental | Clave primaria |
| `page_identifier` | varchar(255) | No | | Único. Valores permitidos: `home`, `about`, `news`, `courses`, `instructors`, `contact` |
| `title` | varchar(255) | No | | |
| `subtitle` | text | Sí | | Validado hasta 1000 caracteres |
| `badge_text` | varchar(255) | Sí | | Validado hasta 150 caracteres |
| `content_text` | text | Sí | | Sin uso en formularios ni vistas |
| `image_path` | varchar(255) | Sí | | Ruta relativa al disco configurado |
| `is_active` | boolean | No | `true` | |
| `created_at`, `updated_at` | timestamp | Sí | | |

Las migraciones asociadas son `create_banners_table` y `add_dynamic_fields_to_banners_table` (`badge_text` y `content_text`). La estructura general se describe en [`base-datos.md`](./base-datos.md).

### 6.2 Dónde se muestra cada campo

| Campo | Home | Otras páginas |
|---|---|---|
| `title` | Sí (título principal) | No se lee |
| `subtitle` | Sí | No se lee |
| `image_path` | Sí | No aplica |
| `badge_text` | No se muestra | No se lee |
| `content_text` | No se muestra | No se lee |
| `is_active` | Condiciona la visualización | No se lee |

### 6.3 Parámetros operativos

| Parámetro | Valor |
|---|---|
| Registros por página (listado) | 10 |
| Formatos de imagen | `jpeg`, `png`, `jpg`, `webp` |
| Tamaño máximo de imagen | 2 MB (2048 KB) |
| Disco de almacenamiento | `BANNERS_DISK` (por defecto `public`) |
| Directorio | `banners` |
| Pestañas del listado | `all`, `active`, `hidden` |

### 6.4 Mensajes del sistema

| Acción | Mensaje |
|---|---|
| Crear | ¡Banner y sección configurados exitosamente! |
| Actualizar | ¡Banner actualizado correctamente! |
| Eliminar | ¡Banner eliminado correctamente! |
| Página duplicada | Esa página ya tiene un banner. Edítalo desde el listado. |
| Imagen inválida | El archivo debe ser una imagen. / La imagen debe ser JPG, PNG o WEBP. / La imagen no puede pesar más de 2 MB. |
