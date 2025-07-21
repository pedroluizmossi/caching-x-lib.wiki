# Welcome to the Caching-X Library Wiki

Welcome to the official documentation for the **Caching-X Library**. This Wiki serves as the comprehensive guide for developers looking to leverage high-performance, resilient, and secure caching in their Java and Spring Boot applications.

Our goal is to provide a powerful caching solution that is simple to use and robust enough for the most demanding production environments.

### Core Philosophy

Caching-X is built on four fundamental principles:

-   **⚡ Performance**: Achieve sub-millisecond response times with an intelligent multi-level architecture.
-   **🛡️ Resilience**: Keep your application stable with built-in circuit breakers and graceful degradation.
-   **🧩 Simplicity**: Abstract away complexity with a clean, developer-friendly API and powerful declarative annotations (`@CacheX`).
-   **🔒 Security**: Protect your application with a secure-by-default design that prevents common vulnerabilities like RCE via deserialization.

### Where to Start

-   **New to Caching-X?** Start with our [**Getting Started**](./1.1-Installation) guide. It will walk you through setting up a fully functional cache in under 15 minutes.
-   **Looking for how-to guides?** Check out the [**Usage Guides & Patterns**](./2.1-Declarative-Caching-(@CacheX)).
-   **Need to configure something specific?** Head over to the [**Configuration Reference**](./3.1-Global-&-Async-Configuration).

### Full Table of Contents

#### 1. Getting Started
*   [1.1 Installation](./1.1-Installation)
*   [1.2 Core Concepts Explained](./1.2-Core-Concepts-Explained)
*   [1.3 Your First Caching Application](./1.3-Your-First-Caching-Application)

#### 2. Usage Guides & Patterns
*   [2.1 Declarative Caching (@CacheX)](./2.1-Declarative-Caching-(@CacheX))
*   [2.2 Programmatic Caching (CacheService)](./2.2-Programmatic-Caching-(CacheService))
*   [2.3 Common Caching Patterns](./2.3-Common-Caching-Patterns)

#### 3. Configuration Reference
*   [3.1 Global & Async Configuration](./3.1-Global-&-Async-Configuration)
*   [3.2 L1 Cache (Caffeine)](./3.2-L1-Cache-(Caffeine))
*   [3.3 L2 Cache (Redis)](./3.3-L2-Cache-(Redis))
*   [3.4 Complete application.yml Example](./3.4-Complete-application.yml-Example)

#### 4. Advanced Topics
*   [4.1 Resilience with Circuit Breaker](./4.1-Resilience-with-Circuit-Breaker)
*   [4.2 Observability & Metrics](./4.2-Observability-&-Metrics)
*   [4.3 Security: Preventing Deserialization Attacks](./4.3-Security:-Preventing-Deserialization-Attacks)

#### 5. Architecture & Internals
*   [5.1 Design Principles](./5.1-Design-Principles)
*   [5.2 Extending the Library](./5.2-Extending-the-Library)

#### 6. Troubleshooting & FAQ
*   [Troubleshooting & FAQ](./6-Troubleshooting-&-FAQ)
