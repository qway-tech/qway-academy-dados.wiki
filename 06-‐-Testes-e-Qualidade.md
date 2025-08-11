# 🧪 Testes e Qualidade — QA₂TS-Brasil

Este documento apresenta como o projeto **QA₂TS-Brasil** garante a qualidade de seu código e produto final, descrevendo práticas, ferramentas e organização dos testes implementados no repositório.

O objetivo é manter um padrão elevado de qualidade técnica, garantir confiabilidade nas entregas e facilitar a colaboração entre contribuintes.

---

## 🎯 Objetivos dos Testes no Projeto

- Garantir que o código entregue funcione conforme o esperado
- Detectar regressões rapidamente
- Assegurar acessibilidade, usabilidade e compatibilidade
- Facilitar contribuições seguras através de PRs testadas
- Manter cobertura mínima acordada pela comunidade

---

## 🛠 Tipos de Testes Adotados

No desenvolvimento deste projeto, utilizamos diferentes tipos de testes, cada um com seu papel:

| Tipo de Teste | Ferramentas | Objetivo |
|---|---|---|
| **Testes Unitários** | Jest, React Testing Library | Validar comportamento isolado de componentes e funções |
| **Testes de Integração** | Jest, MSW (Mock Service Worker) | Verificar se diferentes partes da aplicação funcionam juntas |
| **Testes de Acessibilidade** | jest-axe | Garantir conformidade com padrões de acessibilidade |
| **Testes de Fluxo** | React Testing Library, MSW | Validar jornadas completas do usuário |
| **Testes End-to-End (planejado)** | Playwright ou Cypress | Simular o uso real no navegador, cobrindo o fluxo completo |

> Observação: E2E ainda não está habilitado neste repositório; permanecerá no roadmap até definirmos os fluxos críticos.

---

## 📂 Organização dos Arquivos de Teste

A organização dos testes no projeto segue convenções para facilitar a localização e manutenção.

### 📂 Organização (frontend)

    apps/plataforma/frontend/src/
    ├── __tests__/
    │   ├── App.test.tsx
    │   ├── Login.a11y.test.tsx
    │   ├── Login.flow.test.tsx
    │   ├── Login.test.tsx
    │   ├── Navbar.a11y.test.tsx
    │   └── Navbar.test.tsx
    ├── test-utils/
    │   └── renderWithProviders.tsx
    └── (demais arquivos do app)

- A pasta `__tests__` concentra testes unitários, de integração, acessibilidade e de fluxo.
- A pasta `test-utils` contém utilitários compartilhados (ex.: `renderWithProviders` com `MemoryRouter` e `AuthProvider`).

### 📂 Organização (backend)

    apps/plataforma/backend/src/
    └── index.ts

- O backend ainda não possui suíte de testes. Quando introduzirmos rotas/serviços, adotaremos **Vitest/Jest + Supertest** para testes de API.

---

## 🔧 Ferramentas e Configuração

Principais dependências utilizadas para testes e qualidade:

- **Jest** — runner de testes para TypeScript
- **React Testing Library** — testes de componentes focados em comportamento do usuário
- **jest-axe** — verificação automatizada de acessibilidade (a11y)
- **MSW (Mock Service Worker)** — mock de requisições HTTP em testes
- **ESLint + Prettier** — padronização de código
- **Husky + lint-staged** — checagens automáticas em pré-commit
- **TypeScript** — tipagem estática e segurança de tipos

Configurações relevantes vivem em:
- Frontend: `apps/plataforma/frontend/jest.config.cjs`, `jest.setup.js`, `eslint.config.js`, `tsconfig.jest.json`
- Backend: `apps/plataforma/backend/eslint.config.js` (testes a adicionar futuramente)

---

## ▶️ Executando Testes

Rodar todos os testes:

    npm test

Rodar testes em modo observação contínua:

    npm run test:watch

Gerar relatório de cobertura (frontend):

    npm run test:coverage

> Dica: na raiz do projeto, os scripts agregam os workspaces. Caso necessário, você pode executar diretamente em um app com `npm --prefix apps/plataforma/frontend run test`.

---

## ✅ Critérios de Qualidade (DoD — Definition of Done)

Uma mudança é considerada pronta quando:

- Passa em **typecheck**, **lint** e **testes** no CI
- Inclui/atualiza **testes relevantes** (unit, integração, a11y quando aplicável)
- Documentação afetada foi atualizada (Wiki ou `/docs`)
- O PR referencia a Issue e descreve claramente _o quê_ mudou e _como validar_

---

## 📈 Cobertura de Testes

- A cobertura é verificada pelo comando `npm run test:coverage` (frontend)
- O objetivo mínimo será debatido e definido pela comunidade (ex.: 70% linhas/branches por módulo crítico)
- PRs que reduzirem a cobertura abaixo do mínimo acordado devem incluir testes adicionais ou justificativa técnica documentada

---

## 🔄 Integração Contínua (CI)

O projeto utiliza **GitHub Actions** para:

- Executar **lint** e **testes** a cada Pull Request
- Bloquear merges em caso de falhas
- (Futuro) Publicar relatórios de cobertura e artefatos (ex.: HTML de cobertura)

---

## 🧪 Padrões de Testes (frontend)

- Preferir **`screen.getByRole`** e *queries* semânticas do Testing Library
- Desencorajar `querySelector`/`getByTestId` (usar somente quando não houver alternativa semântica)
- **MSW** para mocks de rede — nada de `fetch` stubado manualmente
- Para comportamento de navegação, simular cliques/teclas com `userEvent`
- Acessibilidade: rodar `axe` em elementos/containers de páginas principais

---

## 🧭 Fluxos Cobertos (atual)

- Navbar: renderização e acessibilidade
- Login: botão OAuth, fluxo até serviço de autenticação (com mocks)
- App shell: renderização do layout principal

> Novos fluxos (quiz, resultado, certificado) terão testes incrementais conforme implementação.

---

## 🧹 Lint e Formatação

Executar lint agregado:

    npm run lint

Corrigir problemas automaticamente:

    npm run lint:fix

Formatar com Prettier:

    npm run format

> Observação: o ESLint do frontend segue a configuração moderna (ESLint v9). Caso veja aviso sobre `.eslintignore`, a migração para `ignores` em `eslint.config.js` já está planejada.

---

## 🔐 Segurança em Testes

- Não vazar **segredos** em testes ou snapshots
- Evitar dependência de **ambiente externo** (tests devem ser determinísticos/offline)
- Dados mockados devem ser **anônimos** e realistas

---

## 📚 Links Úteis

- [Processo de Trabalho](01-%E2%80%90-Processo-de-Trabalho)
- [Arquitetura](02-%E2%80%90-Arquitetura)
- [Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica)

---

**Feito com 💛 pela comunidade brasileira de QA.**