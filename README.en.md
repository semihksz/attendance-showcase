[🇹🇷 Türkçe](README.md) | 🇬🇧 English

# Staff Attendance Tracking System

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node%2Ejs-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express 5](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) 

## 📌 Overview

A staff attendance system for multi-branch cafés and restaurants. It is not a single app but an end-to-end setup of **a server, a mobile app, a web admin panel and on-site device software**.

## 📊 Scale

| 4 applications | 1 shared package | Nearly 300 TypeScript/JavaScript files | 50+ test files |
| :---: | :---: | :---: | :---: |

## 🧩 Components

| Component | Responsibility | Technology |
| --- | --- | --- |
| Server | API and data layer | Node.js, Express 5, MongoDB |
| Mobile app | Client used by staff | Expo, React Native |
| Web panel | Management interface | React 19, Vite, Tailwind CSS |
| Branch software | Talks to on-site hardware | Node.js, serial port |
| Shared package | Types and contracts shared between apps | TypeScript |

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Backend | Node.js, Express 5, TypeScript, Zod, JOSE, express-rate-limit |
| Database | MongoDB, Mongoose |
| Web | React 19, React Router, Vite, Tailwind CSS, Lucide |
| Mobile | React Native, Expo, Expo Router, Secure Store, notifications |
| Hardware | serialport, esbuild |
| Reporting | ExcelJS, PDFKit |
| Testing and quality | Vitest, Supertest, ESLint, Oxlint |

## ⚙️ Engineering approach

- Multiple applications in one repository, type-safe through a shared contracts package
- Input validation, token-based authentication and rate limiting
- Automated tests for the API and shared code

## 🔄 Development and release process

```mermaid
flowchart LR
    A[Issue] --> B[Development] --> C[Pull request] --> D[Review and testing] --> E[Staging] --> F[Production]
```

| Stage | What happens |
| --- | --- |
| Planning | Work is defined and an issue is opened |
| Development | The change is made on a separate branch |
| Quality control | The pull request is tested |
| Staging | The change is verified in a production-like environment |
| Production | The approved version is released |

## 👤 My role: Technical Team Lead

I managed the flow from defining the work to putting it live:

- **Planning:** Turning needs into issues
- **Quality control:** Testing pull requests
- **Staging releases:** Deploying changes to staging and verifying them
- **Production releases:** Shipping approved versions

---

> 🔒 This is a private codebase. Source code, business logic and client information are not shared.
