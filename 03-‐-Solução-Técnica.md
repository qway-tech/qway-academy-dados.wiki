# 🛠️ Solução Técnica

Este documento descreve as **tecnologias, frameworks, ferramentas e padrões** adotados para implementar a plataforma **QWay Academy**, garantindo consistência, escalabilidade e facilidade de contribuição.

---

## 🎯 Objetivos da Solução Técnica

- Definir um **stack tecnológico claro** e fácil de manter.  
- Garantir **padronização** para contribuições open-source consistentes.  
- Utilizar **ferramentas open-source** sempre que possível.  
- Permitir **evolução incremental** da solução sem comprometer estabilidade.  

---

## 📐 Stack Tecnológico Atual (MVP)

| Camada / Área              | Tecnologia / Ferramenta | Observações |
|----------------------------|-------------------------|-------------|
| **Frontend**               | React + TypeScript + Vite | SPA responsiva e acessível. |
|                            | Jest + React Testing Library + MSW | Testes unitários, de componentes e mocks de API. |
| **Backend** *(planejado)*  | Node.js (Express) + TypeScript | API REST para autenticação, quizzes e certificados. |
| **Persistência** *(MVP)*   | Arquivos `.json` versionados no GitHub | Armazenamento de questões, gabaritos e resultados. |
| **Autenticação**           | GitHub OAuth 2.0 + PKCE | Login seguro vinculado ao histórico do usuário. |
| **Infraestrutura**         | Vercel (frontend) + Railway/Render (backend) | Hospedagem e deploy contínuo. |
| **CI/CD**                  | GitHub Actions | Testes automatizados, build e deploy. |
| **Versionamento**          | Git + GitHub | Fluxo baseado em *Pull Requests*. |
| **Monitoramento / Logs** *(planejado)* | Logtail, Grafana ou Prometheus | Acompanhamento de métricas e erros. |

> Para entender como esses componentes se relacionam, consulte a página de [Arquitetura](02-%E2%80%90-Arquitetura).

---

## 🔄 Fluxo de Desenvolvimento

1. **Fork do repositório** → contribuidor cria seu próprio fork.  
2. **Branch de funcionalidade** → `tipo/slug-curto` (ex.: `feature/quiz-automacao`).  
3. **Pull Request** com escopo, instruções de teste e impactos documentados.  
4. **Revisão por pares** → mínimo de 1 aprovador (2 para mudanças críticas).  
5. **Merge** na `main` após aprovação e todos os testes passarem no CI.

> O fluxo completo está descrito no [Processo de Trabalho](01-%E2%80%90-Processo-de-Trabalho).

---

## 📜 Padrões e Boas Práticas

- **Padrão de código** definido via ESLint + Prettier (JavaScript/TypeScript).  
- **Commits semânticos** seguindo o padrão *Conventional Commits*.  
- **Testes automatizados obrigatórios** para novas features e correções.  
- **Documentação atualizada** junto a cada mudança no código.  

---

## 🧪 Estratégia de Testes

- **Unitários / Componentes** → React Testing Library + Jest.  
- **Mocks de API** → MSW (Mock Service Worker).  
- **Integração leve** → Testes com mocks de dados e simulação de interações.  
- **Acessibilidade** → `jest-axe` para checagem automatizada.  
- **E2E (planejado)** → Playwright ou Cypress para fluxos críticos (login, quiz, emissão de certificado).

---

## 🔐 Segurança Técnica

- **Rate limiting** para prevenir abuso da API.  
- **Validação e sanitização** de dados de entrada.  
- Armazenamento seguro de segredos via **GitHub Secrets**.  
- **Criptografia** para dados sensíveis.  

---

## 📌 Próximos Passos Técnicos

- Implementar backend mínimo com **Node.js + Express**.  
- Criar endpoints para login, quizzes e emissão de certificados.  
- Definir formato final dos arquivos `.json` e estrutura de pastas.  
- Configurar pipelines de CI/CD no **GitHub Actions**.  

---

Dúvidas? Abra uma **Issue** e marque com `question`.

**Feito com 💛 pela comunidade QWay.**