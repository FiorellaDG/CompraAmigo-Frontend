# Interceptor de autenticacion

Jornada de referencia reportada: 27/11/2026.

El interceptor agrega Authorization Bearer
a las peticiones privadas de la API.

Los endpoints authenticate y register
se excluyen del envio del token.

Cuando una peticion privada devuelve 401,
se cierra la sesion y se redirige al login.

Referencia:
src/app/interceptor/login-interceptor.ts

Validacion pendiente:
comprobar solicitudes con token vencido.
