# Spring Security Essentials 🔐

<p align="center"><img src="docs/banner.svg" width="100%" alt="Spring Security Essentials banner"/></p>

> My complete learning journey through **Spring Security**: how it works internally, then a hands-on **JWT authentication** implementation with a custom filter chain.

![Java](https://img.shields.io/badge/Java-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?logo=springsecurity)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens)

## 📚 Topics

1. Security attacks and why frameworks exist
2. Internal working of Spring Security
3. Authentication vs Authorization
4. Default behaviour out of the box
5. Core components (`SecurityFilterChain`, `AuthenticationManager`, `UserDetailsService`, `PasswordEncoder`)
6. Configuring the security filter chain
7. What is a JWT
8. Authenticating requests using JWT
9. `JwtAuthFilter` control flow, step by step
10. Exception handling in Spring Security

## 🏗️ JWT request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtAuthFilter
    participant A as AuthenticationManager
    participant API as Controller

    C->>API: POST /auth/login (credentials)
    API->>A: authenticate()
    A-->>API: Authentication OK
    API-->>C: JWT access token

    C->>F: GET /api/** + Authorization: Bearer <JWT>
    F->>F: validate signature and expiry
    F->>F: load user, set SecurityContext
    F->>API: continue filter chain
    API-->>C: 200 OK (or 401 / 403)
```

## 🧠 What I learned

- How the filter chain intercepts every request before it reaches a controller
- Building secure login flows and stateless JWT sessions
- Writing a custom `OncePerRequestFilter`
- Returning clean 401 / 403 responses with custom handlers
- Securing REST APIs for microservices

## 🚀 Run

```bash
./mvnw spring-boot:run
```

➡️ **Next level:** refresh tokens, OAuth2 login, role vs authority and method security are covered in my advanced notes (`AdvancedSpringSecuirty`).

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
