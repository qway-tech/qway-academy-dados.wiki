# 📏 Padrões e Convenções — QA₂TS-Brasil

Este documento é um guia rápido de referência sobre os principais padrões e convenções adotados no projeto QA₂TS-Brasil. Para informações mais detalhadas, consulte o [Guia de Contribuição Avançado](Guia-de-Contribuicao-Avancado).

---

## 🌿 Estrutura de Branches

Para garantir um fluxo de trabalho organizado e eficiente, siga o modelo de branches abaixo:

| Branch           | Descrição                               |
| ---------------- | ------------------------------------- |
| `main`           | Código estável e pronto para produção |
| `develop`        | Branch de desenvolvimento integrada   |
| `feature/*`      | Desenvolvimento de novas funcionalidades |
| `bugfix/*`       | Correção de bugs                      |
| `release/*`      | Preparação para lançamentos           |

> Para instruções detalhadas sobre criação e gerenciamento de branches, consulte o [Guia de Contribuição Avançado](Guia-de-Contribuicao-Avancado).

---

## 📝 Convenções de Commits

Use mensagens de commit padronizadas para facilitar o entendimento do histórico. O formato recomendado é:

```
tipo(escopo): descrição breve

corpo opcional
```

### Tipos de commit

| Tipo     | Descrição                              |
| -------- | ------------------------------------ |
| feat     | Nova funcionalidade                   |
| fix      | Correção de bug                      |
| docs     | Alterações na documentação           |
| style    | Formatação, pontuação, espaçamento   |
| refactor | Refatoração sem adicionar ou corrigir funcionalidades |
| test     | Adição ou correção de testes         |
| chore    | Atualizações de tarefas auxiliares   |

**Exemplo de commit:**

```
feat(login): adicionar autenticação via OAuth

Implementa login usando OAuth para melhorar a segurança.
```

> Para mais detalhes sobre fluxo de commits, push e Pull Requests, consulte o [Guia de Contribuição Avançado](Guia-de-Contribuicao-Avancado).

---

## 💻 Padrões de Código

Para manter a consistência e qualidade do código, siga as seguintes práticas:

- Utilize **ESLint** com as regras configuradas no projeto.  
- Formate o código com **Prettier** antes de cada commit.  
- Use **camelCase** para nomes de variáveis e funções.  
- Use **PascalCase** para nomes de classes.  
- Comentários claros e objetivos, preferencialmente em português.  
- Evite código duplicado e mantenha funções com responsabilidade única.  

---

## 💡 Boas Práticas

- Faça commits pequenos e frequentes.  
- Revise seu código antes de submeter Pull Requests.  
- Utilize ferramentas de análise estática para detectar problemas antecipadamente.  
- Comunique-se claramente nas descrições de PRs e issues.  
- Participe das discussões para melhorar o projeto.  

---

## 📚 Links Úteis

- [⚙️ Configuração do Ambiente — QA₂TS-Brasil](04-%E2%80%90-Configura%C3%A7%C3%A3o-do-Ambiente)  
- [Guia de Contribuição Avançado](Guia-de-Contribuicao-Avancado)  

---

*Este documento é mantido pela equipe de desenvolvimento do projeto QA₂TS e está sujeito a atualizações.*
