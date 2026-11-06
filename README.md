# Hola, soy Rodrigo 👋

**Backend Engineer** con foco en cloud engineering. Diseño, construyo y opero APIs REST y microservicios, y los llevo a producción en AWS con Kubernetes, Terraform y CI/CD.

📍 Formosa, Argentina · Remoto LATAM y US-East · Disponible para nuevas oportunidades

## 🔗 Enlaces

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigoamarilla)
[![Portfolio](https://img.shields.io/badge/Portfolio-%230a0a0a.svg?logo=astro&logoColor=white)](https://rodrigoamarilla.tech)
[![CV (ES)](https://img.shields.io/badge/CV-Español-%23fdff00.svg)](https://rodrigoamarilla.tech/cv/rodrigo-amarilla-cv-es.pdf)
[![CV (EN)](https://img.shields.io/badge/CV-English-%23fdff00.svg)](https://rodrigoamarilla.tech/cv/rodrigo-amarilla-cv-en.pdf)

## 💻 Stack

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E.svg?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-%2319A7A7.svg?style=for-the-badge&logo=flyway&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-F5A623.svg?style=for-the-badge&logo=opentelemetry&logoColor=white)

## 🚀 Proyecto destacado

### Journal API — capstone de cloud engineering

API de journaling en FastAPI y PostgreSQL, desplegada de punta a punta en AWS con Kubernetes y Terraform, con CI/CD por GitHub OIDC y observabilidad completa.

- **Infraestructura:** 79 recursos de Terraform, EC2 `t3.small` con k3s y también EKS
- **Seguridad:** credenciales en Secrets Manager acotadas a dos ARNs exactos, GitHub OIDC sin claves permanentes, CodeQL y gitleaks en el pipeline
- **Observabilidad:** ADOT y OpenTelemetry hacia X-Ray y CloudWatch, 15 series de métricas, dashboard y alarmas SNS
- **AWS Config:** 13 reglas gestionadas, 3 hallazgos reales encontrados y cerrados
- **Costo:** USD 0,00 medidos (la instancia no tenía método de pago)
- **Teardown:** desmontado por completo el 2026-11-06 — 99 recursos destruidos, con el procedimiento documentado
- **Repo:** [amarillaRodrigo/journal-starter](https://github.com/amarillaRodrigo/journal-starter) · [pipeline](https://github.com/amarillaRodrigo/journal-starter-pipeline)

## 💼 Experiencia

**Backend Engineer — NÓRDICO** (2026-07 → 2026-10). Backend B2B para una empresa de distribución de hielo, en un monorepo de microservicios con un equipo de tres desarrolladores.

Microservicio de autenticación en Java 25 y Spring Boot 3.5: login unificado con JWT HS256, rotación de refresh token, BCrypt cost 12, OAuth2 resource server, rate limiting y control de acceso por cinco roles. Modelo relacional en PostgreSQL 15 con migraciones versionadas en Flyway. APIs de pedidos, equipos, comodatos, visitas con evidencia fotográfica y agendas. OpenAPI 3.1, WebSocket, evidencia fotográfica con el AWS SDK v2 sobre S3. TDD estricto con JUnit 5, Mockito y `@WebMvcTest`. Spec-Driven Development con OpenSpec. Docker multi-stage, desplegado en producción.

## 📌 Otros proyectos

- **[PostulaDo](https://github.com/amarillaRodrigo/PostulaDo)** — API de postulaciones con análisis estructurado de ofertas. NestJS, Prisma, BullMQ/Redis y SGLang con salida validada contra esquema.
- **[Task Tracker](https://github.com/amarillaRodrigo/task_tracker)** — Monorepo pnpm con API Fastify, web Next.js y CLI compartiendo tipos. [Demo en vivo](https://task-tracker-web-two.vercel.app).
- **[Multi-Container App](https://github.com/amarillaRodrigo/multicontainer_todo)** — API REST containerizada con Terraform, Ansible, Nginx y pipeline de GitHub Actions.

## 🎓 Formación

- **Licenciatura en Ciencia de Datos** — Universidad del Gran Rosario (en curso, 2026 →)
- **Técnico Superior en Desarrollo de Software Multiplataforma** — Instituto Politécnico Formosa (2022-2025), promedio 8.60 y 9.66 en Prácticas Profesionales
- **AWS Certified Developer – Associate** — en curso
