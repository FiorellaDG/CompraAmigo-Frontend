# Validacion tecnica del frontend

Jornada de referencia reportada: 29/11/2026.

GitHub Actions instala las dependencias
y compila Angular para produccion.

El catalogo incorpora:
- Busqueda normalizada.
- Filtro por categoria.
- Ordenamiento por precio.
- Sugerencias mediante distancia de edicion.

Comandos de verificacion:
npm ci
npm run build

Archivos de referencia:
- .github/workflows/frontend-ci.yml
- src/app/model/filtros-catalogo.ts

La revision es documental. No acredita
una nueva ejecucion de pruebas.
