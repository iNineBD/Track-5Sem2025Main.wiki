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

**Exemplo:**

```ts
import { render, screen } from '@testing-library/vue'
import { setupServer } from 'msw/node'
import { rest } from 'msw'
import UserList from '~/components/UserList.vue'

// Mock da API usando MSW
const server = setupServer(
  rest.get('/api/users', (req, res, ctx) => {
    return res(
      ctx.json([
        { id: 1, name: 'Ali Mohamed' },
        { id: 2, name: 'João Silva' }
      ])
    )
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

test('renders users fetched from API', async () => {
  render(UserList)

  // Aguarda os dados aparecerem na tela
  expect(await screen.findByText('Ali Mohamed')).toBeInTheDocument()
  expect(await screen.findByText('João Silva')).toBeInTheDocument()
})
```

### 💻 Back-End (Nuxt Server/API) - Testes

Este documento apresenta ferramentas recomendadas, boas práticas e exemplos para testes no backend de aplicações Nuxt 3, com foco em APIs e lógica de negócio.

---

#### 🛠️ Ferramentas Recomendadas

- **Vitest** – framework principal de testes.
- **Supertest** – para testar endpoints via chamadas HTTP.
- **@nuxt/test-utils** – suporte nativo para testes de APIs Nuxt.
- **Testcontainers** – para testes com bancos reais (containers).

##### Mocks

- **msw** (Mock Service Worker)
- **nock**
- **sinon**

---

#### ✅ Boas Práticas para Testes Back-End

- Prefira testar APIs reais com chamadas HTTP usando Supertest quando possível.
- Use `setupTest({ server: true })` para habilitar testes das rotas da API (`/server/api/*`).
- Teste regras de negócio integradas com autenticação, banco e serviços externos.
- Garanta isolamento dos testes, utilizando bancos em memória ou truncamento dos dados entre execuções.

---

#### 🔍 Exemplo de Teste de API

```ts
// tests/server/api/user.test.ts
import { setupTest, $fetch } from '@nuxt/test-utils'

await setupTest({ server: true })

test('GET /api/user returns data', async () => {
  const user = await $fetch('/api/user')
  expect(user).toHaveProperty('email')
})

#### 🧪 Rodando os Testes
Para executar todos os testes (unitários, integração e API):

```bash
npm run test
```

**O comando acima cobre:**
- Testes de componentes Vue
- Testes de páginas
- Testes de endpoints da API (/server/api)
- Testes de integração entre composables, stores e backend

#### 📚 Referências
- [Testing Nuxt 3](https://nuxt.com/docs/getting-started/testing)
- [Vitest Docs](https://vitest.dev/)
- [Vue Test Utils](https://test-utils.vuejs.org/)
- [Cypress](https://www.cypress.io/)
- [Testcontainers](https://www.testcontainers.org/)
- [GoMock](https://github.com/golang/mock) – geração de mocks.
