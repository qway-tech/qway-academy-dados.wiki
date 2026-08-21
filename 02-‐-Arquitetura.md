# 🏗️ Arquitetura

Este documento apresenta a **visão de alto nível da arquitetura** da plataforma **QWay Academy**, destacando seus principais componentes, integrações e tecnologias de suporte.  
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
  %% Perfis de usuário
  subgraph Users["Usuários"]
    P["Participante"]
    R["Revisor(a)"]
  end

  %% Frontend
  subgraph FE["Frontend (React · TS · Vite)"]
    FEApp["SPA"]
  end

  %% Autenticação
  subgraph Auth["GitHub OAuth (PKCE)"]
    GHAuth["/authorize"]
  end

  %% GitHub
  subgraph GH["GitHub"]
    GHRepo["Repositório (JSON, artefatos)"]
    GHAPI["GitHub REST API"]
    Actions["GitHub Actions (Workflows)"]
  end

  %% Backend opcional
  subgraph BE["Backend / Edge Proxy (opcional)"]
    BEApi["/api (cache, validação, segredos)"]
  end

  %% Navegação
  P --> FEApp
  R --> FEApp

  %% Login
  FEApp -->|Login| GHAuth

  %% Leitura direta (MVP)
  FEApp -.->|Leitura pública| GHRepo
  FEApp -.->|REST com ETag| GHAPI

  %% Escrita via backend (PR/push)
  FEApp -->|Enviar respostas| BEApi
  BEApi -->|Criar PR| GHAPI
  GHAPI -->|Atualiza| GHRepo
  GHRepo -->|Dispara| Actions
  Actions -->|Correção e artefatos| GHRepo
  FEApp -.->|Consultar status/resultados| GHAPI

  %% Revisão humana
  R -.->|Revisar PR / comentar| GHRepo

---

Dúvidas? Abra uma **Issue** e marque com `question`.

**Feito com 💛 pela comunidade QWay.**