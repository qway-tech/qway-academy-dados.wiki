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
  %% C4-L1 (Contexto) – QA2TS-Brasil

  subgraph Pessoas[Usuários]
    U[Usuário/Participante]
    R[Revisor(a)]
  end

  subgraph Plataforma[Plataforma QA₂TS-Brasil]
    FE[Frontend (React + TS + Vite)]
    API[(Backend / Functions - MVP planejado)]
  end

  subgraph GitHub[GitHub]
    GHRepo[(Repositório\nCódigo + Dados JSON)]
    GHAuth[(OAuth GitHub / PKCE)]
    GHAct[GitHub Actions\n(CI/CD + Validação)]
  end

  %% Interações
  U -->|Acessa portal| FE
  R -->|Revisa/Interage| FE

  FE -->|Login OAuth 2.0 + PKCE| GHAuth
  FE -->|Consome APIs| API

  %% Persistência atual
  API -->|Lê/Escreve via PR| GHRepo
  FE -. Leitura (conteúdo público) .-> GHRepo

  %% CI/CD
  GHAct -->|Valida JSON Schema,\nroda testes e build| GHRepo
  GHRepo -->|Publica artefatos / preview| FE

  %% Estilos
  classDef ext fill:#f6f8fa,stroke:#9aa1a7,color:#24292e;
  classDef core fill:#e6fffb,stroke:#00b8a9,color:#0b3d3b;
  classDef store fill:#fff3cd,stroke:#f0ad4e,color:#6b4900;
  classDef infra fill:#e8eaf6,stroke:#3f51b5,color:#1a237e;

  class U,R ext;
  class FE,API core;
  class GHRepo store;
  class GHAuth,GHAct infra;