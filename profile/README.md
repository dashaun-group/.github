<p align="center">
  <a href="https://dashaun.group">
    <img src="https://raw.githubusercontent.com/dashaun-group/.github/main/profile/banner.svg" alt="dashaun-group: eight Spring Boot microservices on Java 8, Spring Boot 2.7.0 and Spring Cloud 2021.0.3, upgraded live with Spring Application Advisor" width="100%">
  </a>
</p>

<p align="center">
  <img alt="Java 8" src="https://img.shields.io/badge/Java-8-b07219?logo=openjdk&logoColor=white">
  <img alt="Spring Boot 2.7.0" src="https://img.shields.io/badge/Spring%20Boot-2.7.0-6db33f?logo=springboot&logoColor=white">
  <img alt="Spring Cloud 2021.0.3" src="https://img.shields.io/badge/Spring%20Cloud-2021.0.3-6db33f?logo=spring&logoColor=white">
  <img alt="Cloud Foundry" src="https://img.shields.io/badge/Runs%20on-Cloud%20Foundry-0c9ed5?logo=cloudfoundry&logoColor=white">
  <a href="https://enterprise.spring.io/spring-application-advisor"><img alt="Upgraded with Spring Application Advisor" src="https://img.shields.io/badge/Upgraded%20with-Spring%20Application%20Advisor-1f2937?logo=spring&logoColor=6db33f"></a>
  <a href="https://dashaun.group"><img alt="Landing page" src="https://img.shields.io/badge/Visit-DaShaun%20Group%20Insurance-6db33f"></a>
  <a href="https://dashaun.com"><img alt="dashaun.com" src="https://img.shields.io/badge/dashaun.com-blog%20%26%20talks-111827"></a>
</p>

# Upgrading Spring Boot 2.7 microservices to current Java and Spring, live

**dashaun-group** is a working Spring Cloud microservices platform for a fictional insurance company. Every application is pinned to **Java 8, Spring Boot 2.7.0, and Spring Cloud 2021.0.3**, a stack that is well past the end of open source support and that most enterprise portfolios still run somewhere. It is the source project for my [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) upgrade demos at customer sessions, conferences, and workshops.

The platform is small enough to explain in five minutes and realistic enough to be worth upgrading: a Spring Cloud Gateway, a Netflix Eureka registry, and six domain services that register, get discovered, and get routed to by name. A live dashboard on the gateway shows the Spring Boot version, Java version, startup time, and memory use of the gateway and every service, so when a service is upgraded and redeployed, the audience watches the change happen.

The fictional insurer has its own front door at **[dashaun.group](https://dashaun.group)**: a map of the services, a year in the life of a sample member, and a System Status button that appears whenever the platform is running.

## Contents

- [The platform at a glance](#the-platform-at-a-glance)
- [Architecture](#architecture)
- [How a request flows](#how-a-request-flows)
- [The business story](#the-business-story)
- [The upgrade demo](#the-upgrade-demo)
- [Repositories](#repositories)
- [Run it locally](#run-it-locally)
- [Deploy it to Cloud Foundry](#deploy-it-to-cloud-foundry)
- [Security and supply chain](#security-and-supply-chain)
- [About](#about)

## The platform at a glance

| | |
| :--- | :--- |
| **Applications** | 8 Spring Boot apps: 1 gateway, 1 registry, 6 domain services |
| **Language and runtime** | Java 8 (`java.version` 1.8), Cloud Foundry Java buildpack with a JRE 8 |
| **Framework** | Spring Boot 2.7.0, Spring Cloud 2021.0.3 |
| **Edge** | Spring Cloud Gateway (reactive, WebFlux) with load-balanced `lb://` routes |
| **Discovery** | Spring Cloud Netflix Eureka server and clients |
| **Observability** | Spring Boot Actuator `/actuator/health`, custom `/actuator/info`, and `/actuator/metrics` on the internal domain services |
| **Build** | Maven wrapper, one repository per application |
| **Platform** | Cloud Foundry: one public route for the gateway, `apps.internal` routes for the rest |
| **Supply chain** | CodeQL, OpenSSF Scorecard, Snyk, and a security policy in every repository |

## Architecture

The gateway is the only application with a public route. Every other application lives on Cloud Foundry's internal `apps.internal` domain and is reached through container-to-container networking. Services register with Eureka on startup, and the gateway resolves `lb://service-name` routes against the registry, so nothing is wired together by hostname.

```mermaid
flowchart LR
    user(["Browser, curl, or audience"])

    subgraph cf["Cloud Foundry"]
        direction LR
        subgraph public["Public route"]
            gw["<b>api-gateway</b><br/>Spring Cloud Gateway<br/>+ live dashboard at /"]
        end

        subgraph internal["Internal routes: *.apps.internal"]
            direction TB
            eureka[("<b>eureka-server</b><br/>service registry")]
            customer["<b>customer-service</b><br/>/api/customers"]
            quote["<b>quote-service</b><br/>/api/quotes"]
            underwriting["<b>underwriting-service</b><br/>/api/underwriting"]
            policy["<b>policy-service</b><br/>/api/policies"]
            claims["<b>claims-service</b><br/>/api/claims"]
            payment["<b>payment-service</b><br/>/api/payments"]
        end
    end

    user -->|HTTPS| gw
    gw -->|"lb:// routes"| customer & quote & underwriting & policy & claims & payment
    gw -.->|discover| eureka
    customer & quote & underwriting & policy & claims & payment -.->|register| eureka

    classDef edge fill:#14361f,stroke:#6db33f,color:#ecfdf5
    classDef registry fill:#1f2937,stroke:#9ca3af,color:#f9fafb
    classDef svc fill:#111827,stroke:#6db33f,color:#e5e7eb
    class gw edge
    class eureka registry
    class customer,quote,underwriting,policy,claims,payment svc
    style cf fill:transparent,stroke:#6b7280,stroke-dasharray:4 4
    style public fill:transparent,stroke:#6db33f
    style internal fill:transparent,stroke:#4b5563
```

## How a request flows

A request for a quote shows every moving part. The gateway matches the path, asks Eureka where `quote-service` is running, and forwards the call over the internal network.

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant G as api-gateway
    participant E as eureka-server
    participant Q as quote-service

    Q->>E: Register quote-service (on startup)
    U->>G: GET /api/quotes/Q-2026-0117
    G->>G: Match route Path=/api/quotes/**
    G->>E: Resolve lb://quote-service
    E-->>G: quote-service.apps.internal:8080
    G->>Q: GET /api/quotes/Q-2026-0117
    Q-->>G: 200 quote JSON, status APPROVED
    G-->>U: 200 JSON
```

The dashboard at `GET /` uses the same path in a loop: for each service listed in `gateway.services`, the gateway calls `lb://<service>/actuator/info` along with `/actuator/metrics/application.ready.time` and `/actuator/metrics/jvm.memory.used` through a load-balanced `WebClient`, adds a row for itself read in-process from `InfoEndpoint` and `MeterRegistry`, and renders the results in a table that refreshes every 10 seconds.

## The business story

The services do not call each other and there is no database. Each one returns static JSON so the demo stays fast and predictable. The sample data is consistent across all six services, though, so walking the API tells one customer's story from first quote to first claim.

```mermaid
flowchart LR
    c["<b>Customer</b><br/>C-1001 Dana Rivera<br/>member since 2016"]
    q["<b>Quote</b><br/>Q-2026-0117<br/>AUTO-PLUS, $184.50/mo"]
    u["<b>Underwriting</b><br/>risk score 0.18<br/>PREFERRED, ACCEPT"]
    p["<b>Policy</b><br/>PL-40012<br/>ACTIVE for 2026"]
    pay["<b>Payments</b><br/>$184.50 monthly<br/>autopay on"]
    cl["<b>Claim</b><br/>CL-90021<br/>IN_REVIEW"]

    c --> q --> u --> p --> pay
    p --> cl

    classDef step fill:#111827,stroke:#6db33f,color:#e5e7eb
    class c,q,u,p,pay,cl step
```

| Step | Service | Try it through the gateway |
| :--- | :--- | :--- |
| A member signs up | [customer-service](https://github.com/dashaun-group/customer-service) | `GET /api/customers/C-1001` |
| They ask for a price | [quote-service](https://github.com/dashaun-group/quote-service) | `GET /api/quotes/Q-2026-0117` |
| The risk is assessed | [underwriting-service](https://github.com/dashaun-group/underwriting-service) | `GET /api/underwriting/risk/C-1001` |
| A policy is issued | [policy-service](https://github.com/dashaun-group/policy-service) | `GET /api/policies/PL-40012` |
| Premiums are billed | [payment-service](https://github.com/dashaun-group/payment-service) | `GET /api/payments/next` |
| A claim is filed | [claims-service](https://github.com/dashaun-group/claims-service) | `GET /api/claims/CL-90021` |

## The upgrade demo

This organization holds the untouched baseline. Each demo starts from a fresh copy of these repositories, so the baseline never changes and the demo can be reset in a single step. From there, [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) does the upgrade work that usually takes a team weeks per application.

```mermaid
flowchart TB
    base["<b>dashaun-group</b><br/>baseline repositories<br/>Java 8 · Boot 2.7.0 · Cloud 2021.0.3"]
    copy["Fresh copy for the demo"]
    bc["advisor build-config get<br/>read the build and dependency graph"]
    plan["advisor upgrade-plan get<br/>ordered, step-by-step upgrade plan"]
    apply["advisor upgrade-plan apply<br/>OpenRewrite recipes change<br/>the pom, Java version, and source"]
    verify["Build, test, and scan"]
    push["cf push"]
    dash["Gateway dashboard shows the new<br/>Spring Boot version, Java version,<br/>startup time, and memory use"]

    base --> copy --> bc --> plan --> apply --> verify --> push --> dash
    dash -.->|"next step of the plan"| plan

    classDef start fill:#1f2937,stroke:#9ca3af,color:#f9fafb
    classDef advisor fill:#14361f,stroke:#6db33f,color:#ecfdf5
    classDef finish fill:#111827,stroke:#6db33f,color:#e5e7eb
    class base,copy start
    class bc,plan,apply advisor
    class verify,push,dash finish
```

What the audience sees:

1. **Before.** The dashboard at the gateway lists the gateway and six domain services, all `UP`, all on Spring Boot 2.7.0 and Java 1.8, alongside their baseline startup times and JVM memory use.
2. **The plan.** Advisor reads the build and produces an ordered plan across Spring Boot, Spring Cloud, and the Java baseline, including the jumps that require source changes.
3. **The change.** Advisor applies the plan as code changes that a developer can review in a pull request.
4. **After.** Each service is redeployed. Within 10 seconds the dashboard shows the new Spring Boot and Java versions, updated startup time and memory use, and a fresh "started at" time, while the gateway keeps routing traffic.

Because there are eight separate repositories, the demo also shows the portfolio view: the same plan repeated across many applications, which is where automated upgrades save the most time.

## Repositories

| Repository | Role | Route on Cloud Foundry | Endpoints |
| :--- | :--- | :--- | :--- |
| [api-gateway](https://github.com/dashaun-group/api-gateway) | Spring Cloud Gateway front door and live version dashboard | public | `/`, `/api/**` |
| [eureka-server](https://github.com/dashaun-group/eureka-server) | Netflix Eureka service registry and dashboard | internal | `/`, `/eureka/**` |
| [customer-service](https://github.com/dashaun-group/customer-service) | Customer and member profiles | internal | `/api/customers`, `/api/customers/{id}` |
| [quote-service](https://github.com/dashaun-group/quote-service) | Insurance quotes | internal | `/api/quotes`, `/api/quotes/{id}` |
| [underwriting-service](https://github.com/dashaun-group/underwriting-service) | Risk assessment and underwriting rules | internal | `/api/underwriting/rules`, `/api/underwriting/risk/{customerId}` |
| [policy-service](https://github.com/dashaun-group/policy-service) | Policy administration | internal | `/api/policies`, `/api/policies/{number}` |
| [payment-service](https://github.com/dashaun-group/payment-service) | Premium billing and payments | internal | `/api/payments/next`, `/api/payments/history` |
| [claims-service](https://github.com/dashaun-group/claims-service) | Claims intake and tracking | internal | `/api/claims`, `/api/claims/{id}` |

Every application exposes `/actuator/health` and `/actuator/info`, and the six internal domain services also expose `/actuator/metrics`. The `info` endpoint reports the running Spring Boot version, Java version, vendor, VM, wall-clock start time, and uptime, while `metrics` supplies `application.ready.time` and `jvm.memory.used` (heap plus non-heap) for the dashboard. The gateway reads its own info and metrics in-process so `/actuator/metrics` stays off the public route.

The public landing page lives in [dashaun-group.github.io](https://github.com/dashaun-group/dashaun-group.github.io) and is served at [dashaun.group](https://dashaun.group).

## Run it locally

You need a JDK 8 to match the baseline (with [SDKMAN!](https://sdkman.io), run `sdk list java` and install any Java 8 build). Clone the repositories side by side, then start the registry, the services, and the gateway, each in its own terminal:

```bash
# 1. Registry on 8090
cd eureka-server && PORT=8090 ./mvnw spring-boot:run

# 2. Domain services on 8081-8086 (repeat for each, with its own port)
cd customer-service && PORT=8081 \
  EUREKA_URL=http://localhost:8090/eureka \
  EUREKA_INSTANCE_HOSTNAME=localhost \
  ./mvnw spring-boot:run

# 3. Gateway on 8080
cd api-gateway && \
  EUREKA_URL=http://localhost:8090/eureka \
  EUREKA_INSTANCE_HOSTNAME=localhost \
  ./mvnw spring-boot:run
```

Then open the dashboard at <http://localhost:8080>, the registry at <http://localhost:8090>, and try the story above with `curl http://localhost:8080/api/quotes/Q-2026-0117`.

## Deploy it to Cloud Foundry

Each repository has a `manifest.yml` that uses the Java buildpack with a JRE 8, a 1G memory limit (2G for eureka-server and api-gateway), and an HTTP health check on `/actuator/health`. Build and push each application, then allow the container-to-container traffic the platform needs:

```bash
./mvnw package && cf push                # in each repository, eureka-server first

# every client registers with Eureka
for app in api-gateway customer-service quote-service underwriting-service \
           policy-service claims-service payment-service; do
  cf add-network-policy "$app" eureka-server --port 8080 --protocol tcp
done

# the gateway calls every domain service
for svc in customer-service quote-service underwriting-service \
           policy-service claims-service payment-service; do
  cf add-network-policy api-gateway "$svc" --port 8080 --protocol tcp
done
```

The gateway manifest carries the public route. Change it to a domain in your own foundation before you push.

## Security and supply chain

Every repository runs [CodeQL](https://codeql.github.com) and [OpenSSF Scorecard](https://scorecard.dev) on GitHub Actions, reports known vulnerabilities through [Snyk](https://snyk.io), and publishes a `SECURITY.md` with private vulnerability reporting. On the baseline, those reports are expected to show findings in old dependencies. Watching the findings drop after each upgrade step is part of the demo, because it ties the upgrade to the risk conversation that customers care about.

## About

This platform is built and maintained by [DaShaun Carter](https://dashaun.com), Spring Developer Advocate at Broadcom and author of [*Pro Spring Boot 4*](https://dashaun.com/books/pro-spring-boot-4/). If you saw it at a conference or a customer session and want to go further:

- **Blog, talks, and workshops:** [dashaun.com](https://dashaun.com) and [dashaun.com/work](https://dashaun.com/work/)
- **More Spring demos:** [github.com/dashaun-tanzu](https://github.com/dashaun-tanzu) and [github.com/dashaun](https://github.com/dashaun)
- **Video:** [YouTube @dashaun](https://www.youtube.com/@dashaun), [YouTube @coffeesoftware](https://www.youtube.com/@coffeesoftware), and live on [Twitch](https://twitch.tv/javagrunt)
- **Connect:** [LinkedIn](https://www.linkedin.com/in/dashaun/), [Bluesky](https://bsky.app/profile/dashaun.com), [Mastodon](https://foojay.social/@dashaun), [X](https://x.com/dashaun/)
- **Spring Application Advisor:** [product page](https://enterprise.spring.io/spring-application-advisor) and [documentation](https://techdocs.broadcom.com/us/en/vmware-tanzu/spring/application-advisor/1-7/app-advisor/index.html)

<sub>Running on <a href="https://dashaun.cloud">dashaun.cloud</a>. The company, people, and data in these services are fictional. Spring, Spring Boot, and Spring Cloud are trademarks of Broadcom Inc. and/or its subsidiaries.</sub>
