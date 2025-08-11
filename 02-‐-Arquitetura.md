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
  %% Pessoas
  subgraph Pessoas ["Pessoas"]
    U["Usuário/Participante"]
    R["Revisor(a)"]
  end

  %% Plataforma
  subgraph Plataforma ["Plataforma QA₂TS-Brasil"]
    FE["Frontend (React + TS + Vite)"]
    API["Backend / Functions — MVP planejado"]
  end

  %% GitHub
  subgraph GitHub ["GitHub"]
    GHRepo["Repositório (Código + Dados JSON)"]
    GHAuth["OAuth GitHub / PKCE"]
    GHAct["GitHub Actions (CI/CD + Validação)"]
  end

  U -->|Acessa portal| FE
  R -->|Revisa/Interage| FE

  FE -->|Login OAuth 2.0 + PKCE| GHAuth
  FE -->|Consome APIs| API

  API -->|Leitura/Escrita via PR| GHRepo
  FE -. Leitura (público) .-> GHRepo

  GHAct -->|Valida JSON Schema, testes e build| GHRepo
  GHRepo -->|Artefatos/preview| FE