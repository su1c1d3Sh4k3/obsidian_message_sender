---
name: Projeto Disparador de Mensagens WhatsApp
description: MVP de sistema multi-tenant para gestão de contatos e disparo de mensagens WhatsApp via Uzapi + Supabase
type: project
---

Sistema de disparo de mensagens WhatsApp com gestão de contatos.

**Stack definida:** React + TypeScript (front), Node.js + TypeScript (back), Supabase (PostgreSQL + Auth + Storage + Realtime), Uzapi (API WhatsApp), N8N (orquestração opcional).

**Infraestrutura:** VPS própria do cliente. Supabase como DB principal.

**Base de dados existente:** arquivo `dados_sanitizados.xlsx` com ~13.851 contatos (First Name, Middle Name, Last Name, Organization Name, Organization Title, numeros sanitizados, Address 1 - Formatted). Dados ainda precisam sanitização adicional (emojis, DDI ausente, caracteres especiais).

**Integrações:** Uzapi (conta já existente com chaves API e documentação), N8N (instância disponível como fallback).

**Why:** Cliente precisa de sistema centralizado para envio em massa via WhatsApp com anti-ban, LGPD e multi-remetente.

**How to apply:** Toda decisão arquitetural deve priorizar: anti-ban (delay, spintax, round-robin), LGPD (blacklist, opt-out), e multi-tenancy (RLS no Supabase).

**Design System:** "Obsidian MSGR" — tema dark high-contrast criado no Stitch (projeto "Calendário de Campanhas"). Fonte Geist, paleta zinc/violet (#a78bfa primary, #34d399 tertiary, #09090b background). 5 telas de referência salvas em `design-system/`: contatos, campanhas, tabelas, monitoramento, calendario. Usa Tailwind CSS + Material Symbols Outlined. Componentes compartilhados: SideNavBar, TopNavBar, BottomNavBar (mobile), FAB.
