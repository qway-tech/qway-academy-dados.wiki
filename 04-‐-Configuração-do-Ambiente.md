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