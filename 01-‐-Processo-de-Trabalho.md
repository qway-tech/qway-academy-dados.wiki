# 🛠️ Processo de Trabalho — QA₂TS-Brasil

Este documento define **como organizamos nosso trabalho** no **QA₂TS-Brasil**, garantindo que todos saibam **como contribuir**, **como as decisões são tomadas** e **quais boas práticas seguimos**.

> 📌 **Onde encontrar cada tipo de informação**
> - **`/docs` no repositório** — Documentação institucional (visão do projeto, trilhas, certificações, licença).  
> - **Wiki** — Documentação técnica e operacional (processo de trabalho, arquitetura, solução técnica, decisões registradas em issues/PRs, backlog, etc.).

---

## 📌 Princípios

- **Transparência** — Discussões e decisões públicas no GitHub.  
- **Colaboração** — Contribuições são bem-vindas em qualquer nível.  
- **Qualidade** — Padrões técnicos e pedagógicos elevados, revisados por pares.  
- **Documentação viva** — Atualizada sempre que houver mudanças no sistema.

---

## 📂 Organização no GitHub

| Área | Uso |
|------|-----|
| **Issues** | Registro de tarefas, bugs, RFCs/ideias, **decisões** (use a label `decisão`). |
| **Pull Requests (PRs)** | Propostas de alteração no código, infraestrutura ou documentação. |
| **Projects** | Backlog e roadmap organizados por status e prioridade ([ver Roadmap e Backlog Público](08-%E2%80%90-Roadmap-e-Backlog-P%C3%BAblico)). |
| **Wiki** | Documentação técnica e operacional do projeto. |
| **`/docs`** | Documentação institucional voltada a usuários e empresas. |

---

## 🗂 Fluxo de Trabalho

1. **Abrir uma Issue**  
   - Descreva problema, ideia ou escopo de forma clara.  
   - Use *labels* apropriadas (`bug`, `feature`, `infra`, `docs`, `a11y`, `tests`, `good first issue`, `decisão`, etc.).  
   - Quando houver tomada de decisão, **registre a decisão na própria Issue** (resumo, alternativas, decisão, impactos) e aplique a label `decisão`.

2. **Discussão e Priorização**  
   - A triagem move a issue para o **Projects** (coluna *Backlog*).  
   - Priorização baseada em **impacto**, **complexidade** e **dependências**.

3. **Implementação**  
   - Crie uma *branch* a partir da `main` com o padrão:  
     ```
     tipo/slug-curto
     ```
     Exemplos:  
     `feature/quiz-automacao`  
     `fix/login-redirect`  
     `docs/processo-trabalho-atualizado`
   - Use o padrão **Conventional Commits**:  
     - `feat: ...`, `fix: ...`, `docs: ...`, `test: ...`, `chore: ...`, `refactor: ...`.

4. **Pull Request (PR)**  
   - Relacione a Issue (`Closes #123`).  
   - Inclua escopo, instruções de teste, riscos e *screenshots* (se aplicável).  
   - Testes, linter e typecheck devem passar no CI.

5. **Revisão e Aprovação**  
   - Pelo menos **1 revisor** (2 em mudanças críticas).  
   - Feedback direto no PR; ajustes solicitados devem ser aplicados.

6. **Merge e Deploy**  
   - Mantenedores executam o merge.  
   - Deploy/preview automatizado quando aplicável.  
   - Se houver impacto, atualize **[Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica)** e/ou **[Arquitetura](02-%E2%80%90-Arquitetura)**.

---

## ✅ Definição de Feito (DoD)

Uma Issue ou PR é considerada “concluída” quando:
- 📦 Entrega validada localmente e no CI (typecheck, lint, testes).  
- 🧪 Testes relevantes incluídos ou atualizados (unitários, integração, a11y com `jest-axe` quando aplicável).  
- 📘 Documentação impactada atualizada (Wiki e/ou `/docs`).  
- 🔗 PR vinculado à Issue com descrição clara de *o que* foi feito e *como validar*.

‼️ Atenção: há diferença entre **Pronto** (Definition of Ready) e **Feito** (Definition of Done).

---

## 🧪 Qualidade e Testes

- **Unitário e de Componentes**:  
  - **Framework**: Jest  
  - **Biblioteca de UI**: React Testing Library  
  - **Assertions**: `@testing-library/jest-dom`  
  - **TypeScript**: `ts-jest`  
  - **Mocks**: `jest.mock()` e utilitários da Testing Library (MSW planejado).  
  - **Acessibilidade**: `jest-axe`.

- **Integração leve**: foco em comportamento do usuário e contratos HTTP mockados.

- **E2E (planejado)**: Playwright ou Cypress para fluxos críticos (login, quiz, prova).

Padrões ficam em **[Padrões e Convenções](07-%E2%80%90-Padr%C3%B5es-e-Conven%C3%A7%C3%B5es)** e **[Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica)**.

---

## 🧭 Comunicação

- **Assíncrona por padrão** — Issues e PRs concentram discussões.  
- **Reuniões pontuais** — Quando necessárias; **registre o resultado na Issue/PR** e aplique a label `decisão` quando for o caso.  
- **Decisões arquiteturais** — Documente um resumo da decisão na Issue e, se necessário, reflita na **[Arquitetura](02-%E2%80%90-Arquitetura)** e/ou **[Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica)**.

---

## 📅 Ciclos, Roadmap e Milestones

- Preferimos **entregas pequenas e frequentes**.  
- Planejamento e progresso no **[Roadmap e Backlog Público](08-%E2%80%90-Roadmap-e-Backlog-P%C3%BAblico)**.  
- Milestones agrupam temas ou versões quando fizer sentido.

---

## 🔐 Licença e Conduta

- Licença: **CC BY-SA 4.0** (ver `/docs/04-Licenca.md`).  
- Respeito e colaboração são mandatórios; tratativas devem permanecer no GitHub.

---

Feito com 💛 pela comunidade brasileira de QA.  
Dúvidas? Abra uma **Issue** e marque com `question`.