<div align="center">

# Avinash Rugwedi BH

**Senior React Native Engineer | Forward Deployed Engineer (FDE) | Full-Stack (MERN)**  
5.6+ Years Experience | Mobile Architecture & Enterprise Integrations | Bengaluru, India  
*Open to Senior/Staff React Native, Forward Deployed Engineer (FDE), Mobile Architect, and Full-Stack MERN roles (Remote / Hybrid)*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/avinash-r-59366422a)
[![Gmail](https://img.shields.io/badge/Email_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.avinashr98@gmail.com)

</div>

> **Note on my GitHub activity:** For the last 5+ years, almost all of my code has lived in private repositories at **Taqtics** and **Exalogic Consulting**. I have led a **4-engineer mobile team**, scaled production apps to **20,000+ active users**, and worked directly with enterprise clients like **Etihad Rail** and **Neom** on integrations, API stability, and production recovery.

## Production Impact

| Area | Outcome |
| :--- | :--- |
| **Scale & Leadership** | Led a **4-engineer mobile team**, growing active users from **1,900 to 20,000+** across Android and iOS |
| **Enterprise Deployments** | Built and shipped **7 enterprise mobile apps** for UAE clients (**Etihad Rail, Neom, Arada Connect, Engage App**) and multi-tenant SaaS |
| **Identity & Security** | Implemented **Microsoft Entra ID (Azure AD), ADFS, OAuth 2.0/OIDC, TOTP 2FA, and Biometrics**, cutting login time by **27%** and auth incidents by **31%** |
| **Stability** | Maintained **99.77% (iOS)** and **99.34% (Android)** crash-free sessions, and brought the ANR rate down to **0.47%** |
| **Performance (JSI)** | Cut cold start time by **38%** (**2.9s to 1.8s**) and reduced slow frames in key user flows by **18%** |
| **Platform Upgrades** | Led the **React Native v0.72 to v0.85** upgrade (**React 19, New Architecture, Android API 36, 16 KB page size**) and decoupled **Expo SDK 55** to keep **iOS 15.1+** working |
| **Cloud & Media** | Replaced 15+ upload handlers with a single **Azure Blob Storage** pipeline, cutting upload latency by **32%**, retrieval latency by **18%**, and egress costs by **12%** |
| **API Reliability** | Ran a 6-phase **OpenAPI 3.0** audit that reduced API error rates by **41%** and timeouts by **29%** |
| **CI/CD & Recovery** | Automated **2x/week** releases with **Fastlane** (**35%** faster lead time), built a **self-hosted OTA** hotfix setup, and recovered **25,928** deleted enterprise tickets from MongoDB logs |
| **QA & Tooling** | Added **Maestro UI automation** and AI-assisted PR reviews (**38%** faster reviews, **2.1x** throughput), and cut onboarding time by **25%** with Confluence runbooks |

## What I Focus On

- **Working directly with enterprise clients:** Turning messy operational and security requirements into working production software for multi-tenant SaaS and UAE enterprise teams.
- **Enterprise auth and cloud integrations:** Hands-on production work with **Microsoft Entra ID**, **ADFS**, **OAuth 2.0/OIDC**, **OpenAPI 3.0**, **Twilio**, and **Azure/GCP** media pipelines.
- **Production debugging and data recovery:** Stepping in when things break in production, from forensic **MongoDB** log recovery and zero-data-loss **MMKV** migrations to patching native packages ahead of upstream fixes.
- **Full-stack mobile ownership:** Shipping across **React Native (JSI / New Architecture)**, **Node.js/Express/MongoDB** APIs, **Fastlane CI/CD**, and **self-hosted OTA** pipelines.

## Production Case Studies

*These projects live in private enterprise repositories. I am happy to walk through architecture details and tradeoffs in interviews.*

### 1. Multi-Tenant Operations App & New Architecture Migration (Taqtics)
- **Role:** Senior Software Engineer, Mobile (4-Engineer Team Lead)
- **What I built:** Led multi-stage **React Native v0.72 to v0.85** upgrades (**New Architecture, React 19, Android API 36**) and decoupled **Expo SDK 55** so we did not lose **iOS 15.1+** support. Moved the app to JSI-first libraries and ran a zero-data-loss `AsyncStorage` to `MMKV` (`redux-persist` v1 to v2) migration to fix Android `SQLITE_FULL` crashes.
- **Result:** **38%** faster cold starts (**2.9s to 1.8s**), **0.47%** ANR rate, and **99.77% (iOS) / 99.34% (Android)** crash-free sessions with zero blocking regressions.
- **Stack:** `React Native` `New Architecture (Fabric/TurboModules)` `JSI` `Hermes` `Expo SDK 55` `MMKV` `FlashList` `Reanimated v4` `Skia` `Vision Camera` `Redux Persist`

### 2. Enterprise SSO, Media Pipeline & Self-Hosted OTA (Taqtics)
- **Role:** Lead Architect & Release Engineer
- **What I built:** Built enterprise SSO with **Microsoft Entra ID (Azure AD)** and **ADFS (OAuth 2.0/OIDC)**, plus **TOTP 2FA** and biometric/PIN app locks. Merged 15+ separate upload handlers into one **Azure Blob Storage** pipeline (RBAC, signed URLs, GPS watermarking, multi-size uploads). Set up **Fastlane CI/CD** and a **self-hosted OTA** hotfix pipeline.
- **Result:** **31%** fewer auth incidents, **27%** faster login, **32%** lower upload latency, **12%** lower egress costs, and **2x/week** automated releases.
- **Stack:** `Microsoft Entra ID (Azure AD)` `ADFS` `OAuth 2.0 / OIDC` `TOTP 2FA` `React Native Keychain` `Azure Blob Storage` `Fastlane` `GitHub Actions` `Self-Hosted OTA`

### 3. Incident Recovery, API Governance & Delivery Automation (Taqtics)
- **Role:** Forward Deployed / Systems Lead
- **What I built:** Analyzed production **MongoDB** logs to recover **25,928** bulk-deleted enterprise tickets without corrupting tenant schemas. Ran a 6-phase **OpenAPI 3.0** payload audit across Auth, Tickets, Attendance, and Asset APIs. Rolled out **Maestro** UI automation, AI-assisted PR reviews, and **Confluence** runbooks for the team.
- **Result:** **100%** recovery of **25,928** records, **41%** fewer API errors, **29%** fewer timeouts, **38%** faster code reviews (**2.1x** throughput), and **25%** faster onboarding.
- **Stack:** `MongoDB` `Node.js` `Express.js` `OpenAPI 3.0` `REST APIs` `Maestro` `Sentry` `Firebase Crashlytics` `Jira` `Confluence`

### 4. UAE Enterprise Mobile Apps (Exalogic Consulting)
- **Role:** Associate React Native Developer
- **What I built:** Shipped features across **7 enterprise mobile apps** for UAE clients (**Etihad Rail, Neom, Arada Connect, Engage App**). Built JWT document signing with Microsoft login (**Etihad Rail**), Face ID/fingerprint check-in across 13 roles (**Engage App**), **Google Maps SDK** service modules (**Neom**), and offline field data capture (**Meter Reading App**). Used `patch-package` to patch broken native dependencies ahead of upstream fixes.
- **Result:** Delivered all 7 production apps on schedule and cut dependency-related sprint blockers by **40%**.
- **Stack:** `React Native` `JavaScript (ES6+)` `Microsoft Auth / JWT` `Biometrics` `Google Maps SDK` `Offline-First Storage` `patch-package` `Swift` `Kotlin`

## Tech Stack

**Mobile, Native & JSI**  
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo_SDK_55-000020?style=for-the-badge&logo=expo&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)  
`New Architecture (Fabric & TurboModules)` `JSI` `Hermes` `MMKV` `FlashList` `Reanimated v4` `Gesture Handler` `Skia` `Vision Camera` `React Navigation` `Deep Linking & Universal Links` `Google Maps SDK`

**State, Offline-First & Backend (MERN)**  
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![React Query](https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3.0-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)  
`Zustand` `Redux Persist` `Offline-First Architecture` `WebSockets` `REST APIs` `API Contract Governance`

**Cloud, Enterprise Security & FDE Integrations**  
![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![OAuth](https://img.shields.io/badge/OAuth_2.0_/_OIDC-EB5424?style=for-the-badge&logo=auth0&logoColor=white)  
`Microsoft Entra ID (Azure AD)` `ADFS` `Enterprise SSO` `TOTP 2FA` `Biometrics` `React Native Keychain` `Azure Blob Storage (RBAC & Signed URLs)` `FCM & APNS`

**DevOps, CI/CD, Testing & Observability**  
![Fastlane](https://img.shields.io/badge/Fastlane-00F200?style=for-the-badge&logo=fastlane&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)  
`Self-Hosted OTA` `Maestro (UI Automation)` `Detox` `Crashlytics & Android Vitals` `Knip` `MongoDB Log Forensics` `App Store & Play Store Releases` `Confluence Runbooks`

## Connect

Open to **Senior / Staff React Native**, **Forward Deployed Engineer (FDE)**, **Mobile Architect**, and **Full-Stack MERN** roles (Remote / Hybrid).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/avinash-r-59366422a)
[![Gmail](https://img.shields.io/badge/Email_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.avinashr98@gmail.com)
