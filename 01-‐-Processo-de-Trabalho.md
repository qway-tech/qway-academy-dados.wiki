# 🛠️ Processo de Trabalho — QA₂TS-Brasil (Way of Working)

Este documento define **como organizamos nosso trabalho** no **QA₂TS-Brasil**, garantindo que todos saibam **como contribuir**, **como as decisões são tomadas** e **quais boas práticas seguimos**.

> 📌 **Onde o quê vive**
> - **/docs no repositório**: documentação institucional (visão do projeto, trilhas, certificações, licença).
> - **Wiki**: documentação de projeto (processo de trabalho, arquitetura, solução técnica, decisões, backlog, etc.).

Links úteis: [[Início]], [[Solução Técnica]], [[Arquitetura]], [[Princípios de Engenharia]], [[Backlog e Roadmap]], [[Reuniões & Decisões]], [[Glossário & Convenções]].

---

## 📌 Princípios

- **Transparência** — Discussões e decisões públicas no GitHub.
- **Colaboração** — Contribuições são bem-vindas em qualquer nível.
- **Qualidade** — Padrões técnicos/pedagógicos elevados, revisados por pares.
- **Documentação viva** — Mantida e atualizada por quem muda o sistema.

---

## 📂 Organização no GitHub

| Área | Uso |
|------|-----|
| **Issues** | Tarefas, bugs, RFCs/ideias e discussões. |
| **Pull Requests (PRs)** | Propostas de mudança (código, infra, docs). |
| **Projects** | Backlog e roadmap por status/prioridade (ver [[Backlog e Roadmap]]). |
| **Wiki** | Documentação técnica/operacional do projeto. |
| **/docs** | Documentação institucional voltada a usuários/empresas. |

---

## 🗂 Fluxo de Trabalho

1. **Abrir uma Issue**
   - Descreva problema/ideia/escopo claro.
   - Use *labels* (`bug`, `feature`, `infra`, `docs`, `a11y`, `tests`, `good first issue`, etc.).
   - Referencie páginas da Wiki quando aplicável (ex.: requisitos ou ADRs em [[Reuniões & Decisões]]).

2. **Discussão & Priorização**
   - A triagem move a issue para o **Projects** (coluna *Backlog*).
   - Priorização por **impacto**, **complexidade** e **dependências**.

3. **Implementação**
   - Crie *branch* a partir da `main` com o padrão:
     ```
     tipo/slug-curto
     ```
     Exemplos: `feature/quiz-automacao`, `fix/login-redirect`, `docs/woh-atualizado`.
   - Commits em **Conventional Commits**:
     - `feat: ...`, `fix: ...`, `docs: ...`, `test: ...`, `chore: ...`, `refactor: ...`.

4. **Pull Request (PR)**
   - Relacione a Issue (`Closes #123`).
   - Inclua **escopo, como testar, riscos e screenshots** (quando visual).
   - Testes, linter e typecheck devem passar no CI.

5. **Revisão & Aprovação**
   - Pelo menos **1 revisor** (2 se mudança crítica).
   - Feedback direto no PR; aplique ajustes solicitados.

6. **Merge & Deploy**
   - Mantenedores executam o merge.
   - Deploy/preview automatizado quando aplicável.
   - Atualize a Wiki/Docs se houver impacto (ex.: [[Solução Técnica]]/[[Arquitetura]]).

---

## ✅ Definição de Pronto (DoD)

Uma issue/PR é considerada “pronta” quando:
- 📦 Entrega validada localmente e no CI (typecheck, lint, testes).
- 🧪 Testes relevantes incluídos/atualizados (unit/RTL, MSW, a11y com `jest-axe` quando aplicável).
- 📘 Documentação impactada atualizada (Wiki e/ou `/docs`).
- 🔗 PR vincula a Issue e descreve claramente “o que” e “como validar”.

---

## 🧪 Qualidade & Testes

- **Unit/Componente**: React Testing Library, mocks via **MSW**, `jest-axe` para checks de acessibilidade.
- **Integração leve**: focar em comportamento do usuário e contratos HTTP mockados.
- **E2E (futuro)**: Playwright/Cypress para fluxos críticos (login, quiz, prova).

Padrões e exemplos ficam em [[Princípios de Engenharia]] e [[Solução Técnica]].

---

## 🧭 Comunicação

- **Assíncrona por padrão**: Issues e PRs concentram as discussões.
- **Reuniões pontuais**: quando necessário; resultados viram *notas* em [[Reuniões & Decisões]].
- **Decisões arquiteturais**: registrar como ADR resumido em [[Reuniões & Decisões]] e/ou nas páginas de [[Arquitetura]] / [[Solução Técnica]].

---

## 📅 Ciclos, Roadmap e Milestones

- Preferimos **entregas pequenas e frequentes**.
- Planejamento e progresso no **Projects** (ver [[Backlog e Roadmap]]).
- Milestones agrupam temas/versões quando fizer sentido.

---

## 🔐 Licença & Conduta

- Licença: **CC BY-SA 4.0** (ver `/docs/04-Licenca.md`).
- Respeito e colaboração são mandatórios; tratativas devem permanecer no GitHub.

---

Feito com 💛 pela comunidade brasileira de QA.  
Dúvidas? Abra uma **Issue** e marque com `question`.