# 📦 Testes de Integração - Pacote Service (Nuxt 3)

Este documento descreve as diretrizes para a implementação de testes de integração no pacote `service`, incluindo responsabilidades, boas práticas, ferramentas recomendadas e exemplos práticos, com foco em aplicações Nuxt 3.

---

## 👥 Responsabilidades e Boas Práticas

### ✅ Quem deve implementar
Desenvolvedores responsáveis pelas funcionalidades que envolvem regras de negócio devem também implementar os testes de integração relacionados, sempre que houver pontos de integração relevantes (ex: APIs, banco de dados, serviços externos).

⚠️ **Observação:** A responsabilidade pelos testes não é exclusiva da equipe de QA. O próprio desenvolvedor deve garantir que as integrações estejam cobertas por testes.

### ⏱️ Quando implementar

#### 🖼️ Front-End
Recomenda-se escrever testes de integração nos seguintes cenários:
- Comunicação com APIs (`$fetch`, `useFetch`, `useAsyncData`, etc).
- Fluxos críticos de navegação ou uso (ex: login, checkout, envio de formulário).

#### 🔧 Back-End (Server Side Nuxt)
Recomenda-se escrever testes de integração nos seguintes cenários:
- A funcionalidade envolve múltiplas camadas: endpoint → service → database.
- Fluxos dependem de regras complexas de negócio.

---

## 🛠️ Como implementar

### 🖥️ Front-End (Nuxt 3)

**Ferramentas recomendadas:**
- [Vue Test Utils](https://test-utils.vuejs.org/) + [Vitest](https://vitest.dev/) (integração oficial via Nuxt)
- [@nuxt/test-utils](https://nuxt.com/docs/getting-started/testing#unit-tests) – utilitário oficial para testar páginas, componentes e APIs locais.
- [Cypress](https://www.cypress.io/) – testes E2E (end-to-end)

**Boas práticas:**
- Use `setupTest()` do Nuxt para configurar o ambiente antes dos testes.
- Use `render()` do Vue Test Utils para montar páginas/componentes.
- Prefira `msw` para mockar chamadas HTTP.
- Valide efeitos visíveis e mudanças no estado global (`useState`, `useAuth`, etc).

### 💻 Back-End (Golang)

**Ferramentas recomendadas:**
- [testing](https://pkg.go.dev/testing/) – pacote nativo de testes do Go.
- [httptest](https://pkg.go.dev/net/http/httptest/) – criação de servidores HTTP mockados.
- [testify](https://github.com/stretchr/testify) – assertions e mocks.
- [sqlmock](https://github.com/DATA-DOG/go-sqlmock) – simular interações com bancos de dados SQL.
- [dockertest](https://github.com/ory/dockertest) – testes reais com containers de banco.

**Boas práticas:**
- Teste suas rotas utilizando httptest.NewRequest e httptest.NewRecorder.
- Prefira usar dockertest ou sqlmock para isolar o banco.
- Crie arquivos _test.go separados por camada (ex: service_test.go, handler_test.go).

#### 🧪 Rodando os Testes
Para executar todos os testes (unitários, integração e API):

##### Nuxt (front-end)
```bash
npm run test
```

##### Golang (back-end)
```bash
go test ./... -v
```

#### 📚 Referências
- [Testing Nuxt 3](https://nuxt.com/docs/getting-started/testing)
- [Vitest](https://vitest.dev/)
- [MSW](https://mswjs.io/)
- [Golang Testing](https://golang.org/pkg/testing/)
- [Testify](https://github.com/stretchr/testify)
- [SQLMock](https://github.com/DATA-DOG/go-sqlmock)
- [DockerTest](https://github.com/ory/dockertest)
