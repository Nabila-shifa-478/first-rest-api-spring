# First REST API – Spring Boot

**Author:** Nabila Islam Shifa (Student ID: 74950), Vistula University

## Description

A simple REST API built with Spring Boot for managing **products**. It supports the full CRUD cycle:
create, read (one / all), update and delete a product. Data is stored in an in-memory H2 database
(it is reset every time the application restarts). The API is documented and can be tried out in Swagger UI.

The code is organised in layers: **Controller → Service → Repository**, with a Mapper (request/response DTOs)
and a global exception handler (`@ControllerAdvice`) that returns a JSON error message with HTTP 404 when a product does not exist.

## Technologies used

- Java 17
- Spring Boot 4.1.3 (Spring Web MVC)
- Spring Data JPA / Hibernate
- H2 in-memory database (with H2 console)
- Maven
- springdoc-openapi (Swagger UI)
- Spring Boot DevTools
- IntelliJ IDEA

## How to run

1. Open the project in IntelliJ IDEA and run `FirstRestApiSpringApplication`
   (or run `mvn spring-boot:run`).
2. Swagger UI: http://localhost:8080/swagger-ui/index.html
3. H2 console: http://localhost:8080/console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password)

## Endpoints

| Method | URL | Description | Success | Error |
|--------|-----|-------------|---------|-------|
| POST | `/api/v1/products` | Create a product | 201 | – |
| GET | `/api/v1/products/{id}` | Get one product | 200 | 404 |
| GET | `/api/v1/products` | Get all products | 200 | – |
| PUT | `/api/v1/products/{id}` | Update a product | 200 | 404 |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 | 404 |

## Screenshots – the application in action (use cases)

### Swagger UI
![Swagger UI](screenshots/01-swagger-ui.png)

### Create a product (POST) – 201
![Create Apple](screenshots/02-create-product-apple-201.png)
![Create Banana](screenshots/03-create-product-banana-201.png)

### Get all products (GET) – 200
![Get all](screenshots/04-get-all-products-200.png)

### Get a product by id (GET) – 200
![Get by id](screenshots/05-get-product-by-id-200.png)

### Product not found (GET) – 404
![Get 404](screenshots/06-get-product-not-found-404.png)

### Update a product (PUT) – 200
![Update](screenshots/07-update-product-200.png)

### Update a missing product (PUT) – 404
![Update 404](screenshots/08-update-product-not-found-404.png)

### Delete a product (DELETE) – 204
![Delete](screenshots/09-delete-product-204.png)

### Delete a missing product (DELETE) – 404
![Delete 404](screenshots/10-delete-product-not-found-404.png)

### Data in the H2 database
![H2 select](screenshots/11-h2-console-select.png)
![H2 final data](screenshots/12-h2-console-final-data.png)
