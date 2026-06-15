<div align="center">

<img src="assets/logo.png" width="96" alt="Lifeetics logo" />

# Lifeetics

**An AI-assisted nutrition platform.**

Users get a personalized diet either from the AI or from a certified dietitian. I developed it during my internship at TechNarts, took it live on the last day of the internship, and have kept building on it since.

[![Live](https://img.shields.io/badge/Live-lifeetics.com-22c55e?style=flat-square)](https://lifeetics.com)
![Backend](https://img.shields.io/badge/Backend-Django%20%7C%20DRF%20%7C%20Channels-092E20?style=flat-square)
![AI](https://img.shields.io/badge/AI-LLM%20%7C%20LangGraph-8E75B2?style=flat-square)
![Infra](https://img.shields.io/badge/Infra-Docker%20%7C%20VPS-2496ED?style=flat-square)

</div>

> **A note on the source.** Lifeetics is a live product I'm still actively developing, so this repository is a **showcase** rather than the source code. It documents the architecture, the stack and how the system is put together. I'm happy to walk through the codebase in an interview.

---

## What it does

Lifeetics has two kinds of users: **clients** and **dietitians.** A client can get a diet plan in one of two ways:

- **From the AI** — subscribe and receive a personalized weekly plan, generated for the user's profile and goals.
- **From a dietitian** — work with a certified dietitian who prepares a plan for them.

There's also a public content layer — a blog, nutrition calculators and a calorie database of 4,400+ Turkish foods — that brings organic traffic from search.

---

## Features & status

The platform is a work in progress: some parts run in production today, others are still being built. Here's where things stand.

| Feature | Status | Description |
| --- | --- | --- |
| **AI diet plan** | ✅ Live | Generates a personalized weekly plan through a LangGraph flow driving a language model, based on the user's profile and goals. |
| **Meal photo analysis** | ✅ Live | Estimates the dish and its calories from a photo. Runs asynchronously since inference can take a while. |
| **Authentication** | ✅ Live | JWT auth, Google sign-in, email verification and password reset. |
| **SEO content layer** | ✅ Live | Blog, calculators and landing pages are server-rendered for search engines. |
| **Dietitian-assigned plans** | 🚧 In development | Dietitians build and assign diet plans to clients from their own dashboard. |
| **Realtime chat** | 🚧 In development | Client ↔ dietitian messaging over WebSockets. |
| **Subscriptions & payments** | 🚧 In development | Plan selection and payment via iyzico. |

---

## Architecture

<div align="center">
<img src="assets/architecture.svg" width="900" alt="Lifeetics system architecture" />
</div>

The system runs on a VPS with Docker Compose, behind an Nginx reverse proxy that terminates TLS. My focus was the **backend, AI integration and deployment**; I didn't build the frontend.

- **Backend** — Django on ASGI (Daphne), so a single service handles both the REST API and WebSocket traffic. The code is split into 8 apps: `users`, `diets`, `foods`, `appointments`, `chat`, `ai_dietician`, `subscription`, `payment`.
- **Async layer** — long-running work such as AI plan generation and meal-photo analysis runs on Celery + Celery Beat with Redis as the broker, kept off the request path so the API stays responsive.
- **Data** — PostgreSQL is the primary store; Redis also backs the Channels layer for WebSockets.
- **External services** — a language model orchestrated with LangGraph, iyzico for payments, Google OAuth for sign-in, and SMTP for email.
- **Frontend** — React-based, with server-side rendering + prerendering for SEO-critical public pages.

---

## Tech stack

**Backend** · Python · Django · Django REST Framework · Django Channels · Daphne · Celery · Redis · PostgreSQL · SimpleJWT · LangChain · LangGraph · iyzico

**Infrastructure** · Docker · Docker Compose · Nginx · Let's Encrypt · VPS

**Frontend** · React · Vite · Tailwind CSS

---

## About

Lifeetics started as a project I built during my backend internship at **TechNarts**. I deployed it and demoed it on the last day of the internship, and I've continued developing it on my own since then. The backend, AI integration and deployment are my work.

**Berke Boran** · [GitHub](https://github.com/BerkeBoran) · [LinkedIn](https://www.linkedin.com/in/berke-boran-b25496355/)
