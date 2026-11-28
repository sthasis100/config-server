# config-server

Externalized configuration for a **Spring Cloud Config Server**, from my 2022 Spring Boot microservices practice.

`application.yml` holds the shared **Netflix Eureka** service-discovery client settings that each microservice picks up at startup: register with Eureka, fetch the registry, and point at the Eureka server on `localhost:8761`.

![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Config%20%7C%20Eureka-6DB33F?logo=spring&logoColor=white)
