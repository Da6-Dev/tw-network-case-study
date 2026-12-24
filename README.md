<div align="center">

# 🌐 TW Network — Architecture Case Study

**Full-stack gaming platform, integrated store, Java plugin ecosystem, and unified Obsidian knowledge base.**

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-17-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Java](https://img.shields.io/badge/Java-Minecraft_Plugin-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-Automation-3776AB?style=for-the-badge&logo=python&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

[🌐 Live Portal](https://twnetwork.onrender.com) • [🇧🇷 Português](README.pt-BR.md)

</div>

> **Note:** Production source code is private. This repository serves as a **public technical case study** showcasing the ecosystem architecture and engineering decisions.

---

## 🏗️ Ecosystem Architecture

```mermaid
flowchart LR
  P["Players & Visitors"] --> WEB["Web Portal & Store\n(React 19 + Vite + Tailwind v4)"]
  WEB --> API["Express 5 API\n(OWASP Hardened)"]
  API --> DB[("Neon PostgreSQL 17")]
  API <-->|"Checkout & Webhooks"| MP["Mercado Pago API"]
  API <-->|"UUID / Nick Sync"| MC["Minecraft Server\n(Java Plugin — RankUP & Minigames)"]
  PY["Python Tooling & Ops"] --> MC
  OBS["Obsidian Super-Vault\n(Unified Documentation)"] -.-> WEB
```

---

## 🧩 Core Components

1. **Official Web Portal & Integrated Store:** React 19 + Vite + Tailwind CSS v4 frontend deployed on Render with an Express 5 backend.
2. **Automated Store Fulfillment:** Mercado Pago checkout integrated with UUID/Nick account synchronization for automatic VIP and Cash activation in-game.
3. **Custom Java Plugin:** Server-side systems for RankUP progression, balanced economy, and competitive minigame events.
4. **Python Automation:** Supporting scripts and operational tooling for server management.
5. **Unified Second Brain (Obsidian Vault):** Centralized technical documentation, rules, and game-design specs.

---

<div align="center">
  <sub>Built by <a href="https://github.com/Da6-Dev">Davi Passos</a> • <a href="https://davipsss.netlify.app">Portfolio</a> • <a href="https://www.linkedin.com/in/davipsss/">LinkedIn</a></sub>
</div>
