# Arquitectura del Sistema - CompraAmigo

## 1. Introducción

CompraAmigo utiliza una arquitectura web cliente-servidor que separa la interfaz de usuario, la lógica de negocio y el almacenamiento de información.

El proyecto está organizado en dos aplicaciones principales:

- Frontend: desarrollado con Angular y TypeScript.
- Backend: desarrollado con Java y Spring Boot.

Ambas aplicaciones utilizan servicios HTTP para intercambiar información, mientras que PostgreSQL almacena los datos del sistema.

## 2. Tecnologías utilizadas

### Frontend

- Angular 22: framework para desarrollar la interfaz web.
- TypeScript: lenguaje utilizado para la lógica de los componentes.
- Angular Material: biblioteca de componentes visuales.
- RxJS: gestión de operaciones asíncronas.
- HttpClient: comunicación con los servicios del backend.
- Angular Router: navegación entre las diferentes secciones.

### Backend

- Java 21: lenguaje de programación.
- Spring Boot 4: framework para desarrollar los servicios REST.
- Spring Security: administración de autenticación y autorización.
- JWT: mecanismo de autenticación mediante tokens.
- Spring Data JPA: persistencia y acceso a datos.
- Hibernate: mapeo entre objetos Java y tablas de la base de datos.
- PostgreSQL: sistema de gestión de base de datos.
- Swagger / OpenAPI: documentación de los servicios REST.

## 3. Arquitectura general

El sistema se organiza en tres niveles principales:

### 3.1. Capa de presentación

Corresponde al frontend desarrollado con Angular.

Se encarga de mostrar la información al usuario, recibir sus acciones y presentar los resultados obtenidos desde el backend.

Sus principales elementos son:

- Componentes de Angular.
- Formularios y controles de Angular Material.
- Rutas y navegación.
- Guards para controlar el acceso.
- Servicios HTTP para consumir la API.
- Interceptor para adjuntar el token JWT.

### 3.2. Capa de lógica de negocio

Corresponde al backend desarrollado con Spring Boot.

Se encarga de procesar las solicitudes, aplicar las operaciones correspondientes y gestionar la información del sistema.

Se encuentra organizada en:

- Controllers: reciben las solicitudes HTTP.
- DTOs: representan los datos intercambiados.
- Services: definen las operaciones de negocio.
- ServiceImpl: implementan la lógica de los servicios.
- Repositories: realizan las operaciones de persistencia.
- Security: gestiona la autenticación y autorización.

### 3.3. Capa de datos

Está conformada por PostgreSQL y las entidades administradas mediante JPA.

Almacena información relacionada con:

- Usuarios y roles.
- Productos y categorías.
- Carritos y detalles de carrito.
- Pedidos y detalles de pedidos.
- Favoritos.
- Consultas del chat.

## 4. Diagrama de arquitectura

```mermaid
flowchart TD
    A[Usuario] --> B[Frontend Angular]
    B --> C[Componentes y rutas]
    C --> D[Servicios HttpClient]
    D --> E[API REST]
    E --> F[Spring Security y JWT]
    F --> G[Controllers]
    G --> H[DTOs y Services]
    H --> I[ServiceImpl]
    I --> J[Repositories]
    J --> K[JPA / Hibernate]
    K --> L[(PostgreSQL)]
```

## 5. Organización del frontend

El frontend mantiene una estructura basada en componentes independientes y servicios reutilizables.

Entre sus principales módulos se encuentran:

- Login: autenticación y registro de usuarios.
- Catálogo: consulta y búsqueda de productos.
- Detalle de producto: información específica de cada artículo.
- Carrito: administración de productos seleccionados.
- Checkout: formulario de compra.
- Pedidos: historial y seguimiento.
- Perfil: información del usuario.
- Administración: gestión de productos y pedidos.
- Soporte: consultas y solicitudes de asistencia.

La navegación utiliza carga diferida de componentes mediante Angular Router.

También incorpora guards para restringir determinadas rutas según el estado de sesión y el rol del usuario.

## 6. Organización del backend

El backend utiliza una arquitectura por capas para separar las responsabilidades del sistema.

### Controllers

Gestionan las solicitudes HTTP y exponen los servicios REST.

Entre los controladores identificados se encuentran:

- ProductoController.
- CategoriaController.
- CarritoController.
- PedidoController.
- FavoritoController.
- ImpactoController.
- DashboardController.
- ConsultaChatController.
- AuthController.
- UserController.

### Services y ServiceImpl

Separan las operaciones de negocio de los controladores.

Cada módulo cuenta con una interfaz de servicio y su correspondiente implementación.

### Repositories

Permiten consultar, registrar, actualizar y eliminar información mediante Spring Data JPA.

### Entities

Representan las principales entidades persistidas en PostgreSQL, como Usuario, Producto, Categoría, Carrito y Pedido.

### DTOs

Permiten definir los datos utilizados en las solicitudes y respuestas de la API, evitando depender directamente de las entidades en todos los intercambios.

## 7. Seguridad y autenticación

La aplicación utiliza Spring Security y JSON Web Tokens (JWT).

El proceso de autenticación contempla:

1. El usuario envía sus credenciales.
2. El backend verifica la información recibida.
3. Se genera un token JWT cuando la autenticación es satisfactoria.
4. El frontend conserva el token para las solicitudes autenticadas.
5. El interceptor agrega el encabezado Authorization con el esquema Bearer.
6. Spring Security verifica el token antes de permitir el acceso a los recursos protegidos.

El sistema contempla dos roles principales:

- ROLE_USER.
- ROLE_ADMIN.

Las contraseñas se gestionan mediante BCrypt.

## 8. Comunicación entre frontend y backend

La comunicación se realiza mediante solicitudes HTTP hacia una API REST.

El frontend utiliza HttpClient para consumir los servicios del backend.

En el entorno local, las solicitudes que comienzan con `/api` se redirigen mediante `proxy.conf.json` hacia el servidor Spring Boot en el puerto 8080.

La configuración centralizada permite administrar la dirección de la API mediante los archivos de entorno de Angular.

## 9. Modelo de datos

Las principales relaciones identificadas en las entidades son:

- Un usuario tiene un rol asignado.
- Un usuario puede tener un carrito.
- Un carrito contiene detalles de productos.
- Cada detalle de carrito referencia un producto.
- Un usuario puede registrar varios pedidos.
- Un pedido contiene detalles de los productos comprados.
- Un producto pertenece a una categoría.
- Los favoritos relacionan usuarios con productos.
- Las consultas del chat pueden asociarse a un usuario.

Estas relaciones permiten organizar la información y mantener la integridad de los datos mediante JPA.

## 10. Consideraciones de integración

La arquitectura define la comunicación entre Angular y Spring Boot mediante una API REST. Sin embargo, las versiones de frontend y backend revisadas presentan algunas diferencias en sus rutas y contratos de datos.

Por ello, antes de considerar completa la integración, es necesario verificar la correspondencia de los endpoints, los DTOs y las respuestas entre ambas aplicaciones.


## 11. Flujo de procesamiento de pedidos

El módulo de pedidos permite registrar las compras realizadas por los usuarios y administrar su seguimiento.

El proceso implementado en el backend comprende las siguientes etapas:

1. El usuario envía una solicitud para crear un pedido.
2. El controlador recibe la información y verifica el rol autorizado.
3. El servicio comprueba que existan productos en el pedido.
4. Se verifica la existencia del usuario y de los productos.
5. Se comprueba que haya stock suficiente.
6. Se actualizan las existencias de los productos.
7. Se calculan el subtotal, el costo de envío y el total.
8. Se registra el pedido y sus respectivos detalles.
9. Se devuelve el resultado de la operación.


## 12. Conclusión

La arquitectura de CompraAmigo permite separar la presentación, la lógica de negocio y la persistencia de información.

Esta organización facilita el mantenimiento, la comprensión de los módulos y la evolución de las funcionalidades del comercio electrónico, manteniendo responsabilidades diferenciadas entre frontend y backend.
