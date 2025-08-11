# Guia de Contribuição Avançado

Bem-vindo ao Guia de Contribuição Avançado do projeto QA₂TS-Brasil. Este documento tem como objetivo auxiliar colaboradores que desejam aprofundar seus conhecimentos e contribuir de forma mais eficiente e estruturada para o projeto.

## Índice

- [Configuração do Ambiente](#configuração-do-ambiente)
- [Fluxo de Trabalho Git Avançado](#fluxo-de-trabalho-git-avançado)
- [Padrões de Código e Estilo](#padrões-de-código-e-estilo)
- [Testes Automatizados](#testes-automatizados)
- [Documentação](#documentação)
- [Boas Práticas](#boas-práticas)
- [Observações Finais](#observações-finais)

---

## Configuração do Ambiente

Os detalhes completos de configuração do ambiente estão documentados na página:

➡️ [Configuração do Ambiente — QA₂TS-Brasil](04-%E2%80%90-Configura%C3%A7%C3%A3o-do-Ambiente)

Antes de prosseguir com contribuições avançadas, leia essa página para garantir que:

- Todas as dependências estejam instaladas corretamente
- As variáveis de ambiente estejam configuradas conforme o projeto
- As versões de ferramentas recomendadas sejam compatíveis

---

## Fluxo de Trabalho Git Avançado

Para manter a organização e qualidade do código, siga o fluxo de trabalho Git descrito:

1. **Branching Model**  
   - `main`: branch principal, código estável para produção  
   - `develop`: branch de desenvolvimento integrada  
   - `feature/*`: branches para novas funcionalidades  
   - `bugfix/*`: branches para correção de bugs  
   - `release/*`: branches para preparação de releases

2. **Criar uma Branch de Funcionalidade**

   ```plaintext
   git checkout develop
   git pull origin develop
   git checkout -b feature/nome-da-funcionalidade
   ```

3. **Commit e Push**

   Use mensagens de commit padronizadas seguindo o formato:

   ```
   tipo(escopo): descrição breve

   corpo opcional
   ```

   Exemplos de tipos:

   | Tipo     | Descrição                        |
   |----------|---------------------------------|
   | feat     | Nova funcionalidade              |
   | fix      | Correção de bug                 |
   | docs     | Alterações na documentação      |
   | style    | Formatação, falta de ponto e vírgula, etc. |
   | refactor | Refatoração sem adição nem correção |
   | test     | Adição ou correção de testes    |
   | chore    | Atualização de tarefas auxiliares |

4. **Pull Request**

   - Faça o push da branch:

     ```plaintext
     git push origin feature/nome-da-funcionalidade
     ```

   - Abra um Pull Request (PR) para a branch `develop`  
   - Descreva as mudanças e referencie issues relacionadas  
   - Aguarde revisão e aprovação

---

## Padrões de Código e Estilo

Para garantir a consistência do código, siga os padrões abaixo:

- Utilize **ESLint** com as regras configuradas no projeto  
- Formate o código com **Prettier** antes de cada commit  
- Nomes de variáveis e funções devem estar em camelCase  
- Classes devem usar PascalCase  
- Comentários devem ser claros e objetivos, preferencialmente em português

---

## Testes Automatizados

O projeto utiliza testes automatizados para garantir a qualidade do código.

- **Framework**: Jest  
- **Localização dos testes**: dentro da pasta `__tests__` ou arquivos com `.test.js`  
- **Rodar os testes**:

  ```plaintext
  npm test
  ```

- **Cobertura de testes**: Mantenha cobertura mínima de 80% para novas funcionalidades  
- **Escreva testes para**:  
  - Funções críticas  
  - Novas funcionalidades  
  - Correções de bugs

---

## Documentação

Manter a documentação atualizada é fundamental:

- Documente novas funcionalidades no arquivo `README.md` ou na Wiki  
- Use exemplos de código sempre que possível  
- Atualize diagramas e fluxogramas conforme necessário  
- Para documentação técnica, utilize comentários JSDoc

---

## Boas Práticas

- Faça commits pequenos e frequentes  
- Revise seu código antes de submeter PR  
- Utilize ferramentas de análise estática para detectar problemas antecipadamente  
- Comunique-se claramente nas descrições de PR e issues  
- Participe das discussões para melhorar o projeto

---

## Observações Finais

Contribuir para o QA₂TS é uma oportunidade para crescer profissionalmente e colaborar com uma comunidade ativa. Siga este guia para garantir que suas contribuições sejam integradas com qualidade e eficiência.

Obrigado por contribuir!

---

*Este documento é mantido pela equipe de desenvolvimento do projeto QA₂TS e está sujeito a atualizações.*
