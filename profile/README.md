# HM

🧩 **Software Engineering Organization**

HM is an independent software engineering organization focused on designing maintainable systems, reusable components, and production-oriented software.

It is the primary engineering portfolio of **Holmes Mojica**, bringing together reusable libraries, distributed contracts, provider implementations, engineering standards, and real-world applications.

> **Designing systems, not just applications.**

---

## 🏗️ Engineering Approach

HM projects are built around a consistent set of engineering principles:

* Clear architectural and responsibility boundaries
* Reusable components with focused public APIs
* Clean, maintainable design
* Automated testing and quality validation
* CI/CD and reproducible delivery
* Explicit versioning and release processes
* Developer experience and documentation as part of the product

---

## 📦 HM Logging Ecosystem

HM Logging is a modular structured-logging ecosystem designed to support both local and distributed logging scenarios without coupling the core domain to transports or destinations.

### [`hm-logging`](https://github.com/holmesmojica-dev/hm-logging)

Reusable .NET logging Core providing the local logging model, structured entries, contextual scopes, normalization, filtering, tracing integration, and the provider abstraction.

**Package:** `HDev.Hm.Logging.Core`

### [`hm-logging-contracts`](https://github.com/holmesmojica-dev/hm-logging-contracts)

Technology-independent protobuf/gRPC boundary for distributed logging, including explicit Logging Flows and remote scope semantics while preserving cross-language interoperability.

**Package:** `HDev.Hm.Logging.Contracts`

### [`hm-logging-providers`](https://github.com/holmesmojica-dev/hm-logging-providers)

Destination providers for HM Logging. Providers consume the Core abstraction while remaining independent from Contracts and the future centralized Service.

Currently available:

* **Console** — structured Text/JSON console logging
* **Files** — structured file logging with rotation, retention, storage limits, source partitioning, and concurrency control

**Packages:**  
`HDev.Hm.Logging.Providers.Console`  
`HDev.Hm.Logging.Providers.Files`

Further providers evolve independently as their architecture is defined and validated.

---

## 🌐 Real-World Projects

### [`ancestral-landing`](https://github.com/holmesmojica-dev/ancestral-landing)

Production-ready React and TypeScript landing page developed with reusable frontend structure, automated quality validation, CI/CD, accessibility improvements, and performance optimization.

The wider Ancestral project has also served as a real consumer of published HM components, providing practical validation beyond isolated library development.

---

## 🛡️ Engineering Quality & Delivery

HM treats quality and delivery as part of software architecture rather than as final-stage checks.

Across the ecosystem, projects apply practices such as:

* Automated unit and behavioral testing
* Sonar quality gates and coverage analysis
* Dependency and package security validation
* GitHub Actions CI/CD
* Protected integration and release branches
* Tag-driven semantic versioning
* Reproducible package builds
* NuGet Trusted Publishing
* Artifact provenance and release validation
* Consumer-focused README and API documentation

The goal is not maximum process for its own sake, but repeatable engineering that keeps projects understandable, testable, releasable, and maintainable.

---

## 🛠 Technology Focus

### Backend & Distributed Systems

![.NET](https://img.shields.io/badge/.NET-512BD4?logo=.net&logoColor=white&style=flat)
![C#](https://img.shields.io/badge/C%23-239120?logo=c-sharp&logoColor=white&style=flat)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=.net&logoColor=white&style=flat)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?logo=grpc&logoColor=white&style=flat)

### Frontend

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=flat)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white&style=flat)

### Architecture, Quality & Delivery

![Microservices](https://img.shields.io/badge/Microservices-Architecture-blue?style=flat)
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-Design-success?style=flat)
![SOLID](https://img.shields.io/badge/SOLID-Principles-orange?style=flat)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white&style=flat)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F3702A?logo=sonarcloud&logoColor=white&style=flat)

---

## 🔗 Holmes Mojica

HM is maintained by **Holmes Mojica**, Senior Software Developer focused on .NET, software architecture, backend engineering, distributed systems, frontend development, and engineering quality.

* [Personal GitHub](https://github.com/holmesmojica)
* [LinkedIn](https://www.linkedin.com/in/holmes-dennys-mojica-montero)

---

## ⚡ Philosophy

> Designing systems, not just applications.
