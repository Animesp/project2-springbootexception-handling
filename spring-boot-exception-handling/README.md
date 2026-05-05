# Spring Boot Exception Handling Demo

## Run
```bash
mvn spring-boot:run
```

## Test
GET /api/items/999 - triggers ItemNotFoundException, handled by @ExceptionHandler to 404 with message.

**Demo custom ItemNotFoundException + @ExceptionHandler in controller (GlobalExceptionHandler)**
