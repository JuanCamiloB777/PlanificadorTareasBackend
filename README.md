# Backend — Planificador de Tareas

API REST del Sprint 4 con **Spring Boot 4.2**, **Spring Data JPA**, **Validation** y **PostgreSQL 18**.

## Requisitos

- JDK 21 o superior (probado con JDK 25).
- PostgreSQL local en el puerto `5432`.
- No hace falta instalar Maven: el proyecto incluye **Maven Wrapper**.

## Base de datos

La base ya está creada:

```sql
CREATE DATABASE tasks_db;
```

La conexión está configurada en `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/tasks_db
spring.datasource.username=postgres
spring.datasource.password=********
```

> Esas credenciales son locales. Si el repositorio se publica, cambia la contraseña o muévela a una variable de entorno antes de hacer commit.

Hibernate crea la tabla `tasks` automáticamente con `spring.jpa.hibernate.ddl-auto=update`.

## Ejecutar

Desde la carpeta `backend`:

```powershell
.\mvnw.cmd spring-boot:run
```

La API queda en `http://localhost:8080`.

También se puede compilar y ejecutar el JAR:

```powershell
.\mvnw.cmd -DskipTests package
java -jar target\planificador-backend-0.0.1-SNAPSHOT.jar
```

## Endpoints

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/tasks` | Lista todas las tareas. |
| `POST` | `/api/tasks` | Crea una tarea. Responde `201`. |
| `PUT` | `/api/tasks/{id}` | Actualiza una tarea existente. Responde `200` o `404`. |
| `DELETE` | `/api/tasks/{id}` | Elimina una tarea. Responde `204` o `404`. |

### Modelo

| Campo | Tipo | Validación |
| --- | --- | --- |
| `id` | `Long` | Generado por la base (`IDENTITY`). |
| `name` | `String` | `@NotBlank` |
| `description` | `String` | Opcional. |
| `dueDate` | `LocalDate` | `@NotNull` |
| `status` | `String` | `@NotBlank` (por ejemplo `PENDING`, `IN_PROGRESS`, `DONE`). |

### Ejemplo de creación

```powershell
curl.exe -X POST http://localhost:8080/api/tasks `
  -H "Content-Type: application/json" `
  -d '{"name":"Preparar exposición","description":"Diapositivas","dueDate":"2026-12-20","status":"PENDING"}'
```

### Ejemplo de actualización

```powershell
curl.exe -X PUT http://localhost:8080/api/tasks/1 `
  -H "Content-Type: application/json" `
  -d '{"name":"Preparar exposición","description":"Diapositivas","dueDate":"2026-12-20","status":"DONE"}'
```

## Estructura

```
backend/
├── src/main/java/com/planificador/backend/
│   ├── PlanificadorBackendApplication.java
│   └── task/
│       ├── Task.java
│       ├── TaskRepository.java
│       └── TaskController.java
├── src/main/resources/application.properties
├── pom.xml
└── mvnw / mvnw.cmd
```

## Reto adicional

La conexión del frontend con `Fetch` y la configuración de CORS corresponden al **reto adicional** de la guía; no forman parte de los puntos obligatorios y no se implementaron en esta entrega.
