# AGENTS.md

> Read this file before doing anything in this repository.
> This document is the single source of truth for how software is designed, built, tested, and documented in this project. Any human or AI agent contributing to this repository MUST comply with the rules defined here.

---

## 1. Purpose

This repository hosts RescueSync — a professional, multi-tenant, online incident and rescue team coordination platform. The project follows strict software engineering discipline: spec-driven development, TDD, architecture decision records, and living documentation.

---

## 2. Product Scope (High Level)

1. User authentication & role management (Commander, Base Manager, Team Leader)
2. Incident registration (location, required specialty)
3. Rescue team management
4. Intelligent assignment engine
5. Incident lifecycle
6. Admin dashboard & analytics

---

## 6. Incident Lifecycle & User Journey (RescueSync)
- Requested State: The Scene Commander registers an incident. Status = Pending.
- Approved State: The Base Manager reviews and assigns a specialized team. Status = Assigned.
- In-Progress State: The Team Leader accepts and moves to the incident. Status = In-Progress.
- Resolved State: The operation is finished. Status = Resolved.