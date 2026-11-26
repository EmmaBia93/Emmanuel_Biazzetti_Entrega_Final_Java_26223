# articulo-api-mysql

## Descripción del proyecto

API REST para la gestión de un catálogo de artículos (id, nombre, precio). Permite registrar, listar, consultar, modificar y eliminar artículos. Los datos se persisten en una base de datos MySQL. Está desarrollada como un monolito en capas (Controller → Service → ServiceImpl → Repository → MySQL).

## Tecnologías utilizadas

- Java 17
- Spring Boot 3.2.5
- Maven
- Spring Web
- Spring Data JPA + Hibernate
- MySQL (MySQL Connector/J)
- Postman (pruebas)

## Requisitos para ejecutar la aplicación

- JDK 17 instalado
- Maven (o usar el wrapper si se agrega)
- MySQL Server 8 en ejecución en `localhost:3306`
- Postman para probar los endpoints

## Configuración de MySQL

1. Crear la base de datos:

   ```sql
   CREATE DATABASE articulos_db;
   ```

2. Revisar `src/main/resources/application.properties`. El usuario por defecto es `root`. La contraseña **no** está en el repositorio: se lee de la variable de entorno `DB_PASSWORD`.

   - Windows (PowerShell): `$env:DB_PASSWORD="tu_contraseña"`
   - Linux / macOS: `export DB_PASSWORD="tu_contraseña"`

3. La tabla `articulo` la crea Hibernate automáticamente (`spring.jpa.hibernate.ddl-auto=update`).

## Instrucciones de ejecución

```bash
mvn spring-boot:run
```

La API queda disponible en `http://localhost:8080/api/articulos`.

Para verificar los datos en MySQL:

```sql
USE articulos_db;
DESCRIBE articulo;
SELECT * FROM articulo;
```

## Endpoints disponibles

| Método | Endpoint              | Descripción                    | Respuestas |
|--------|-----------------------|--------------------------------|------------|
| GET    | `/api/articulos`      | Listar todos los artículos     | 200        |
| GET    | `/api/articulos/{id}` | Consultar un artículo por ID   | 200 / 404  |
| POST   | `/api/articulos`      | Crear un artículo              | 200        |
| PUT    | `/api/articulos/{id}` | Modificar un artículo          | 200 / 404  |
| DELETE | `/api/articulos/{id}` | Eliminar un artículo           | 204 / 404  |

Ejemplo de body para POST / PUT:

```json
{
  "nombre": "Teclado",
  "precio": 15000
}
```

## Pruebas con Postman

Importar el archivo `Articulo API MySQL.postman_collection.json` (colección "Articulo API MySQL") que incluye los casos de prueba de la consigna.

## Grabación de las pruebas

Link de YouTube: https://www.youtube.com/watch?v=LmI0VfXBJ6A
