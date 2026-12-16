# First Spring Boot project

My first web application built with Spring Boot as part of the Java Programming [CII3SE004CI] course at Vistula University.

## Installation & run

1. Clone repository.
   ```bash
   git clone https://github.com/igorssubocs/first-project-java-spring.git
   ```
2. Open project in IntelliJ IDEA.
3. Run the main application class
4. Open `http://localhost:8080/greeting?name=Vistula` in the browser.

## Tech

- Java
- Spring Boot
- Maven
- Spring Web
- HTML
- Lombok
- Thymeleaf
- IntelliJ IDEA

## Endpoints

| Method | Endpoint |
|---|---|
| GET | `/greeting` |
| GET | `/greeting?name=Vistula` |

## How it works

- `@Controller` – methods return the name of an HTML view.
- `greeting()` returns `"greeting"`, and Thymeleaf renders `templates/greeting.html`.
- `@RequestParam` – reads `name` from the URL (default: `World`).
- `vistula.png` is served from `static/images`.

## Project structure

```
src/main
├── java/pl/edu/vistula/first_project_java_spring
│   ├── FirstProjectJavaSpringApplication.java
│   └── controller
│       └── HelloController.java
└── resources
    ├── application.properties
    ├── static/images
    │   └── vistula.png
    └── templates
        └── greeting.html
```

## Screenshots

### Application started
![App started](screenshots/01-app-started.png)

### Default greeting (`localhost:8080/greeting`)
![Default greeting](screenshots/02-greeting-default.png)

### Greeting with name (`localhost:8080/greeting?name=Vistula`)
![Greeting with name](screenshots/03-greeting-name.png)