# 🛠️ Processo de Trabalho — QA₂TS-Brasil

Este documento define **como organizamos nosso trabalho** no projeto **QA₂TS-Brasil**, garantindo que todos os colaboradores saibam **como contribuir**, **como as decisões são tomadas** e **quais são as boas práticas adotadas**.

---

## 📌 Princípios

- **Transparência** — Todas as decisões e discussões relevantes são públicas no GitHub.  
- **Colaboração** — Contribuições são bem-vindas, independentemente do nível de experiência.  
- **Qualidade** — Priorizamos padrões técnicos e pedagógicos altos.  
- **Documentação Viva** — Manter informações atualizadas é responsabilidade coletiva.

---

## 📂 Organização no GitHub

| Área | Uso |
|------|-----|
| **Issues** | Registro de tarefas, bugs, ideias e discussões. |
| **Pull Requests (PRs)** | Propostas de alteração no código, documentação ou estrutura do projeto. |
| **Projects** | Backlog e roadmap organizados por status e prioridade. |
| **Wiki** | Documentação técnica e operacional (esta página faz parte). |
| **Docs** | Documentação institucional e pública da plataforma. |

---

## 🗂 Fluxo de Trabalho

1. **Abertura de Issue**  
   - Descreva o problema, ideia ou tarefa.  
   - Use *labels* apropriadas (ex.: `bug`, `documentação`, `feature`).  

2. **Discussão e Priorização**  
   - Avaliamos a relevância e prioridade.  
   - Podemos mover para o [Backlog e Roadmap](https://github.com/qway-tech/qa2ts-brasil/projects).

3. **Implementação**  
   - Crie uma *branch* a partir da `main` seguindo o padrão:  
     ```
     tipo/nome-curto-da-tarefa
     ```
     Exemplos:  
     `feature/quiz-automacao`  
     `fix/corrigir-erro-login`

4. **Pull Request (PR)**  
   - Descreva claramente a mudança.  
   - Associe à Issue correspondente.  
   - Solicite revisão de pelo menos **1 revisor** (ou mais, se for mudança crítica).

5. **Revisão e Aprovação**  
   - Feedback é dado diretamente no PR.  
   - Alterações solicitadas devem ser aplicadas antes do merge.

6. **Merge na Main**  
   - Feito somente após aprovação e passar nos testes automáticos (quando aplicável).

---

## 📅 Ciclos e Entregas

- O projeto não segue *sprints fixas*, mas priorizamos entregas pequenas e frequentes.  
- As funcionalidades são agrupadas por **milestones** no GitHub.

---

## 📢 Comunicação

- Discussões técnicas → *Issues*  
- Organização e alinhamento rápido → Comentários nos PRs  
- Atualizações e decisões importantes → Documentadas na Wiki ou no diretório `docs/`

---

## ✅ Boas Práticas

- Prefira commits pequenos e bem descritos.  
- Sempre escreva documentação junto com o código.  
- Teste suas alterações antes de enviar PR.  
- Mantenha respeito e colaboração nas discussões.

---

Feito com 💛 pela comunidade brasileira de QA.