🚀 MS Usuario Tester (v3.0 Lite)

Interfaz de prueba ligera para API REST Spring Boot

Esta herramienta es una interfaz gráfica de una sola página (SPA) construida con HTML5, CSS3 y JavaScript Vanilla. Su propósito es facilitar las pruebas manuales de microservicios de usuarios, evitando la necesidad de herramientas complejas como Postman para flujos básicos de registro y listado.

📋 Características Principales

⚡ Zero Dependencias: Funciona directamente en el navegador sin Node.js, NPM ni servidores de desarrollo.

🔐 Soporte JWT: Manejo de autenticación mediante tokens Bearer.

📡 Cliente HTTP Integrado: Realiza peticiones POST y GET asíncronas (Fetch API).

🖥️ Panel de Logs: Visualización de respuestas JSON en tiempo real con resaltado de sintaxis.

🎨 UI Reactiva: Diseño moderno tipo "Dashboard" con modo oscuro (Dark Mode) por defecto.

📸 Capturas de Pantalla

1. Configuración y Autenticación

Permite configurar dinámicamente la BASE URL del backend y gestionar el Token de autorización.

2. Registro de Usuarios (POST)

Formulario validado para crear nuevos usuarios con soporte para datos anidados (lista de teléfonos).

3. Visualización de Datos

Panel dual que muestra la respuesta cruda (JSON) y una representación visual amigable de los usuarios.

Panel de Logs (JSON)

Vista Visual (Lista)





🚀 Cómo Usar

Descargar: Clona este repositorio o descarga el archivo index.html.

Ejecutar: Abre el archivo index.html en tu navegador web favorito (Chrome, Firefox, Edge).

Conectar:

Asegúrate de que tu backend (Spring Boot) esté corriendo (por defecto espera http://localhost:8080).

Si tu API está en otro puerto/dominio, cámbialo en el campo BASE URL.

🔌 Compatibilidad de la API

Esta interfaz está diseñada para consumir una API REST que cumpla con los siguientes contratos JSON:

1. Registrar Usuario (POST /register)

La interfaz envía el siguiente cuerpo JSON:

{
  "name": "Juan Perez",
  "email": "juan@ejemplo.com",
  "password": "Password123",
  "phones": [
    {
      "number": "1234567",
      "citycode": "1",
      "countrycode": "57"
    }
  ]
}


2. Listar Usuarios (GET /)

La interfaz espera recibir un arreglo de objetos:

[
  {
    "id": "uuid-string",
    "name": "Juan Perez",
    "email": "juan@ejemplo.com",
    "created": "2023-10-27T10:00:00",
    "isActive": true
  }
]


🛠️ Tecnologías

HTML5 Semantic

CSS3 Variables: Para un mantenimiento sencillo de la paleta de colores.

JavaScript (ES6+): Uso de async/await y manipulación del DOM nativa.

Desarrollado para pruebas de Microservicios Spring Boot.
