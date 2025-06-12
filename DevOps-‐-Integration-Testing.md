# 📦 Testes de Integração - Pacote Service (Nuxt 3)

Este documento descreve as diretrizes para a implementação de testes de integração no pacote `service`, incluindo responsabilidades, boas práticas, ferramentas recomendadas e exemplos práticos, com foco em aplicações Nuxt 3 (front-end) e Go (back-end).

---

## 👥 Responsabilidades e Boas Práticas

### ✅ Quem deve implementar

Desenvolvedores responsáveis pelas funcionalidades que envolvem regras de negócio devem também implementar os testes de integração relacionados, sempre que houver pontos de integração relevantes (ex: APIs, banco de dados, serviços externos).

⚠️ **Importante:** O próprio desenvolvedor deve garantir que as integrações estejam cobertas por testes.

### ⏱️ Quando implementar

#### 🖼️ Front-End

Recomenda-se escrever testes de integração nos seguintes cenários:

* Fluxos críticos de navegação ou uso (ex: login, checkout, envio de formulário), com comunicação com APIs (`$fetch`, `useFetch`, `useAsyncData`, etc).

#### 🔧 Back-End (Golang)

Recomenda-se escrever testes de integração quando:

* A funcionalidade envolve múltiplas camadas (ex: controller → service → banco de dados).
* Há lógica de negócio relevante sendo aplicada.
* A resposta da API depende de dados reais no banco.

---

## 🛠️ Como implementar

### 🖥️ Front-End (Nuxt 3)

**Ferramentas:**

* [Vue Test Utils](https://test-utils.vuejs.org/) + [Vitest](https://vitest.dev/)
* [@nuxt/test-utils](https://nuxt.com/docs/getting-started/testing#unit-tests)
* [Cypress](https://www.cypress.io/) – para testes E2E

**Boas práticas:**

* Use `setupTest()` do Nuxt para configurar o ambiente.
* Use `render()` do Vue Test Utils para montar páginas/componentes.
* Utilize `msw` para simular respostas de APIs.
* Valide mudanças visíveis e estado global (`useState`, `useAuth`, etc).

**Exemplo:**

```ts
import { setup, createPage } from '@nuxt/test-utils/e2e'
import { describe, it, expect } from 'vitest'

describe('login page', async () => {
  await setup({
    host: 'http://localhost:8787',
  })

  it('displays the email and password fields', async () => {
    const page = await createPage('/login')
    expect(await page.getByTestId('email').isVisible()).toBe(true)
    expect(await page.getByTestId('password').isVisible()).toBe(true)
  })
})
```

### 💻 Back-End (Golang)

**Ferramentas:**
- [testing](https://pkg.go.dev/testing/) – pacote nativo do Go
- [testify](https://github.com/stretchr/testify) – assertions e mocks (quando necessário)

**Boas práticas:**
- Use banco de dados real de desenvolvimento/teste (via ConnectDB()).
- Estruture os testes por camada: service_test.go, handler_test.go, etc.
- Prepare dados de entrada manualmente, testando os fluxos completos (sem mock de DB).

**Conexão com o banco:**
```go
func init() {
    database.ConnectDB()
}
```

**Exemplo de estrutura:**

```go
func TestExampleService(t *testing.T) {
    IDProject := int64(123)
    data1 := "2024-01-01"
    data2 := "2024-12-31"
    idUser := int64(456)
    idRole := int64(789)

    status, response := NomeDaFuncao(IDProject, data1, data2, idUser, idRole)

    assert.Equal(t, http.StatusOK, status)
    assert.NotNil(t, response["success"])
}
```

**Regras de néógcio:**
- Use dados reais que estejam no banco local.
- Não usar mocks em testes de integração; prefira validar integração real com o PostgreSQL.
- Certifique-se de limpar ou resetar o estado do banco, se necessário.

## 🧪 Executando os Testes

### ✅ Front-End (Nuxt)
```bash
npm run test
```

### ✅ Back-End (Golang)
```bash
go test ./... -v
```

## 📚 Referências
**Nuxt:**
- [Testing Nuxt 3](https://nuxt.com/docs/getting-started/testing)
- [Vitest](https://vitest.dev/)
- [MSW](https://mswjs.io/)

**Golang:**
- [Golang Testing](https://golang.org/pkg/testing/)
- [Testify](https://github.com/stretchr/testify)
- [SQLMock (opcional)](https://github.com/DATA-DOG/go-sqlmock)
- [DockerTest (opcional)](https://github.com/ory/dockertest)