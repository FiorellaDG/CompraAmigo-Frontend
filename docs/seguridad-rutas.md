# Seguridad de rutas Angular

Jornada de referencia reportada: 27/11/2026.

Las rutas utilizan requiereSesion, requiereCliente
y requiereAdmin para controlar la navegacion.

Las paginas administrativas requieren permisos
de administrador.

Archivos de referencia:
- src/app/app.routes.ts
- src/app/guards/auth-guard.ts

Validaciones recomendadas:
- Acceso sin iniciar sesion.
- Acceso con rol incorrecto.
- Acceso autorizado.

La seguridad definitiva debe aplicarse en el backend.
