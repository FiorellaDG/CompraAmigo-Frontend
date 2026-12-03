# Configuracion Nginx

Jornada de referencia reportada: 28/11/2026.

Nginx distribuye los archivos estaticos
de la aplicacion Angular.

La ruta /api/ funciona como proxy hacia
el servicio backend.

Variables utilizadas:
- PORT
- BACKEND_HOST
- BACKEND_PORT

La ruta /health devuelve HTTP 200.
Las rutas Angular utilizan index.html como respaldo.

Referencia: nginx.conf.template.
