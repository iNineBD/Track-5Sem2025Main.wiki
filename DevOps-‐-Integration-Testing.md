# Testes de Integração

### 1. Diferença entre Teste Unitário e Teste de Integração

| Tipo de Teste        | O que testa                                              | Tipo de método       | Exemplo prático                          |
|----------------------|----------------------------------------------------------|----------------------|------------------------------------------|
| **Teste Unitário**   | Um método **isolado e simples**                          | Método **puro**      | `formatarData()`, `validarSenha()`, `soma()` |
| **Teste de Integração** | Um ou mais métodos **complexos** que se conectam a outros componentes | Método **integrado** | `login()`, `buscarDadosAPI()`, `salvarPedido()` |

#### Teste Unitário
- Testa **apenas uma unidade isolada** de código.
- Não acessa banco de dados, API, navegador ou DOM.
- É rápido, previsível e fácil de manter.

##### Exemplo:
```ts
function isEven(n: number): boolean {
  return n % 2 === 0;
}
```

#### Teste de Integração
- Valida a integração entre múltiplos métodos e componentes.
- Pode envolver chamadas à API, banco de dados, navegador ou interações entre camadas.
- Simula cenários mais reais do sistema.

##### Exemplo:
```ts
// login.go (teste com Selenium)
// Testa: renderização da tela de login + preenchimento de formulário + envio + redirecionamento
}
```

### 2. O que é um Método?
- Um método é uma função que pertence a uma classe ou objeto e representa uma ação ou comportamento (ex: Login(), CreateUser()).
- Em testes de integração, testar um método significa garantir que essa ação funcione corretamente em todo o fluxo integrado, envolvendo front-end, back-end e banco, por exemplo.

### 3. Teste de Integração Deve Testar Métodos
- O foco do teste de integração é validar métodos reais do sistema, verificando se eles funcionam corretamente em conjunto.
- Isso inclui métodos que executam ações completas, como autenticar, buscar dados, criar registros, navegar entre páginas.

### 4. Tecnologia Específica para Teste de Integração
- Para garantir eficácia e automação, deve-se usar ferramentas específicas de testes de integração.
- No seu caso, conforme solicitado, a ferramenta escolhida é o [Selenium](https://www.selenium.dev/), que simula interações reais do usuário no navegador.

### 5. Responsabilidade de Aplicação do Teste
- Os testes de integração devem ser aplicados preferencialmente por um profissional de QA ou um desenvolvedor designado com conhecimento em testes.
- Isso assegura que os testes sejam completos, claros e mantenham a qualidade do sistema.

### 6. Momento de Criação do Teste
- O teste de integração deve ser criado antes da Sprint ou no início dela, durante o planejamento da user story ou da funcionalidade.
- Isso permite que os testes guiem o desenvolvimento e validem o que está sendo construído.

### 7. Momento de Execução do Teste
- O teste deve ser executado durante toda a Sprint.
- Executar o teste apenas no final da Sprint é arriscado, pois erros ou problemas podem ser descobertos tardiamente, atrasando entregas.
- O teste de integração serve para identificar problemas cedo e garantir qualidade contínua.

### 8. Referências
- Selenium: https://www.selenium.dev/

<br/>

<img src="https://img.shields.io/badge/-Selenium-black?style=flat-square&logo=selenium"/>
<img src="https://img.shields.io/badge/-Go-black?style=flat-square&logo=go"/>