# Compilacion Docker del frontend

Jornada de referencia reportada: 28/11/2026.

El Dockerfile utiliza una construccion multietapa.

Primera etapa:
- Node 22.22.0 Alpine.
- Instalacion mediante npm ci.
- Compilacion Angular para produccion.

Segunda etapa:
- Nginx stable Alpine.
- Copia de los archivos compilados.
- Exposicion del puerto 8080.

Comando de verificacion:
docker build -t compraamigo-frontend .

Referencia: Dockerfile.
