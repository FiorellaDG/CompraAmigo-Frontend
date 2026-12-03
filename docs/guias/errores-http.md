# documentar errores HTTP

Jornada de referencia reportada: 27/11/2026

Registro retrospectivo basado en el codigo disponible.

CompraService incluye la funcion mensajeDeError.
Estados 401 y 403: acceso rechazado.
Estados 502 y 504: problemas de comunicacion.
Estado 0: problema de conectividad.
Revisar solicitudes desde Network del navegador.
