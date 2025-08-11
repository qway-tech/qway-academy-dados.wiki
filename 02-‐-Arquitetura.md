# 🏗️ Arquitetura — QA₂TS-Brasil

Este documento apresenta a **visão de alto nível da arquitetura** da plataforma **QA₂TS-Brasil**, destacando seus principais componentes, integrações e tecnologias de suporte.  
O objetivo é oferecer uma visão clara para colaboradores técnicos e facilitar futuras decisões arquiteturais.

---

## 🎯 Objetivos da Arquitetura

- **Escalabilidade** — Suportar o crescimento da comunidade e o aumento de acessos.  
- **Custo otimizado** — Utilizar tecnologias open-source e infraestrutura eficiente.  
- **Colaboração** — Facilitar a contribuição de desenvolvedores e revisores.  
- **Segurança e confiabilidade** — Garantir a integridade e a validação das certificações emitidas.

---

## 🗺️ Visão Geral

A arquitetura segue um modelo **modular e distribuído**, composta por:

1. **Frontend**  
   - Interface pública do portal de certificações e quizzes.  
   - Layout responsivo, compatível com dispositivos móveis.  
   - **Stack atual**: React + TypeScript + Vite.  
   - Testes unitários e de componentes com **Jest** e **React Testing Library**.

2. **Backend** *(MVP planejado)*  
   - API para gerenciamento de usuários, quizzes, resultados e certificados.  
   - Implementação inicial em **Node.js (Express)**, com suporte a TypeScript.  
   - Foco em segurança, desempenho e fácil manutenção.

3. **Persistência de Dados** *(estado atual)*  
   - Armazenamento em **arquivos JSON versionados no repositório GitHub**.  
   - Estrutura validada por **JSON Schema** durante o CI.  
   - Histórico e auditoria garantidos pelo versionamento Git.  
   - Evolução futura: banco de dados relacional ou NoSQL conforme necessidade.

4. **Integrações**  
   - Login via **GitHub OAuth** com **PKCE**.  
   - Armazenamento de questões e revisões em repositórios GitHub.  
   - Serviços externos para geração e verificação de certificados digitais.

5. **Infraestrutura**  
   - Hospedagem em nuvem: **Vercel** (frontend) e **Railway/Render** (backend).  
   - Deploy automatizado via **GitHub Actions**.  
   - Monitoramento e logs centralizados.

---

## 🧭 Diagrama de Contexto (C4 – Nível 1)

> Estado atual: Frontend em produção/andamento (React + TS + Vite), Backend **MVP planejado**, persistência provisória em **arquivos JSON versionados no GitHub**, autenticação via **GitHub OAuth (PKCE)** e validações no **GitHub Actions**.

```mermaid
flowchart TB
  subgraph User["👤 Usuário"]
    UBrowser["Navegador Web"]
  end

  subgraph FE["Frontend (Vite + React + TS)"]
    FEApp["App SPA"]
  end

  subgraph GH["GitHub"]
    GHRepo["Repo: JSON de trilhas/quizzes\n+ artefatos públicos (Pages/Raw)"]
    GHAPI["GitHub REST API\n(rate limits, ETag)"]
  end

  subgraph CI["GitHub Actions (CI/CD)"]
    Build["Build & Test"]
    Publish["Publicar artefatos (ex.: Pages/storage)"]
  end

  %% Opcional
  subgraph BE["Backend / Edge Proxy (Opcional)"]
    BEApi["/api (Express/Edge/Serverless)\nCache, ETag, schema validation,\nrate limit, ocultar segredos"]
  end

  subgraph OAuth["GitHub OAuth (Login)\nPKCE"]
    OAuthAuth["Authorize"]
  end

  %% Fluxos principais
  UBrowser --> FEApp

  %% Caminho A: Direto do FE -> GitHub (sem backend)
  FEApp -. "A) Leitura pública (JSON/RAW)" .-> GHRepo
  FEApp -. "A) REST com ETag" .-> GHAPI

  %% Caminho B: Via Backend/Proxy
  FEApp -->|B) fetch /api/*| BEApi
  BEApi -->|Leitura/Cache| GHAPI
  BEApi -->|Leitura pública| GHRepo

  %% Login
  FEApp -->|OAuth PKCE| OAuthAuth

  %% CI/CD
  GHRepo --> Build --> Publish
  Publish --> GHRepo