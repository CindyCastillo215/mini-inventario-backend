# MiniInventario — Backend (API REST)

API REST desarrollada con Java, Spring Boot y Maven para la gestión integral de inventario. Provee servicios para administrar categorías y productos, además de módulos para el manejo de archivos y el envío de notificaciones por correo electrónico. Incluye configuración de Docker para facilitar su despliegue.

## Funcionalidades

* **Gestión de categorías:** operaciones CRUD y capa de acceso a datos dedicada (`CategoriaController`, `CategoriaService`, `CategoriaDAO`).
* **Gestión de productos:** operaciones CRUD y persistencia mediante repositorio (`ProductoController`, `ProductoService`, `ProductoRepository`).
* **Gestión de archivos:** carga, almacenamiento y respuesta estructurada mediante DTO (`ArchivoController`, `ArchivoService`, `RespuestaDTO`).
* **Servicio de correo:** módulo desacoplado para envío de notificaciones (`EmailService`).
* **Despliegue en contenedor:** empaquetado reproducible mediante `Dockerfile`.

## Requisitos Previos

* JDK instalado (compatible con la versión definida en `pom.xml`)
* Base de datos configurada según las propiedades de `application.properties`
* *(Opcional)* Docker para ejecución en contenedor

## Instalación y Ejecución Local

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/CindyCastillo215/mini-inventario-backend.git](https://github.com/CindyCastillo215/mini-inventario-backend.git)
   cd mini-inventario-backend
   ```
2. Configura las credenciales de base de datos y correo electrónico en `src/main/resources/application.properties` (o mediante variables de entorno).
3. Ejecuta la aplicación usando Maven Wrapper:
   * **Linux / macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```
   * **Windows:**
     ```cmd
     mvnw.cmd spring-boot:run
     ```

## Ejecución con Docker

```bash
./mvnw clean package -DskipTests
docker build -t mini-inventario-backend .
docker run -p 8085:8085 mini-inventario-backend
```

## Tecnologías

* Java
* Spring Boot
* Maven
* Docker
