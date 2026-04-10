# API Documentation

### Base URL

```
http://localhost:8080/api
```

### Authentication

Authentication uses **JWT access tokens** with refresh token rotation. Tokens are short-lived and must be refreshed using the `/auth/refresh` endpoint before expiration.

Include the token in the `Authorization` header:

```
Authorization: Bearer <your-jwt-token>
```

All authentication endpoints are public and do not require authorization. This also applies to the health endopint and the two api documentation endpoints mentioned below.

## Swagger / OpenAPI

Interactive API documentation is available via **Swagger UI** and the **OpenAPI specification**.

### Swagger UI

Access the interactive documentation at:

```
http://localhost:8080/swagger-ui/index.html
```

### OpenAPI JSON

Download the OpenAPI specification:

```
http://localhost:8080/v3/api-docs
```

The API is documented using **springdoc-openapi-starter-webmvc-ui 2.8.6** with annotations on controllers for automatic OpenAPI generation.

