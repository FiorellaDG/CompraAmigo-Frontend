# Guía de instalación de CompraAmigo

## 1. Descripción general

CompraAmigo es una aplicación web de comercio electrónico desarrollada mediante Angular para el frontend y Spring Boot para el backend. Utiliza PostgreSQL como sistema de gestión de base de datos.

## 2. Requisitos previos

Para ejecutar el proyecto se necesitan las siguientes herramientas:

- Java JDK 21.
- Maven 3.9 o compatible.
- Node.js compatible con Angular 22.
- npm 10.9.9.
- PostgreSQL.
- Git.

## 3. Configuración del backend

El backend está desarrollado con Spring Boot y utiliza PostgreSQL para almacenar la información.

Pasos:

1. Abrir la carpeta del backend.
2. Configurar la conexión a PostgreSQL.
3. Crear la base de datos `db_compraamigo`.
4. Configurar las variables de entorno necesarias:
   - `DB_URL`
   - `DB_USERNAME`
   - `DB_PASSWORD`
   - `JWT_SECRET`
   - `IP_FRONTEND`
5. Ejecutar el proyecto mediante Maven:

```bash
mvn spring-boot:run
```

El backend utiliza el puerto 8080 de forma predeterminada.

## 4. Configuración del frontend

El frontend utiliza Angular y Angular Material para desarrollar la interfaz de usuario.

Pasos:

1. Abrir la carpeta del frontend.
2. Instalar las dependencias:

```bash
npm.cmd ci
```

3. Iniciar el servidor de desarrollo:

```bash
npm.cmd start
```

4. Abrir el navegador en:

`http://localhost:4200/`

El archivo `proxy.conf.json` permite redirigir las solicitudes `/api` hacia el backend local.

## 5. Compilación y pruebas

Para generar la compilación del frontend:

```bash
npm.cmd run build
```

Para ejecutar las pruebas automatizadas:

```bash
npm.cmd test -- --watch=false
```

## 6. Consideraciones de seguridad

- No publicar contraseñas ni claves secretas en el repositorio.
- Configurar las credenciales mediante variables de entorno.
- Mantener protegidas las credenciales de acceso a PostgreSQL.
- Utilizar la versión del backend compatible con la rama del frontend.

## 7. Consideraciones finales

Antes de ejecutar la aplicación completa, se debe verificar que el backend y el frontend utilicen las rutas y estructuras de datos correspondientes a la misma versión del proyecto.
