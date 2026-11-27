# CHUKWU CHIJIOKE PETER
**Senior Full-Stack Software Engineer** · Go · NestJS · Next.js · React Native · Distributed Systems

Abuja, Nigeria · +234 916 577 9804 · [chukwu.chijioke.peter@gmail.com](mailto:chukwu.chijioke.peter@gmail.com)  
[GitHub](https://github.com/peterchijioke) · [LinkedIn](https://linkedin.com/in/chijioke-peter/) · [npm](https://www.npmjs.com/~peterchijioke)

---

## Professional Summary

Senior Full-Stack Software Engineer with **7+ years of experience** architecting and shipping scalable web, mobile, and distributed backend systems using **Go, NestJS, Node.js, Next.js, React, and React Native**. Proven track record delivering end-to-end production platforms and open-source financial infrastructure across **food delivery, transport, fintech, e-commerce, and marketplaces**—specializing in event-driven microservices, real-time dispatch and WebSocket systems, multi-rail payout engines, double-entry accounting, and cloud CI/CD deployments.

---

## Technical Skills

| Category | Technologies |
| :--- | :--- |
| **Languages** | Go, TypeScript, JavaScript (ES6+) |
| **Backend & Distributed Systems** | Go, NestJS, Node.js, Gin, GORM, NATS, REST APIs, WebSockets, Socket.IO, Microservices, Event-Driven Systems, JWT |
| **Frontend & Mobile** | Next.js, React, React Native, TailwindCSS, HTML5, CSS3 |
| **Databases & Geo** | PostgreSQL, PostGIS, Redis (GEO & Caching), MongoDB, Firebase |
| **DevOps & Cloud** | AWS (EC2, ECR, RDS), Docker, Docker Compose, Jenkins, GitHub Actions, CI/CD, Caddy, Nginx |
| **Payments, Compliance & Messaging** | Stripe, Stripe Connect, Flutterwave, Korapay, Avalara Track1099, OneSignal, Twilio, Termii, Sendchamp, Africa's Talking, Meta WhatsApp, Webhooks |
| **Testing & Tools** | Jest, Cypress, Unit & Integration Testing, Git, Algolia, Figma, SEO |

---

## Professional Experience

### Senior Software Engineer — WakaEat
*Jun 2026 – Present · Remote*  
*Stack: NestJS, Node.js, TypeScript, NATS, PostgreSQL (PostGIS), Redis, Socket.IO, Stripe, Flutterwave, OneSignal, Docker, Jenkins, AWS (EC2, ECR, RDS), Caddy*

- Engineered and maintained an **8-service event-driven microservices platform** (API Gateway, Orders, Delivery, Payments, Restaurants, Users, Notifications, Trainings) communicating over **NATS** for a multi-region food delivery ecosystem.
- Built and optimized a **real-time courier dispatch engine** using **Redis GEO** progressive proximity rings with **PostGIS** spatial fallback, live trip distance/duration calculations, and automated courier offer cascades.
- Implemented **multi-currency payment, tax (VAT), and payout workflows** integrating **Stripe** and **Flutterwave**, including vendor settlements, courier cashouts, ledger accounting, and webhook processing.
- Delivered low-latency **real-time order tracking, in-app chat, and multi-app push notifications** via **Socket.IO** and **OneSignal** across customer, courier, and restaurant apps.
- Managed **multi-environment CI/CD pipelines** (`develop`, `sandbox`, `production`) using **Jenkins, Docker, Amazon ECR, AWS EC2, and Caddy**, migrating ECR auth to EC2 IAM instance roles for secure automated releases.

### Senior Software Engineer — Amabills Technologies
*Feb 2024 – Oct 2026 · Abuja, Nigeria (Hybrid)*  
*Stack: Go, Node.js, Next.js, React Native*

- Architected and built **Lodapoint**, a multi-modal transport platform supporting ride-hailing, truck logistics, and tricycle services.
- Developed the **React Native** mobile app for ride booking, live driver tracking, and trip management.
- Built the **Next.js** operations dashboard for fleet management, driver oversight, and real-time trip monitoring.
- Designed high-concurrency REST APIs and WebSocket services for real-time location streaming, ride matching, and state synchronization.

### Full-Stack Software Engineer — JoinQ
*Feb 2022 – Jan 2024 · Remote*  
*Stack: Go, Next.js, React Native, Stripe*

- Architected **JoinQ**, a digital queue management platform enabling customers to discover businesses and join service queues remotely.
- Built the **React Native** business app for queue operations and payment configuration, alongside the **Next.js** customer web platform with live queue position tracking.
- Designed **Go** backend services powering queue workflows, business accounts, and event-driven state synchronization across web and mobile clients.
- Integrated **Stripe** for paid priority queue access and implemented **Stripe Connect** onboarding for merchant payouts.

### Frontend Developer — AFTJ Technologies
*Feb 2021 – Jan 2022 · Remote (USA)*  
*Stack: Next.js, React, Go*

- Built the **Oneautomech** marketplace connecting vehicle owners with mechanics, implementing service listings, booking workflows, and real-time job tracking.
- Integrated frontend applications with **Go** backend APIs.
- Contributed to **Foodslop**, a food delivery platform, delivering restaurant discovery, order management, and delivery tracking features.

### Software Engineer — Xerde Limited
*Feb 2020 – Jan 2021 · Lagos, Nigeria*  
*Stack: Node.js, React Native*

- Built core features for the **NPF Microfinance** mobile app, including account management and transaction history.
- Developed the **Veritasi** real estate mobile platform with property search and listing management.
- Maintained production stability through peer code reviews and automated testing.

---

## Open Source & Published Packages

- **[@peterchijioke/omni-payout](https://www.npmjs.com/package/@peterchijioke/omni-payout)** — Unified multi-rail marketplace payout and transfer engine bridging **Stripe Connect** (US/Europe) and **Flutterwave / NIP** bank transfers & Mobile Money (Africa).
- **[@peterchijioke/marketplace-w9-compliance](https://www.npmjs.com/package/@peterchijioke/marketplace-w9-compliance)** — Turnkey **IRS Form W-9** collection, **AES-256-GCM** TIN encryption, **Avalara Track1099** integration, and payout compliance guards for marketplaces.
- **[@peterchijioke/marketplace-ledger-engine](https://www.npmjs.com/package/@peterchijioke/marketplace-ledger-engine)** — Fault-tolerant **double-entry accounting** and multi-split fund distribution engine for marketplaces, platforms, and fintechs.
- **[afro-relay](https://www.npmjs.com/package/afro-relay)** — Zero-dependency multi-provider **SMS & OTP failover router** with telco-aware circuit breaking for African messaging APIs (**Termii, Sendchamp, Africa's Talking, Twilio, Meta WhatsApp**).

---

## Selected Freelance Projects

### Payment Processing Service — Backend Engineer
*2023 · Remote · Stack: Go, PostgreSQL, Docker, Webhooks*

- Built a multi-currency payment processing service in **Go** with idempotent APIs to prevent duplicate charges.
- Designed a **double-entry ledger** and account balance system with fund locking for safe concurrent transactions.
- Implemented secure webhook delivery and ingestion using **HMAC signature verification**.

### Patricia E-commerce Platform — Backend Engineer
*2023 · Remote · Stack: Go, Gin, PostgreSQL, GORM, Docker, Nginx, JWT, Korapay*

- Engineered a production e-commerce backend using **clean architecture** (handlers, services, repositories, domain models) supporting product variants, multi-image catalogs, and order management.
- Integrated **Korapay** with webhook-based transaction verification, plus JWT auth, API key security, rate limiting, and monitoring middleware.
- Containerized with **Docker** and deployed behind an **Nginx** reverse proxy with SSL.

---

## Education & Certifications

- **B.Sc. Computer Science** — Chukwuemeka Odumegwu Ojukwu University *(2019)*
- **OND Computer Engineering** — Covenant Polytechnic Owerrinta *(2015)*
- **Certifications:** Google Mobile Front-End Engineer · Succeeding in Web Development: Full Stack
