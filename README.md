# Car Store — ADO 3

Projeto Spring Boot com **Thymeleaf**, **Bean Validation**, **JPA** e **H2** com duas visões:
- **Pública** (catálogo): `/`
- **Admin** (CRUD): `/admin/cars`

## Requisitos
- JDK 17+
- Maven 3.9+

## Como rodar
```bash
mvn spring-boot:run
# ou
mvn clean package && java -jar target/carstore-0.0.1-SNAPSHOT.jar
```

## URLs
- Público: http://localhost:8080/
- Admin:  http://localhost:8080/admin/cars
- H2 Console: http://localhost:8080/console
  - JDBC URL: `jdbc:h2:~/carstoredb`
  - user: `sa`
  - senha: `sa`
