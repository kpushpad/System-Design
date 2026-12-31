# Architectural Styles

> Sources: `All_Patterns_list.md`, `Training.md`, `Mirco_service_Architecture.md`, `Tagged_Document_#2.md`, `Topic_vise_System_design.md`, `Archimate.md`

## 1. Overview
| Style | One-liner | Good for | Watch out |
|---|---|---|---|
| **Monolith** | One deployable unit | Small app/team, low funding, easy debugging | Grows complex; hard to change; one tech stack; scales as a whole |
| **Modular monolith** | One deployable, strict internal modules | Most new products: modularity without distribution cost | Needs discipline to keep module boundaries |
| **Headless** | Separate front end from back end via APIs | Multiple clients (web, mobile) | API versioning |
| **Layered (n-tier)** | Presentation → application → data | Separation of concerns | Layers can become pass-through |
| **Clean / Hexagonal** | Business rules at the core, frameworks at the edge | Testable, framework-independent domain | More abstractions |
| **Microservices** | Independently deployable services per business capability | Large orgs, independent scaling and release | Distributed-systems complexity (see `02_Microservices`) |
| **Event-driven (EDA)** | Components react to events via a bus | Decoupling, real-time, high-volume streams | Eventual consistency, debugging, ordering |
| **Serverless** | Functions/containers managed by the cloud | Spiky, event-driven, low-ops workloads | Cold starts, vendor lock-in, time limits |
| **Client-server** | Clients request, servers respond | Classic web | Server becomes bottleneck |

## 2. Clean Architecture
- Concentric circles. **Entities** (business objects and rules) at the core, independent of frameworks; portable and testable.
- Two kinds of element: **policies** (business rules) and **details** (implementation: DB, UI, frameworks).
- Inner layers hold business rules with no third-party dependencies. Dependencies point inward (the **Dependency Rule**).
- Links: [TechTarget](https://www.techtarget.com/whatis/definition/clean-architecture) · [Video](https://www.youtube.com/watch?v=1OLSE6tX71Y)

## 3. Event-driven architecture
- Real-world examples: JavaScript event loop, Java Swing listeners, Kafka-based systems.
- Async decoupled communication, event bus, stream processing, real-time processing of high-volume events.
- Link: [EDA with real-world examples](https://insights.daffodilsw.com/blog/event-driven-architecture-explained-with-real-world-examples)

## 4. Links
- [Top 7 architectural patterns](https://www.linkedin.com/posts/rocky-bhatia-a4801010_exploring-the-top-7-architectural-patterns-activity-7119287879603793921-bxGQ/)
- EDA: https://lnkd.in/dp8CPvey · Client-server: https://lnkd.in/dAARQYzq · Serverless: https://lnkd.in/gQNAXKkb · Microservices: https://lnkd.in/gFXUrz_T

## 5. Enterprise architecture modelling: ArchiMate
- [Open Group publications](https://publications.opengroup.org/) · [ArchiMate 3 spec](http://pubs.opengroup.org/architecture/archimate3-doc/) · [Archi tool](https://www.archimatetool.com/)
- [Video playlist](https://www.youtube.com/watch?v=VUueYouY8ic&list=PLslJT0QwC5DicJx9gqRdfvMMvLMHgk8H2&index=7)
- [Domain objects (ch. 12)](https://pubs.opengroup.org/architecture/archimate3-doc/chap12.html#_Toc10045441)
- [Combining ArchiMate with UML/SysML/ERD](https://bizzdesign.com/blog/combining-archimate-3-0-with-other-standards-uml-sysml-erd/)
- [Full viewpoints guide](https://www.visual-paradigm.com/guide/archimate/full-archimate-viewpoints-guide/)
- [Application layer concepts](http://blog.goodelearning.com/subject-areas/archimate/application-layer-structural-concepts-relationships-learning-archimate-2-0-part-12/)

