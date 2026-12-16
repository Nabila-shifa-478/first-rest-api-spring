# First Spring Project – Hello Vistula

**Author:** Nabila Islam Shifa (Student ID: 74950), Vistula University

## Description

My first Spring Boot web application. It has a controller with two endpoints:

- `/` – returns the plain text "Hello Vistula, in my first Spring controller."
- `/greeting?name=Nabila` – renders a Thymeleaf page that greets the given name, shows a short
  introduction ("I am Nabila Islam Shifa and I am a student at Vistula University.") and an image.

## Technologies used

- Java 17
- Spring Boot 4.2.0 (Spring Web MVC)
- Thymeleaf (HTML templates)
- Lombok
- Maven
- IntelliJ IDEA

## How to run

Run the main application class in IntelliJ IDEA (or `mvn spring-boot:run`) and open:

- http://localhost:8080/
- http://localhost:8080/greeting?name=Nabila

## Screenshots – the application in action

### Greeting page: `/greeting?name=Nabila`
![Greeting page](screenshots/01-greeting-page.png)
