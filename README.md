# Hi, I'm Hernán 👋

**Android Developer (Kotlin · Jetpack Compose) · Full Stack on Google Cloud** — based in Peru 🇵🇪, open to remote work.

I build and ship complete products: the Android app, the backend, the database and the cloud infrastructure behind them. My main project, **Quwi**, is live on Google Play.

### Background

- 🔐 **Security:** MSc in Cybersecurity (UNIR, Spain) · Microsoft Certified: Azure Security Engineer Associate (AZ-500) · ISO 27001:2022 Internal Auditor · application security and DevSecOps (SAST/DAST, API security with OAuth2/JWT/OIDC).
- 🗄️ **Databases & infrastructure:** Azure SQL DBA at Kyndryl · Oracle RAC, SQL Server and PostgreSQL · data center design, firewalls and XDR/EDR in insurance, healthcare and government.
- 📱 **Development:** Android (Kotlin, Jetpack Compose), Node.js and TypeScript, Google Cloud — applying all of the above *by design* in my own products.

---

## 🐹 Quwi — farm management app for guinea pig breeders

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Quwi-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=pe.cuyperuano.quwi)
[![Website](https://img.shields.io/badge/web-quwi.pe-2F7D32)](https://quwi.pe)

Guinea pig farming is a key livelihood in the Peruvian Andes, but most breeders still keep records on paper. Quwi lets them manage their whole farm from the phone: animals, breeding, births, weaning, weights, health treatments and sales — plus daily tasks, local weather alerts and a farm diagnosis that explains *why* animals are dying or growing slowly.

**Scope (built and maintained solo, code in a private repository):**

| | |
|---|---|
| Android app | 57 screens · 50 ViewModels · ~87k lines of Kotlin |
| Backend | 40 REST route modules · ~29k lines of Node.js |
| Database | PostgreSQL · 57 versioned migrations |
| Tests | 50 Android unit test classes · 31 backend test suites |
| Releases | In production on Google Play since June 2026 · current version 2.2.3 (build 26) |

### Architecture

```mermaid
flowchart LR
  A[Android app<br/>Kotlin · Compose · Hilt] -->|HTTPS + Firebase JWT<br/>+ App Check| LB[Load Balancer<br/>+ Cloud Armor]
  LB --> GW[API Gateway<br/>OpenAPI contract]
  GW --> F[Cloud Functions<br/>Node.js · Express]
  F -->|mutual TLS| DB[(Cloud SQL<br/>PostgreSQL 18)]
  F --> SM[Secret Manager]
  F --> FCM[Firebase Cloud Messaging]
  S[Cloud Scheduler] --> F
  F --> EXT[NASA POWER<br/>MET Norway]
  P[Admin panel<br/>Cloud Run + IAP] --> DB
```

### Highlights

- **Android:** Jetpack Compose + Material 3, MVVM + Clean Architecture, Hilt, Coroutines/Flow, Retrofit/OkHttp, dark mode, charts (Vico), PDF reports, video splash (Media3), push notifications, AdMob with Google UMP consent.
- **Release engineering:** R8 full mode — DEX reduced from 53 MB to 15 MB (47 % optimization); forced updates enforced by the server (HTTP 426); Play Console vitals and policy compliance.
- **Security:** Firebase App Check (Play Integrity), signature and tamper detection, mutual TLS to the database, Cloud Armor (geo-restriction + rate limiting), API Gateway validating JWT and contract, secrets in Secret Manager, screenshot blocking in production, session timeout based on a monotonic clock.
- **Backend & data:** transactional business rules with row locking, rate limiting, scheduled jobs (alerts, weather, cleanup), a rules engine that diagnoses farm problems from mortality, growth, breeding and climate data, and a PostgreSQL health monitor (unused/duplicate indexes, bloat, slow queries).
- **Integrations:** weather from NASA POWER (history) and MET Norway (forecast) with daily caching per zone and push alerts the day before heat, cold, wind or humidity.

---

## 🧰 Other products

- **Qolpa Wasi** — SaaS for hotel occupancy registration in Peru (TypeScript).
- **Kiru** — SaaS for dental clinics with an interactive 2D odontogram (TypeScript).
- **[quwi-landing](https://github.com/batusay81/quwi-landing)** — Quwi's website: static HTML/CSS, SEO, privacy-first analytics, Firebase Hosting.

## 🛠️ Tech stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)

I also work daily with AI-assisted development (Claude Code) for code review, security audits and testing.

## 📫 Contact

- Email: [hernan_vasquez@usmp.pe](mailto:hernan_vasquez@usmp.pe)
- Web: [quwi.pe](https://quwi.pe)
