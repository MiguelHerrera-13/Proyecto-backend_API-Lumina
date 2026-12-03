# API Lumina — Backend

API REST del sistema **Lumina** para la gestión integral de cuidados de pacientes, turnos, tratamientos, medicamentos, reportes diarios, control de ingestas, incidentes y alertas clínicas.

---

## Swagger / Documentación interactiva (OpenAPI 3)

Una vez levantado el servidor backend, la documentación interactiva de todos los endpoints está disponible en el navegador en:

- **Swagger UI:** `http://localhost:8080/swagger-ui/index.html` (o `http://localhost:8080/swagger-ui.html`)
- **Especificación OpenAPI (JSON):** `http://localhost:8080/v3/api-docs`

### Cómo probar endpoints con JWT desde Swagger

1. Abrí `http://localhost:8080/swagger-ui/index.html` en Chrome o cualquier navegador.
2. Desplegá la sección **Autenticación** y ejecutá `POST /api/auth/login` con un email y contraseña válidos.
3. Copiá el token JWT devuelto en la respuesta.
4. Hacé clic en el botón **Authorize** (arriba a la derecha en Swagger UI), pegá el token (sin el prefijo `Bearer `) y confirmá.
5. Swagger incluirá automáticamente el header `Authorization: Bearer <token>` en las peticiones.

### Módulos disponibles en Swagger

- **Autenticación** (`/api/auth/**`)
- **Usuarios** (`/api/usuarios/**`)
- **Pacientes** (`/api/pacientes/**`)
- **Turnos** (`/api/turnos/**`)
- **Reportes Diarios** (`/api/reportes-diarios/**`)
- **Control de Ingesta** (`/api/reportes-diarios/{idReporte}/ingestas/**`)
- **Incidentes** (`/api/reportes-diarios/{idReporte}/incidentes/**`)
- **Tratamientos** (`/api/tratamientos/**`)
- **Medicamentos** (`/api/medicamentos/**`)
- **Alertas** (`/api/alertas/**`)

---

## Requisitos previos

- **Java JDK 25**
- **MySQL 8.x** corriendo localmente con una base de datos llamada `bd_lumina`

---

## Configuración y ejecución local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/MiguelHerrera-13/Proyecto-backend_API-Lumina.git
   cd Proyecto-backend_API-Lumina
   ```

2. **Configurar las propiedades de la aplicación:**
   Copiá el archivo de ejemplo y ajustá usuario/contraseña de MySQL si corresponde:
   - Origen: `src/main/resources/application.properties.example`
   - Destino: `src/main/resources/application.properties`

3. **Levantar el servidor backend:**
   - En **Windows (PowerShell / CMD):**
     ```powershell
     .\mvnw.cmd spring-boot:run
     ```
   - En **Linux / macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```

   El servidor iniciará por defecto en el puerto **`8080`**.

4. **Acceder a Swagger UI:**
   Abrí `http://localhost:8080/swagger-ui/index.html` en el navegador.

---

## Tecnologías principales

- **Java 25** & **Spring Boot 4.1.0**
- **Spring Web** / **Spring Data JPA** / **Spring Validation**
- **Spring Security** + **JWT (`jjwt 0.12.6`)**
- **Springdoc OpenAPI (`springdoc-openapi-starter-webmvc-ui 3.1.1`)**
- **MySQL Connector/J**

---

## Documentación adicional

En la carpeta [`docs/`](docs/) se encuentran guías detalladas de endpoints y la colección de Postman (`docs/Lumina_API.postman_collection.json`).
