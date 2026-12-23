<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero/hero-light.svg">
  <img src="./assets/hero/hero-light.svg" alt="Shafny Hadhy, Software Engineer. Building software. Connecting systems. Full-stack engineering, backend and software delivery.">
</picture>

[Portfolio](https://www.shafnyhadhy.me/) · [LinkedIn](https://www.linkedin.com/in/shafnyhadhy) · [Email](mailto:shafnyhadhy@gmail.com)

## About me

I'm a software engineer and a final-year BSc (Hons) Information Technology undergraduate specializing in Software Engineering at SLIIT. I like following a request beyond the interface: who can make it, which records it changes, and how to tell whether the next release still handles it correctly.

## Engineering focus

- **Backend engineering** · Designing REST endpoints and enforcing access rules with Node.js, NestJS and Laravel.
- **Data & performance** · Modelling relationships in PostgreSQL and MySQL, indexing search queries and deciding when to invalidate Redis entries.
- **Full-stack development** · Connecting responsive React and Next.js interfaces to application data with TypeScript.
- **Infrastructure & delivery** · Packaging services with Docker and using GitHub Actions to validate changes before deployment to Oracle Cloud Infrastructure.
- **AI & automation** · Extracting document fields with OCR and AI APIs, reviewing the results and automating repeatable workflows with n8n.
- **Software quality** · Tracing production issues, reviewing fixes in Git and exercising user journeys with Playwright in CI.

## Featured engineering projects

### Job Board SaaS

![The listing API reads cached results from Redis and queries PostgreSQL on a miss.](assets/projects/jobboard.svg)

Employers publish listings and jobseekers search and apply through a role-aware Express REST API. PostgreSQL handles full-text search and enforces one application per person per job. Redis caches listing queries and rate-limits submissions. The release workflow checks that the commit passing CI is still current on `main` before packaging it for Oracle Cloud.

[Source](https://github.com/ShafnyHadhy/jobboard-api) · [Case study](https://www.shafnyhadhy.me/projects/job-board) · [Live frontend](https://jobboard-api-navy.vercel.app/)

### Portfolio V2

![Conceptual navigation from architectural layers to the System Explorer and Engineering Lab.](assets/projects/portfolio.svg)

A Next.js and TypeScript portfolio that lets visitors inspect application layers in the System Explorer and change inputs in browser-based simulations. The responsive interface supports reduced motion. Vitest checks the underlying logic and Playwright exercises the built site in CI.

[Source](https://github.com/ShafnyHadhy/shafny-hadhy-portfolio) · [Explore the portfolio](https://www.shafnyhadhy.me/)

### CareBridge

![An Express gateway routes requests to the appointment and telemedicine services.](assets/projects/carebridge.svg)

Our team connected a React client to independent Express services through an API gateway, with MongoDB and Docker Compose. I developed the telemedicine service and most of the appointment service. A teammate also contributed to the appointment controller.

[Source](https://github.com/ShafnyHadhy/health_care_appointment-microservices) · [Case study](https://www.shafnyhadhy.me/projects/carebridge)

### Booking Platform API

![A guarded request reaches the bookings module, which uses Prisma to access PostgreSQL.](assets/projects/booking.svg)

A modular NestJS REST API separates authentication, services and bookings. The booking service checks that a service is active, rejects past dates and looks for an occupied slot before writing a reservation through Prisma to PostgreSQL.

[Source](https://github.com/ShafnyHadhy/booking-platform-nestjs)

## Engineering Lab

These static previews link to interactive simulations. Change an input in each workspace and follow the resulting trace.

### API Explorer

![Preview of an HTTP request passing validation and returning a JSON response.](assets/lab/api-explorer.svg)

Send the same request under different identities. Inspect how authentication, permissions and input validation change the HTTP status and JSON body.

[Open the API Explorer](https://www.shafnyhadhy.me/lab/api-explorer)

### Redis Caching Simulator

![Preview of the API communicating separately with Redis and the database.](assets/lab/redis-simulator.svg)

Read a record twice to compare a cache miss with a hit. Advance virtual time to expire its TTL, or invalidate the key and watch the next read return to the database.

[Open the caching simulator](https://www.shafnyhadhy.me/lab/caching-simulator)

### CI/CD Pipeline Simulator

![Preview of commit verification, packaging and deployment gates.](assets/lab/pipeline-simulator.svg)

Follow a simulated Job Board release from CI through deployment eligibility and commit verification. Inspect when the pipeline can package a release, establish a secure connection and deploy.

[Open the pipeline simulator](https://www.shafnyhadhy.me/lab/pipeline-simulator)

## Currently exploring

I'm studying service boundaries, reliable releases and database query performance. For my final-year research at SLIIT, our topic is *An Uncertainty-Aware, Multilingual and Multimodal Civic Issue Reporting and Triage System for Local Authorities in Sri Lanka*. My part asks how the reliability of evidence should influence the priority of a reported issue when information is uncertain.

[Browse my repositories](https://github.com/ShafnyHadhy?tab=repositories) or [get in touch](mailto:shafnyhadhy@gmail.com) to talk about the work.
