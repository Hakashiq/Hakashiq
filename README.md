# Hak Ashiq M

**Backend and full-stack developer (Java).** I build Spring Boot services and the React apps on top of them, and I focus on the parts that break in production: concurrency, auth, caching, rate limiting.

Final-year B.Tech IT (2027). Open to Backend Developer / SDE / Full-Stack Developer roles.

[LinkedIn](https://linkedin.com/in/hak-ashiq-763699375) · [Portfolio](https://hakashiq.github.io/Portfolio/) · [LeetCode](https://leetcode.com/u/Alhaq07h/) · [thakashiq@gmail.com](mailto:thakashiq@gmail.com)

---

## The numbers (all verifiable in the repos below)

| | |
|---|---|
| REST endpoints built | **129** across 3 backends (57 + 67 + 5) |
| JPA entities modeled | **37** (22 + 12 + 3) |
| Automated tests | **74** (50 in InterviewIQ, 24 in Bidding Service) |
| Docker services orchestrated | **6** behind Nginx |
| LeetCode | **270+** problems solved |

---

## Hard problems I solved, and how

### 1. Two users booking the same item at the same time
**Project:** RentTech
**Problem:** a rental can move through 6 statuses, and two requests for overlapping dates can arrive simultaneously.
**Solution:** `PESSIMISTIC_WRITE` locking plus `@Version` optimistic locking, with date-overlap validation across the 3 states that hold inventory (`ACCEPTED`, `PAYMENT_PENDING`, `CONFIRMED`).
**Proof:** <!-- TODO: link the exact service class / test that covers double-booking -->

### 2. A JWT must stop working the moment the user logs out
**Project:** InterviewIQ
**Problem:** stateless JWTs stay valid until they expire.
**Solution:** 24h access / 7d refresh rotation, with the SHA-256 hash of the token revoked in Redis on logout, so revocation takes effect immediately.
**Proof:** <!-- TODO: link the filter / logout handler -->

### 3. Rate limiting that can't be raced
**Project:** InterviewIQ
**Problem:** check-then-increment rate limiters break under concurrent requests.
**Solution:** atomic Lua scripts in Redis enforcing limits on 10 routes.
**Proof:** <!-- TODO: link the Lua script -->

### 4. Sealed bids must stay sealed
**Project:** Bidding Service
**Problem:** two bidding models (open auction: highest wins; sealed tender: lowest wins) with different visibility rules.
**Solution:** 5 transactional rules (positive-bid checks, creator self-bid blocking, sealed-bid privacy, earliest-timestamp tie-breaking, `Clock`-based deadlines), with a `BidHistory` audit trail for sealed tenders.
**Proof:** 23 JUnit/Mockito tests covering deadline boundaries and privacy. <!-- TODO: link the test class -->

### 5. Real-time chat that is actually secured (full-stack)
**Project:** RentTech
**Problem:** renters and owners need live messaging, and a socket connection must be authenticated just like a REST call.
**Solution:** STOMP/SockJS chat with JWT-secured connections and read receipts, consumed by the React frontend.
**Proof:** <!-- TODO: link the WebSocket config / interceptor and the React chat component -->

---

## Projects

### [InterviewIQ: AI Mock Interview & Resume Intelligence Platform](https://github.com/Hakashiq/Interview-IQ) · [Live](https://interviewiq-frontend-inwa.onrender.com)
`Java` `Spring Boot` `FastAPI` `Python` `MySQL` `Redis` `React` `Docker` `Nginx`

- 3-tier platform with 5-dimension ATS resume scoring and 3-strike webcam proctoring.
- Spring Boot backend: 9 controllers, 57 endpoints, 22 JPA entities, 3-role RBAC.
- 5 Redis TTL caches (5-30 min) for repeat lookups; 7 FastAPI LLM endpoints.
- Lazy MySQL persistence across 38,352 colleges.
- 6 Docker services behind Nginx; 50 automated tests.

### [RentTech: Peer-to-Peer Electronics Rental Marketplace](https://github.com/Hakashiq/RentTech-Rental-Marketplace) · [Live](https://rent-tech-rental-marketplace.vercel.app)
`Java` `Spring Boot` `Spring Security` `Spring Data JPA` `MySQL` `WebSockets` `React`

- 15 controllers, 67 endpoints, 12 JPA entities.
- KYC-gated listings and Haversine geospatial search.
- Real-time STOMP/SockJS chat, JWT-secured, with read receipts.
- 6-rule user risk-scoring engine and 15 automated HTML email templates.
- 11 database indexes across chat, notification, and payment tables.

### [Bidding Service Backend](https://github.com/Hakashiq/Bidding-Service-Backend-Application)
`Java` `Spring Boot` `Spring Data JPA` `MySQL` `Maven` `JUnit` `Mockito`

- 3 controllers, 5 endpoints, 3 JPA entities; layered architecture with DTOs.
- Standardized JSON error handling (400) across 5 exception types via `@RestControllerAdvice`; `Pageable` queries.
- 23 JUnit/Mockito tests plus 1 context test.

---

## Technologies I know

| Area | Technologies |
|---|---|
| **Languages** | Java, Python, SQL, JavaScript |
| **Backend & Frameworks** | Spring Boot, Spring Security, Spring Data JPA, Hibernate, FastAPI, WebSockets |
| **Frontend & UI** | React, Tailwind CSS, Vite |
| **APIs, Auth & Integrations** | REST API design, JWT authentication, LLM API integration |
| **Databases & Caching** | MySQL, Redis, H2 |
| **DevOps & Tools** | Docker, Docker Compose, Nginx, Render, Vercel, Maven, Git, GitHub, Postman |
| **Testing** | JUnit, Mockito |
| **Core CS** | Data Structures & Algorithms, OOP, DBMS |

### Where each one is used

| Skill | Used in |
|---|---|
| Spring Security, JWT, RBAC | InterviewIQ (3 roles, refresh rotation), RentTech |
| Redis (caching, rate limiting, token revocation) | InterviewIQ |
| Concurrency control (pessimistic + optimistic locking) | RentTech |
| WebSockets (STOMP/SockJS) | RentTech |
| Docker, Docker Compose, Nginx | InterviewIQ (6 services) |
| FastAPI, LLM API integration | InterviewIQ (7 endpoints) |
| JUnit, Mockito | Bidding Service, InterviewIQ |
| React, Tailwind, Vite | InterviewIQ, RentTech |

---

## Education

- **B.Tech, Information Technology** (2023-2027): Sri Shakthi Institute of Engineering and Technology, Coimbatore
- **Higher Secondary Certificate (HSC)** (2023): Dhanish Matriculation Higher Secondary School, Chennai

## Certifications

- Java Course: Mastering the Fundamentals (Scaler)
- Introduction to Java Spring Framework 101 (Simplilearn SkillUp, August 2026)

## Achievements

- Solved 270+ LeetCode problems across arrays, linked lists, trees, graphs, dynamic programming and greedy ([username: Alhaq07h](https://leetcode.com/u/Alhaq07h/))
- Selected for the Smart India Hackathon (SIH) intercollege round (backend role)
- Winner, Anna University Inter-Zonal Kho Kho Tournament (2023-2024)

## Contact

[LinkedIn](https://linkedin.com/in/hak-ashiq-763699375) · [GitHub](https://github.com/Hakashiq) · [Portfolio](https://hakashiq.github.io/Portfolio/) · [thakashiq@gmail.com](mailto:thakashiq@gmail.com)
