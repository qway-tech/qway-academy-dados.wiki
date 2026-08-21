# 🧭 Estrutura das Trilhas e Arquitetura Técnica

Este documento apresenta:

1. **Estrutura das Trilhas de Formação e Certificação** — visão de negócio, organizada por tipos de trilha e módulos.
2. **Arquitetura Técnica do Repositório** — visão técnica, mostrando como o projeto está estruturado em termos de código, pastas e arquivos.

---

## 1️⃣ Estrutura das Trilhas de Formação

A formação do projeto **QWay Academy** é organizada em três grandes frentes:

| Tipo                        | Foco Principal                            | Equivalente ISTQB                              |
|-----------------------------|--------------------------------------------|-----------------------------------------------|
| 📗 Fundamentos              | Conceitos essenciais de QA e Testes        | Core – Foundation Level (CTFL v4.0)           |
| 🔧 Especializações Técnicas | Temas específicos e habilidades práticas   | Advanced Level e Specialist                   |
| 🏛 Estratégia e Liderança   | Gestão da Qualidade, Métricas, Liderança   | Expert Level e Advanced Test Manager          |

Cada **trilha** contém um conjunto de **módulos**, compostos por **capítulos**, quizzes automatizados e avaliações práticas revisadas pela comunidade.

---

### 📗 Trilha de Fundamentos

> Para iniciantes e profissionais em transição de carreira

**Módulo: Fundamentos de QA e Testes de Software**  
Baseada no syllabus CTFL v4.0, adaptada à realidade brasileira:

- Introdução ao QA, Garantia da Qualidade e Testes de Software
- Objetivos, princípios e terminologia fundamental
- Ciclo de vida do desenvolvimento e dos testes
- Tipos, níveis e classificações de teste
- Técnicas (caixa-preta, caixa-branca e baseadas em experiência)
- Comunicação de defeitos, triagem e rastreabilidade
- Processo estruturado de testes e aplicação prática

📜 **Certificação pública gratuita ao final da trilha.**

---

### 🔧 Trilha de Especializações Técnicas

> Para quem deseja aprofundar habilidades técnicas específicas de QA

**Módulo: Automação de Testes Web e API**
- Fundamentos de automação
- Selenium WebDriver, TestNG, Cypress
- Postman, Newman e scripts de API REST
- Page Object Model (POM) e boas práticas
- Integração em pipelines de CI/CD

**Módulo: Testes de Performance e Segurança**
- Apache JMeter: simulações de carga e stress
- OWASP ZAP e Burp Suite: segurança em aplicações web
- Métricas de performance e resposta
- Testes em homologação e produção com controle de risco

**Módulo: Testes Ágeis e Integração Contínua**
- Agile Testing Quadrants
- TDD, BDD e Specification by Example
- Estratégias de testes em Scrum e Kanban
- Jenkins, GitHub Actions, GitLab CI/CD
- Colaboração entre Devs, QAs, POs

---

### 🏛 Trilha de Estratégia e Liderança

> Para profissionais que desejam atuar com visão sistêmica e impacto organizacional

**Módulo: Gestão da Qualidade e Métricas**
- QA, QC e Testes: diferenças e complementos
- Métricas de processo e produto
- KPIs, SLAs, SLOs e dashboards de qualidade
- Auditorias, rastreabilidade e melhoria contínua

**Módulo: Liderança Técnica e Comunicação Estratégica**
- Técnicas de mentoria e liderança em QA
- Comunicação entre equipes técnicas e não técnicas
- Gestão de conflitos e influência cultural
- Posicionamento como referência técnica

---

## 2️⃣ Arquitetura Técnica do Repositório

A seguir, a estrutura técnica do projeto (**excluindo** `node_modules`, `dist`, `build` e `.git`):

```plaintext
.
├── .github
│   └── ISSUE_TEMPLATE
│       ├── acessibilidade.yml
│       ├── apoio-institucional.yml
│       ├── bug.yml
│       ├── candidatura-colaborador.yml
│       ├── config.yml
│       ├── documentacao.yml
│       ├── governanca.yml
│       ├── melhoria.yml
│       ├── novo-quiz.yml
│       ├── rfc.yml
│       ├── seguranca.yml
│       ├── sugestao-geral.yml
│       ├── sugestao-modulo.yml
│       └── tarefa-tecnica.yml
├── apps
│   └── plataforma
│       ├── backend
│       │   ├── .env
│       │   ├── .env.example
│       │   ├── eslint.config.js
│       │   ├── package.json
│       │   └── src
│       │       └── index.ts
│       └── frontend
│           ├── __mocks__
│           ├── .eslintrc.cjs
│           ├── package.json
│           ├── public
│           ├── src
│           │   ├── __tests__
│           │   ├── assets
│           │   ├── components
│           │   ├── config
│           │   ├── context
│           │   ├── features
│           │   ├── layouts
│           │   ├── lib
│           │   ├── pages
│           │   ├── styles
│           │   ├── test-utils
│           │   └── types
│           ├── tailwind.config.js
│           └── vite.config.ts
├── assets
│   └── images
├── docs
├── recursos
│   ├── apresentacoes
│   ├── guias
│   ├── normas
│   ├── outros
│   ├── syllabus
│   └── templates
├── trilhas
│   ├── t01
│   │   └── m01
│   │       ├── c01 ... c11
│   │       └── configuracoes.json
│   └── t99
│       └── m99
│           └── c99
└── usuarios
    └── @exemplo
```
---

Dúvidas? Abra uma **Issue** e marque com `question`.

**Feito com 💛 pela comunidade QWay.**