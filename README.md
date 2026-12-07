<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Spring Security: a shield with a check mark.">
  </picture>
</p>

A small Spring Boot API that shows JWT authentication end to end: sign up, log in, receive a token, and call a protected endpoint. Spring Security runs with a custom filter instead of sessions.

![Java](https://img.shields.io/badge/Java-22-123524?logo=openjdk&logoColor=FFB000)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.2-123524?logo=springboot&logoColor=FFB000)
![Spring Security](https://img.shields.io/badge/Spring_Security-123524?logo=springsecurity&logoColor=7DF9C2)
![JWT](https://img.shields.io/badge/JWT-jjwt-123524?logo=jsonwebtokens&logoColor=7DF9C2)
![MySQL](https://img.shields.io/badge/MySQL-123524?logo=mysql&logoColor=7DF9C2)

## How a request is authenticated

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AuthController
    participant F as JwtAuthFilter
    participant P as PostController

    C->>A: POST /auth/signup (name, email, password)
    C->>A: POST /auth/login (email, password)
    A-->>C: JWT (subject = user id, email and roles claims)

    C->>F: GET /posts/1 with Authorization: Bearer <JWT>
    F->>F: read token, get the user id from the subject
    F->>F: load the user, set the SecurityContext
    F->>P: continue the filter chain
    P-->>C: 200 OK
```

`WebSecurityConfig` makes the API stateless (`SessionCreationPolicy.STATELESS`), turns CSRF off, allows `/posts`, `/error` and `/auth/**` without a token, and requires authentication for everything else. `JwtAuthFilter` runs before `UsernamePasswordAuthenticationFilter`.

## Endpoints

| Method | Path | Auth |
|---|---|---|
| POST | `/auth/signup` | none |
| POST | `/auth/login` | none |
| GET | `/posts` | none (listed in the permit list) |
| GET | `/posts/{postId}` | token |
| POST | `/posts` | token |

Errors go through a `GlobalExceptionHandler` that returns an `ApiError`.

## Run it

You need JDK 22 and MySQL.

```bash
mysql -u root -p -e 'CREATE DATABASE `security-app`'
# set spring.datasource.username/password in src/main/resources/application.properties
./mvnw spring-boot:run
```

```bash
curl -X POST localhost:8080/auth/signup -H 'Content-Type: application/json' \
  -d '{"name":"Asha","email":"asha@example.com","password":"change-me-123"}'
curl -X POST localhost:8080/auth/login  -H 'Content-Type: application/json' \
  -d '{"email":"asha@example.com","password":"change-me-123"}'
```

## Things to know

- Access tokens expire after one minute (`1000*60` in `JwtService`), and there is no refresh token here. This is a learning setup.
- Every token carries the hard-coded roles `ADMIN` and `USER`, and the filter creates the authentication with no authorities.
- `application.properties` holds the database password and `jwt.secretKey` as literal values. Use environment variables and rotate the key, because it is in the git history.

## Project structure

```
src/main/java/com/example/demo4/SecurityApp/
├── config/        WebSecurityConfig, AppConfig
├── filters/       JwtAuthFilter
├── services/      AuthService, JwtService, UserService, PostService
├── controllers/   AuthController, PostController
├── entities/      User, PostEntity
└── advice/        ApiError, GlobalExceptionHandler
```

Next level: refresh tokens, OAuth2 login and method security are planned in [SpringSecurityAdvanced](https://github.com/Nayeemshaik29/SpringSecurityAdvanced).

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
