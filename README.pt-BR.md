<div align="center">

# 🌐 TW Network — Estudo de Caso de Arquitetura

**Plataforma web full-stack, loja integrada, plugin Java e base de conhecimento unificada em Obsidian para servidor Minecraft.**

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-17-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Java](https://img.shields.io/badge/Java-Plugin_Minecraft-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-Automação-3776AB?style=for-the-badge&logo=python&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

[🌐 Portal em Produção](https://twnetwork.onrender.com) • [🇺🇸 English](README.md)

</div>

> **Nota:** O código-fonte de produção é privado. Este repositório funciona como um **estudo de caso técnico público**, apresentando a arquitetura do ecossistema e as decisões de engenharia.

---

## 🏗️ Arquitetura do Ecossistema

```mermaid
flowchart LR
  P["Jogadores e Visitantes"] --> WEB["Portal Web & Loja\n(React 19 + Vite + Tailwind v4)"]
  WEB --> API["Express 5 API\n(Hardening OWASP)"]
  API --> DB[("Neon PostgreSQL 17")]
  API <-->|"Checkout & Webhooks"| MP["Mercado Pago API"]
  API <-->|"Sync UUID / Nick"| MC["Servidor Minecraft\n(Plugin Java — RankUP & Minigames)"]
  PY["Automação Python"] --> MC
  OBS["Obsidian Super-Vault\n(Documentação Unificada)"] -.-> WEB
```

---

## 🧩 Principais Componentes

1. **Portal Oficial & Loja Integrada:** Frontend React 19 + Vite + Tailwind CSS v4 (Render) conectado a backend Express 5.
2. **Ativação Automática In-Game:** Checkout via Mercado Pago sincronizado por UUID/Nick para entrega automática de VIPs e Cash.
3. **Plugin Java Customizado:** Sistemas de RankUP, economia balanceada e torneios competitivos.
4. **Automação em Python:** Scripts e utilitários operacionais para suporte ao servidor.
5. **Segundo Cérebro (Obsidian Vault):** Documentação centralizada de regras, economia e game design.

---

<div align="center">
  <sub>Desenvolvido por <a href="https://github.com/Da6-Dev">Davi Passos</a> • <a href="https://davipsss.netlify.app">Portfólio</a> • <a href="https://www.linkedin.com/in/davipsss/">LinkedIn</a></sub>
</div>
