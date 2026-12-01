# Blog API - RESTful API

API REST desarrollada con **Laravel** para la gestión de publicaciones de blog. Implementa autenticación mediante **Laravel Sanctum**, administración de publicaciones y control de acceso para garantizar que cada usuario únicamente pueda gestionar sus propios registros.

## Tecnologías

- PHP 8.3+
- Laravel 13
- Laravel Sanctum 4
- PostgreSQL / SQLite
- Eloquent ORM
- Composer
- Pest / PHPUnit
- Postman

## Funcionalidades

- Registro de usuarios.
- Inicio y cierre de sesión mediante tokens de acceso.
- Autenticación de solicitudes utilizando Bearer Token.
- Creación, consulta, actualización y eliminación de publicaciones.
- Asociación de publicaciones con sus respectivos usuarios.
- Control de acceso para impedir que un usuario modifique o consulte publicaciones de otros usuarios.
- Validación de datos mediante Form Requests.
- Respuestas estructuradas mediante API Resources.
- Paginación de resultados (15 publicaciones por página).
- Limitación de solicitudes en los endpoints de autenticación.

## Requisitos

- PHP 8.3 o superior.
- Composer.
- PostgreSQL o SQLite.
- Extensiones de PHP necesarias para Laravel y el controlador de base de datos seleccionado.

## Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd blog-api
```

### 2. Instalar dependencias

```bash
composer install
```

### 3. Configurar variables de entorno

Crear el archivo `.env` a partir del archivo de ejemplo:

```bash
cp .env.example .env
```

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Generar la clave de aplicación:

```bash
php artisan key:generate
```

### 4. Configurar la base de datos

El archivo `.env.example` utiliza SQLite como configuración inicial.

Para utilizar SQLite, verifica que exista el archivo `database/database.sqlite`. Si no existe, créalo.

En Windows PowerShell:

```powershell
New-Item -ItemType File database/database.sqlite
```

En Linux, macOS o Git Bash:

```bash
touch database/database.sqlite
```

Verifica que la configuración del archivo `.env` sea:

```env
DB_CONNECTION=sqlite
```

También es posible utilizar PostgreSQL configurando las siguientes variables:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=blog_api
DB_USERNAME=postgres
DB_PASSWORD=TU_PASSWORD
```

### 5. Ejecutar migraciones

Crear las tablas necesarias para el funcionamiento de la aplicación:

```bash
php artisan migrate
```

### 6. Iniciar el servidor

```bash
php artisan serve
```

La API estará disponible en:

```text
http://127.0.0.1:8000
```

## Autenticación

La API utiliza **Laravel Sanctum** para gestionar tokens de acceso personales. Los endpoints de publicaciones requieren que el usuario esté autenticado.

### Registrar usuario

```http
POST /api/register
Content-Type: application/json
```

```json
{
    "name": "Usuario",
    "email": "usuario@example.com",
    "password": "password123"
}
```

Devuelve los datos del usuario registrado y un token de acceso.

### Iniciar sesión

```http
POST /api/login
Content-Type: application/json
```

```json
{
    "email": "usuario@example.com",
    "password": "password123"
}
```

Devuelve los datos del usuario y su token de acceso.

### Utilizar el token

Para acceder a los endpoints protegidos, se debe enviar el token obtenido durante el registro o inicio de sesión mediante el encabezado HTTP:

```http
Authorization: Bearer <TOKEN>
```

### Cerrar sesión

```http
POST /api/logout
```

Revoca el token utilizado en la solicitud actual.

## Endpoints principales

Todos los endpoints utilizan el prefijo `/api`.

| Método | Endpoint | Descripción | Acceso |
|---|---|---|---|
| POST | `/register` | Registrar un usuario. | Público |
| POST | `/login` | Iniciar sesión. | Público |
| POST | `/logout` | Cerrar sesión y revocar el token actual. | Autenticado |
| GET | `/posts` | Consultar las publicaciones del usuario autenticado. | Autenticado |
| POST | `/posts` | Crear una publicación. | Autenticado |
| GET | `/posts/{id}` | Consultar una publicación específica. | Autenticado y propietario |
| PUT | `/posts/{id}` | Actualizar una publicación. | Autenticado y propietario |
| PATCH | `/posts/{id}` | Actualizar parcialmente una publicación. | Autenticado y propietario |
| DELETE | `/posts/{id}` | Eliminar una publicación. | Autenticado y propietario |

### Estructura de las publicaciones

Los registros utilizan los siguientes campos:

| Campo | Descripción |
|---|---|
| `id` | Identificador de la publicación. |
| `user_id` | Identificador del usuario propietario. |
| `title` | Título de la publicación. |
| `content` | Contenido de la publicación. |
| `is_published` | Indica si la publicación está publicada. |
| `created_at` | Fecha de creación. |
| `updated_at` | Fecha de última actualización. |

### Crear una publicación

```http
POST /api/posts
Content-Type: application/json
Authorization: Bearer <TOKEN>
```

```json
{
    "title": "Mi primera publicación",
    "content": "Contenido de la publicación.",
    "is_published": true
}
```

El campo `is_published` es opcional y su valor predeterminado es `false`.

## Seguridad y validaciones

- Las rutas de publicaciones están protegidas mediante el middleware `auth:sanctum`.
- Cada publicación está asociada a un usuario mediante una relación uno a muchos.
- Los usuarios únicamente pueden consultar, actualizar o eliminar sus propias publicaciones.
- Las contraseñas se almacenan utilizando el mecanismo de hash de Laravel.
- El registro tiene un límite de 10 solicitudes por minuto.
- El inicio de sesión tiene un límite de 5 solicitudes por minuto.
- Se realizan validaciones para los campos obligatorios, formatos de correo electrónico y longitud de contraseñas.

### Códigos de respuesta HTTP

| Código | Descripción |
|---|---|
| `200 OK` | Solicitud procesada correctamente. |
| `201 Created` | Recurso creado correctamente. |
| `204 No Content` | Recurso eliminado correctamente. |
| `401 Unauthorized` | Falta autenticación o el token no es válido. |
| `403 Forbidden` | El usuario no tiene permiso para acceder al recurso. |
| `404 Not Found` | El recurso solicitado no existe. |
| `422 Unprocessable Content` | Error de validación de los datos enviados. |
| `429 Too Many Requests` | Se excedió el límite de solicitudes permitido. |

## Pruebas automatizadas

El proyecto incluye pruebas automatizadas desarrolladas con **Pest**, ubicadas en el directorio `tests/`.

Para ejecutarlas:

```bash
php artisan test
```

El archivo `phpunit.xml` configura PostgreSQL y utiliza una base de datos de pruebas denominada `blog_api_test`. Es necesario crearla y configurar correctamente la conexión de PostgreSQL antes de ejecutar las pruebas.

Entre los escenarios contemplados se encuentran la protección de rutas sin autenticación, la creación de publicaciones y la restricción de acceso a publicaciones pertenecientes a otros usuarios.

## Pruebas con Postman

Las pruebas funcionales de la API se realizaron utilizando **Postman**, verificando los endpoints de autenticación y las operaciones CRUD de publicaciones.

**La documentación y evidencia de las pruebas realizadas en Postman se encuentran en un archivo PDF independiente, proporcionado por separado y no incluido en este repositorio.**

## Estructura del proyecto

```text
blog-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Api/
│   │   │       ├── AuthController.php
│   │   │       └── PostController.php
│   │   ├── Requests/
│   │   │   ├── StorePostRequest.php
│   │   │   └── UpdatePostRequest.php
│   │   └── Resources/
│   │       └── PostResource.php
│   ├── Models/
│   │   ├── Post.php
│   │   └── User.php
│   └── Providers/
├── bootstrap/
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/
├── resources/
├── routes/
│   ├── api.php
│   ├── console.php
│   └── web.php
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── composer.lock
├── package.json
└── phpunit.xml
```

## Consideraciones

- Los tokens de autenticación son administrados por Laravel Sanctum y no corresponden a JWT.
- Las publicaciones se eliminan automáticamente cuando se elimina el usuario propietario, debido a la relación definida en la base de datos.
- El archivo `.env` contiene configuraciones locales y no debe publicarse en el repositorio.
- La configuración de conexión a la base de datos puede modificarse mediante variables de entorno.