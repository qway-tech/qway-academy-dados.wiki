# ⚙️ Configuração do Ambiente — QA₂TS-Brasil

Este guia explica como **configurar o ambiente local** para contribuir com o **QA₂TS-Brasil**.  
Ao final, você será capaz de executar a aplicação em modo desenvolvimento, rodar testes e preparar builds para produção.

---

## 📋 Pré-requisitos

Antes de começar, instale as seguintes ferramentas:

| Ferramenta | Versão recomendada | Observações |
|------------|-------------------|-------------|
| [Node.js](https://nodejs.org/) | 20.x LTS | Inclui `npm`. |
| [Git](https://git-scm.com/) | 2.40+ | Necessário para clonar o repositório e contribuir. |
| [Visual Studio Code](https://code.visualstudio.com/) | Última | Editor recomendado (com extensões). |
| [GitHub CLI](https://cli.github.com/) *(opcional)* | — | Para autenticação e operações via terminal. |

> 💡 **Dica:** use o [nvm](https://github.com/nvm-sh/nvm) para gerenciar múltiplas versões do Node.js.

---

## 📂 Clonando o Repositório

No terminal, execute:

```bash
git clone https://github.com/qway-tech/qa2ts-brasil.git
cd qa2ts-brasil
```

Se for contribuir, faça o **fork** antes e clone seu fork:

```bash
git clone https://github.com/<seu-usuario>/qa2ts-brasil.git
cd qa2ts-brasil
```

---

## 📦 Instalando Dependências

Instale todas as dependências do projeto:

```bash
npm install
```

---

## 🔑 Configuração de Variáveis de Ambiente

O projeto utiliza variáveis para configurar autenticação e outras integrações.  
Copie o arquivo de exemplo `.env.example` para `.env.local`:

```bash
cp .env.example .env.local
```

Abra o `.env.local` e configure:

| Variável | Descrição |
|----------|-----------|
| `VITE_GITHUB_CLIENT_ID` | ID do cliente OAuth do GitHub. |
| `VITE_API_BASE_URL` | URL base da API (quando backend estiver ativo). |

> 🔐 **Importante:** nunca commite arquivos `.env.local` no repositório. Eles estão listados no `.gitignore`.

---

## ▶️ Executando em Modo Desenvolvimento

Para iniciar o servidor local com **Vite**:

```bash
npm run dev
```

O projeto estará disponível em:  
**http://localhost:5173**

---

## 🧪 Executando Testes

O projeto utiliza **Jest** + **React Testing Library** + **MSW**.

Para rodar todos os testes:

```bash
npm test
```

Para rodar testes em modo observação contínua:

```bash
npm run test:watch
```

---

## 🎨 Lint e Formatação

Padrões de código são verificados com **ESLint** e **Prettier**.

Rodar o lint:

```bash
npm run lint
```

Corrigir problemas automaticamente:

```bash
npm run lint:fix
```

Formatar código:

```bash
npm run format
```

---

## 🏗️ Build de Produção

Gerar build otimizado:

```bash
npm run build
```

Pré-visualizar o build:

```bash
npm run preview
```

---

## 📚 Recursos Úteis

- [Processo de Trabalho](01-%E2%80%90-Processo-de-Trabalho) — Como contribuímos no projeto.  
- [Arquitetura](02-%E2%80%90-Arquitetura) — Visão geral dos componentes e integrações.  
- [Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica) — Stack e padrões adotados.

---

Feito com 💛 pela comunidade brasileira de QA.