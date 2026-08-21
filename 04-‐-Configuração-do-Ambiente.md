# ⚙️ Configuração do Ambiente

Este guia explica como **configurar o ambiente local** para contribuir com a **QWay Academy**.  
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
git clone https://github.com/qway-tech/qway-academy-apps.git
cd qway-academy-apps
```

Se for contribuir, faça o **fork** antes e clone seu fork:

```bash
git clone https://github.com/<seu-usuario>/qway-academy-apps.git
cd qway-academy-apps
```

---

## 📦 Instalando Dependências

Instale **todas as dependências** (raiz + frontend + backend) com um único comando:

```bash
npm run setup
```

> Alternativa equivalente: `npm run bootstrap` (usa `npm install` em vez de `npm ci`).

---

## 🔑 Configuração de Variáveis de Ambiente

O projeto utiliza variáveis para configurar autenticação e outras integrações.  
Copie o arquivo de exemplo do **frontend**:

```bash
cp apps/plataforma/frontend/.env.example apps/plataforma/frontend/.env.local
```

Abra `apps/plataforma/frontend/.env.local` e configure:

| Variável | Descrição |
|----------|-----------|
| `VITE_GITHUB_CLIENT_ID` | ID do cliente OAuth do GitHub. |
| `VITE_API_BASE_URL` | URL base da API (ex.: `http://localhost:3000` em desenvolvimento). |

> 🔐 **Importante:** nunca commite arquivos `.env.local` no repositório. Eles estão listados no `.gitignore`.

---

## ▶️ Executando em Modo Desenvolvimento

Para iniciar **frontend** e **backend** juntos a partir da raiz:

```bash
npm run dev
```

Aplicações em execução:
- **Frontend**: http://localhost:5173  
- **Backend (API)**: http://localhost:3000

---

## 🧪 Executando Testes

O frontend utiliza **Jest** + **React Testing Library** + **MSW**.

- Rodar todos os testes:

```bash
npm test
```

- Rodar em modo observação:

```bash
npm run test:watch
```

- (Se precisar limpar o cache do Jest):

```bash
npx jest --clearCache
```

---

## 🎨 Lint e Formatação

Verificação de estilo (**ESLint**) e formatação (**Prettier**) centralizadas na raiz.

- Lint (frontend + backend):

```bash
npm run lint
```

- Lint com correção automática:

```bash
npm run lint:fix
```

- Formatar código:

```bash
npm run format
```

---

## 🏗️ Build de Produção

Gerar build do frontend e compilar o backend:

```bash
npm run build
```

Pré-visualizar o build do frontend:

```bash
npm run preview
```

---

## ✅ Checklist do Primeiro Uso

1) `npm run setup`  
2) Criar `apps/plataforma/frontend/.env.local`  
3) `npm run dev`  
4) Acessar `http://localhost:5173`

---

## 🆘 Solução de Problemas

- **Versão do Node incompatível** → use `nvm use` para ativar a 20.x.  
- **Portas em uso** → altere `VITE_PORT` no `.env.local` ou libere `5173`/`3000`.  
- **Erros de lint** → rode `npm run lint:fix` e ajuste o restante manualmente.  
- **Testes falhando inesperadamente** → `npx jest --clearCache` e depois `npm test`.  
- **Dependências faltando** → reexecute `npm run setup`.

---

## 📚 Recursos Úteis

- [Processo de Trabalho](01-%E2%80%90-Processo-de-Trabalho) — Como colaboramos no projeto.  
- [Arquitetura](02-%E2%80%90-Arquitetura) — Visão geral de componentes e integrações.  
- [Solução Técnica](03-%E2%80%90-Solu%C3%A7%C3%A3o-T%C3%A9cnica) — Stack e padrões adotados.

---

Dúvidas? Abra uma **Issue** e marque com `question`.

**Feito com 💛 pela comunidade QWay.**