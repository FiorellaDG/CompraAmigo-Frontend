# gestionar sesiones

Jornada de referencia reportada: 27/11/2026

Registro retrospectivo basado en el codigo disponible.

SesionService recupera el JWT mediante LoginService.
La sesion incluye userId, nombre y roles.
Los roles se recuperan desde localStorage.
El cierre de sesion se delega a LoginService.
Verificar permisos ROLE_USER y ROLE_ADMIN.
