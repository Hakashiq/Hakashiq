# Hak Ashiq M

Backend and full-stack developer (Java). I build Spring Boot services and the React apps on top of them, and I focus on the parts that break in production: concurrency, auth, caching, rate limiting.

Final-year B.Tech IT (2027). Open to Backend Developer / SDE / Full-Stack Developer roles.

[LinkedIn](https://linkedin.com/in/hak-ashiq-763699375) · [Portfolio](https://hakashiq.github.io/Portfolio/) · [LeetCode](https://leetcode.com/u/Al-haq07h/) · [thakashiq@gmail.com](mailto:thakashiq@gmail.com)

---

## The numbers (all verifiable in the repos below)

| Metric | Count |
|---|---|
| Spring Boot REST endpoints built | **129** across 3 backends (57 + 67 + 5) |
| JPA entities modeled | **37** (22 + 12 + 3) |
| Automated tests | **74** (50 in InterviewIQ, 24 in Bidding Service) |
| Docker services orchestrated | **6** with Nginx reverse proxy |
| LeetCode | **270+** problems solved |

---

## Hard problems I solved, and how

### 1. Two users booking the same item at the same time
- **Project:** RentTech
- **Problem:** a rental moves through 7 statuses, and concurrent requests for overlapping dates can arrive simultaneously.
- **Solution:** `PESSIMISTIC_WRITE` row locking on the equipment record during booking creation plus `@Version` optimistic locking on `Booking`, with date-overlap validation across the 3 states that hold inventory (`ACCEPTED`, `PAYMENT_PENDING`, `CONFIRMED`).
- **Proof:** [`BookingService.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/booking/service/BookingService.java#L60-L111) · [`EquipmentRepository.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/equipment/repository/EquipmentRepository.java#L66-L68) · [`BookingRepository.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/booking/repository/BookingRepository.java#L21-L28) · [`Booking.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/booking/entity/Booking.java#L60-L61)

### 2. A JWT must stop working the moment the user logs out
- **Project:** InterviewIQ
- **Problem:** stateless JWTs stay valid until they expire.
- **Solution:** 24h access tokens paired with 7d DB-backed refresh tokens; on logout, the refresh token is revoked in MySQL and the SHA-256 hash of the access token is blacklisted in Redis (TTL-matched to remaining token life, fail-closed), so revocation takes effect immediately.
- **Proof:** [`JwtAuthenticationFilter.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/main/java/com/interviewiq/security/JwtAuthenticationFilter.java#L58-L78) · [`RedisTokenBlacklistService.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/main/java/com/interviewiq/security/RedisTokenBlacklistService.java#L43-L135) · [`AuthServiceImpl.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/main/java/com/interviewiq/service/impl/AuthServiceImpl.java#L192-L210) · [`JwtAuthenticationAndLogoutWebTest.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/test/java/com/interviewiq/security/JwtAuthenticationAndLogoutWebTest.java)

### 3. Rate limiting that can't be raced
- **Project:** InterviewIQ
- **Problem:** check-then-increment rate limiters break under concurrent requests.
- **Solution:** an atomic Lua script in Redis enforcing 10 rate-limit rules across 12 auth and AI routes (fail-closed).
- **Proof:** [`RedisRateLimiterService.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/main/java/com/interviewiq/security/RedisRateLimiterService.java#L24-L44) · [`RateLimitFilter.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/main/java/com/interviewiq/security/RateLimitFilter.java#L117-L155) · [`RedisRateLimiterServiceTest.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/test/java/com/interviewiq/security/RedisRateLimiterServiceTest.java) · [`RateLimitFilterWebTest.java`](https://github.com/Hakashiq/Interview-IQ/blob/master/backend/src/test/java/com/interviewiq/security/RateLimitFilterWebTest.java)

### 4. Sealed bids must stay sealed
- **Project:** Bidding Service
- **Problem:** two bidding models (open auction: highest wins; sealed tender: lowest wins) with different visibility rules.
- **Solution:** 5 domain rules (positive-bid checks, creator self-bid blocking, sealed-bid privacy, earliest-timestamp tie-breaking, `Clock`-based deadlines) enforced across transactional write and read-only view services, with a `BidHistory` audit trail for sealed tenders.
- **Proof:** 23 JUnit/Mockito tests (plus 1 context test) covering deadline boundaries, privacy, tie-breaking, and error handling — [`BiddingTests.java`](https://github.com/Hakashiq/Bidding-Service-Backend-Application/blob/master/src/test/java/com/skillovilla/bidding_service/service/BiddingTests.java) · [`GlobalExceptionHandlerTest.java`](https://github.com/Hakashiq/Bidding-Service-Backend-Application/blob/master/src/test/java/com/skillovilla/bidding_service/exception/GlobalExceptionHandlerTest.java) · [`BidService.java`](https://github.com/Hakashiq/Bidding-Service-Backend-Application/blob/master/src/main/java/com/skillovilla/bidding_service/service/BidService.java) · [`EventViewService.java`](https://github.com/Hakashiq/Bidding-Service-Backend-Application/blob/master/src/main/java/com/skillovilla/bidding_service/service/EventViewService.java)

### 5. Real-time chat that is actually secured (full-stack)
- **Project:** RentTech
- **Problem:** renters and owners need live messaging, and a socket connection must be authenticated just like a REST call.
- **Solution:** STOMP/SockJS chat with JWT-validated `CONNECT` frames and read receipts, consumed by the React frontend.
- **Proof:** [`WebSocketConfig.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/chat/config/WebSocketConfig.java#L41-L80) · [`ChatWebSocketController.java`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/backend/src/main/java/com/renttech/modules/chat/controller/ChatWebSocketController.java#L23-L50) · [`WebSocketService.js`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/frontend/src/api/WebSocketService.js#L10-L33) · [`ChatPage.jsx`](https://github.com/Hakashiq/RentTech-Rental-Marketplace/blob/master/frontend/src/pages/ChatPage.jsx#L43-L120)

---

## Projects

### [InterviewIQ: AI Mock Interview & Resume Intelligence Platform](https://github.com/Hakashiq/Interview-IQ) · [Live](https://interviewiq-frontend-inwa.onrender.com/)
`Java` `Spring Boot` `FastAPI` `Python` `MySQL` `Redis` `React` `Docker` `Nginx`
- 3-tier platform with 5-dimension ATS resume scoring and 3-strike webcam proctoring.
- Spring Boot backend: 9 controllers, 57 endpoints, 22 JPA entities, 3-role RBAC (Student, Mentor, Admin).
- 5 Redis TTL caches (5–30 min) for repeat lookups; 7 FastAPI LLM endpoints (+ 2 health endpoints).
- Lazy MySQL persistence across 38,352 colleges.
- 6 Docker services orchestrated with Nginx; 50 automated backend tests.

### [RentTech: Peer-to-Peer Electronics Rental Marketplace](https://github.com/Hakashiq/RentTech-Rental-Marketplace) · [Live](https://rent-tech-rental-marketplace.vercel.app/)
`Java` `Spring Boot` `Spring Security` `Spring Data JPA` `MySQL` `WebSockets` `React`
- 15 REST controllers, 67 HTTP endpoints, 12 JPA entities (plus 1 STOMP WebSocket controller with 3 `@MessageMapping` handlers).
- KYC-gated listings and Haversine geospatial search.
- Real-time STOMP/SockJS chat, JWT-secured, with read receipts.
- 6-rule user risk-scoring engine and 15 automated HTML email templates.
- 11 database indexes across chat, notification, and payment tables.

### [Bidding Service Backend](https://github.com/Hakashiq/Bidding-Service-Backend-Application)
`Java` `Spring Boot` `Spring Data JPA` `MySQL` `Maven` `JUnit` `Mockito`
- 3 controllers, 5 endpoints, 3 JPA entities; layered architecture with DTOs.
- Standardized JSON error handling (`400`) across 5 exception types via `@RestControllerAdvice`; `Pageable` queries.
- 23 JUnit/Mockito tests plus 1 context test.

---

## Technologies I know

| Area | Technologies |
|---|---|
| Languages | Java, Python, SQL, JavaScript |
| Backend & Frameworks | Spring Boot, Spring Security, Spring Data JPA, Hibernate, FastAPI, WebSockets |
| Frontend & UI | React, Tailwind CSS, Vite |
| APIs, Auth & Integrations | REST API design, JWT authentication, LLM API integration |
| Databases & Caching | MySQL, Redis, H2 |
| DevOps & Tools | Docker, Docker Compose, Nginx, Render, Vercel, Maven, Git, GitHub, Postman |
| Testing | JUnit, Mockito |
| Core CS | Data Structures & Algorithms, OOP, DBMS |

### Where each one is used

| Skill | Used in |
|---|---|
| Spring Security, JWT, RBAC | InterviewIQ (3 active roles, DB-backed refresh tokens + Redis revocation), RentTech |
| Redis (caching, rate limiting, token revocation) | InterviewIQ |
| Concurrency control (pessimistic + optimistic locking) | RentTech |
| WebSockets (STOMP/SockJS) | RentTech |
| Docker, Docker Compose, Nginx | InterviewIQ (6 services) |
| FastAPI, LLM API integration | InterviewIQ (7 LLM endpoints) |
| JUnit, Mockito | Bidding Service, InterviewIQ |
| React, Tailwind, Vite | InterviewIQ, RentTech |

---

## Education
- **B.Tech, Information Technology (2023–2027):** Sri Shakthi Institute of Engineering and Technology, Coimbatore
- **Higher Secondary Certificate (HSC) (2023):** Dhanish Matriculation Higher Secondary School, Chennai

## Certifications
- Java Course: Mastering the Fundamentals (Scaler)
- Introduction to Java Spring Framework 101 (Simplilearn SkillUp, August 2026)

## Achievements
- Solved 270+ LeetCode problems across arrays, linked lists, trees, graphs, dynamic programming and greedy ([username: Al-haq07h](https://leetcode.com/u/Al-haq07h/))
- Selected for the Smart India Hackathon (SIH) intercollege round (backend role)
- Winner, Anna University Inter-Zonal Kho Kho Tournament (2023–2024)

## Contact
[LinkedIn](https://linkedin.com/in/hak-ashiq-763699375) · [GitHub](https://github.com/Hakashiq) · [Portfolio](https://hakashiq.github.io/Portfolio/) · [thakashiq@gmail.com](mailto:thakashiq@gmail.com)
