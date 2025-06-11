## 🎯 Objective

Este documento tem como objetivo explicar o processo de **rastreamento de requisitos (Req Track)**, uma estratégia crucial para garantir que todos os requisitos definidos durante o planejamento do projeto sejam adequadamente seguidos e implementados no código. Utilizando uma integração entre **Jira** e **GitHub**, conseguimos garantir a rastreabilidade dos requisitos de forma eficiente, facilitando a gestão de tarefas, comunicação entre equipes e a visibilidade do progresso do projeto.

## 🧩 Summary

* 🎯 <a href="#objective">Objective</a>
* 🔗 <a href="#requisitos">Requisitos</a>
* 🧩 <a href="#importancia-da-rastreabilidade">Importância da Rastreabilidade</a>
* ⚙️ <a href="#como-funciona-o-processo">Como Funciona o Processo</a>
* ✅ <a href="#boas-praticas">Boas Práticas</a>
* 📚 <a href="#referencias">Referências</a>

---

## 🔗 Requisitos

Os requisitos definidos pela **Product Owner (P.O.)** em colaboração com o cliente estão detalhados nos seguintes links:

* [[Requisitos no Repositório](https://github.com/iNineBD/Track-5Sem2025Main?tab=readme-ov-file#-functional-requirements)](https://github.com/iNineBD/Track-5Sem2025Main?tab=readme-ov-file#-functional-requirements)
* [[Wiki com Requisitos Funcionais e Não Funcionais Detalhados](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Product-Documentation#4-requisitos-funcionais-e-n%C3%A3o-funcionais)](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Product-Documentation#4-requisitos-funcionais-e-n%C3%A3o-funcionais)

Esses requisitos são a base para o desenvolvimento e precisam ser rastreados e relacionados diretamente com o código implementado, garantindo que cada mudança no sistema esteja alinhada com as expectativas do cliente.

---

## 🧩 Importância da Rastreabilidade

### O que é Rastreabilidade de Requisitos?

Rastreabilidade de requisitos é o processo de garantir que todas as mudanças no sistema estejam relacionadas a um requisito específico que foi definido e priorizado. Isso significa que, durante o ciclo de vida do projeto, podemos rastrear e verificar se todos os requisitos foram implementados e testados corretamente.

A **rastreabilidade de requisitos** no desenvolvimento de software oferece vários benefícios, entre eles:

* **Visibilidade clara**: Sabemos exatamente qual código corresponde a qual requisito.
* **Facilidade de auditoria**: Em caso de necessidade de revisões, podemos identificar facilmente as mudanças feitas e como elas atendem aos requisitos definidos.
* **Acompanhamento do progresso**: Durante o desenvolvimento, podemos acompanhar se todos os requisitos estão sendo atendidos à medida que o código é implementado.
* **Melhor comunicação entre equipes**: A rastreabilidade facilita a colaboração entre as equipes de desenvolvimento, QA, DevOps e a P.O., já que todos sabem onde encontrar as informações relacionadas a um requisito específico.

### Por que é Essencial para o Time de Desenvolvimento?

Para o time de desenvolvimento, a rastreabilidade de requisitos não é apenas uma prática recomendada, mas uma **necessidade**. Ela garante que as funcionalidades estão sendo entregues conforme o esperado, minimizando o risco de erros e mudanças inesperadas no sistema. Além disso, fornece uma maneira de rastrear e documentar como o sistema evolui, o que é fundamental para manutenção futura.

---

## ⚙️ Como Funciona o Processo

![image](https://github.com/user-attachments/assets/c271da1b-c64c-406d-a71a-a31c03d6ee8d)

A **integração entre Jira e GitHub** facilita o processo de rastreamento de requisitos. O fluxo de trabalho funciona da seguinte maneira:

### 1. **Definição dos Requisitos no Jira**

Os requisitos são inicialmente definidos, desses requisitos surge o nosso Backlog, no **Jira** o Backlog é dividido em Épicos e então em **issues** (tarefas, bugs, funcionalidades, etc.), mantendo uma divisão e organização clara. Cada issue recebe um **código único** no formato **TRK-{código}**, onde `{código}` é o identificador da tarefa ou requisito.

### 2. **Criação de Branches e Commits no GitHub**

Sempre que um requisito for iniciado, o desenvolvedor cria uma **branch** no GitHub utilizando o mesmo código da **issue do Jira**. A convenção de nomeação da branch é:

```
TRK-{código}-nome-da-feature
```

Os commits dentro dessa branch também seguem o mesmo padrão de nomenclatura:

```
TRK-{código} - [Tipo] Descrição da alteração
```

Exemplo de commit:

```
TRK-1234 - [Feature] Implementando funcionalidade de login
```

### 3. **Automação de Fluxo entre Jira e GitHub**

O **Jira** e o **GitHub** estão integrados de forma que, ao fazer commits e abrir Pull Requests (PRs), o sistema automaticamente vincula as alterações à issue correspondente. Isso permite um acompanhamento em tempo real de quais requisitos foram atendidos.

### 4. **Revisão e Aprovação**

Antes de qualquer alteração ser implementada no código-base principal, o PR (Pull Request) precisa ser revisado. Durante a revisão, o código será verificado para garantir que os requisitos foram atendidos e que a implementação está alinhada com os critérios definidos no Jira.

### 5. **Fechamento da Issue**

Uma vez que a tarefa foi concluída e aprovada, a **issue no Jira** é fechada. Isso indica que o requisito foi implementado com sucesso no código.

---

## ✅ Boas Práticas

Para garantir que o processo de rastreamento de requisitos seja eficiente e eficaz, siga as seguintes boas práticas:

### 1. **Consistência no Padrão de Nomenclatura**

O padrão de nomenclatura de **branches** e **commits** é fundamental para garantir a rastreabilidade. Sempre use o código da issue no início da branch e do commit, como descrito acima. Isso facilita a visualização do histórico e a busca por mudanças específicas relacionadas a um requisito.

### 2. **Documentação Clara no Commit**

Ao fazer um commit, sempre adicione uma descrição clara sobre o que foi alterado, por que a mudança foi necessária e qual requisito foi atendido. Isso ajuda a equipe a entender rapidamente a intenção de cada mudança no código.

### 3. **Revisões de Código Regulares**

As revisões de código não apenas garantem a qualidade do código, mas também verificam se os requisitos foram atendidos corretamente. Certifique-se de que cada PR esteja vinculado a uma issue no Jira.

### 4. **Mantenha o Jira Atualizado**

Sempre que um commit ou PR for feito, certifique-se de que o Jira esteja atualizado com o status da issue. Isso permite um acompanhamento eficiente do progresso do projeto.

### 5. **Planejamento de Releases**

Ao planejar releases, agrupe os requisitos por funcionalidades ou módulos específicos, e garanta que todos os commits e branches relacionados a um requisito específico estejam prontos e validados antes de integrar no branch principal.

---

## 📚 Referências

* [[Requisitos no Repositório](https://github.com/iNineBD/Track-5Sem2025Main?tab=readme-ov-file#-functional-requirements)](https://github.com/iNineBD/Track-5Sem2025Main?tab=readme-ov-file#-functional-requirements)
* [[Wiki de Documentação do Produto](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Product-Documentation#4-requisitos-funcionais-e-n%C3%A3o-funcionais)](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Product-Documentation#4-requisitos-funcionais-e-n%C3%A3o-funcionais)
* [[Documentação do Jira](https://www.atlassian.com/software/jira)](https://www.atlassian.com/software/jira)
* [[Documentação do GitHub](https://docs.github.com/en/github)](https://docs.github.com/en/github)
