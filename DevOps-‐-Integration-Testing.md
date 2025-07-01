# Testes de Integração

Este documento descreve as diretrizes para a implementação de testes de integração no pacote `service`, incluindo responsabilidades, boas práticas, ferramentas recomendadas e exemplos práticos, com foco em aplicações Nuxt 3 (front-end) e Go (back-end).

## Diretrizes Gerais

- O teste de integração deve validar a interação entre **múltiplos componentes, camadas ou serviços** (ex: página + store + plugin + chamada à API).
- **O caso de teste de integração deve ser definido antes ou no início da sprint**, junto à definição da funcionalidade ou user story.
- Ele deve ser descrito de forma clara, com: objetivo, componentes envolvidos, entrada esperada, resultado esperado e responsável.
- Diferente do teste unitário que deve ser implementados imediatamente após a finalização da funcionalidade pelo mesmo desenvolvedor, o teste de integração deve ser implementado por um desenvolvedor específico definido após identificar a necessidade de um teste de integração


## Exemplo de caso de teste - Controller de Login

| Critério                     | Exemplo                                                                                               |
|------------------------------|--------------------------------------------------------------------------------------------------------|
| **Objetivo**              | Verificar se o endpoint `/access/login` autentica corretamente usuários e retorna um token válido     |
| **Componentes envolvidos** | `MockLoginController`, modelo `DimUser`, modelo `DimRole`, JWT (`generateTestJWT`), Bcrypt, banco SQLite |
| **Entrada esperada**      | Usuário criado no banco com email e senha válidos; requisição POST com JSON contendo essas credenciais |
| **Resultado esperado**    | Resposta HTTP 200 com objeto `success` contendo os dados do usuário e o token JWT                     |
| **Responsável pelo teste** | O responsável pelo teste de integração será o Ali |

## Como implementar

### Front-End (Nuxt 3)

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

`plugins/welcome.ts`
```ts
export default defineNuxtPlugin(() => {
  return {
    provide: {
      welcome: () => 'Bem-vindo ao sistema!',
    },
  }
})
```

`components/WelcomeMessage.vue`
```ts
<template>
  <div data-testid="welcome">{{ message }}</div>
</template>

<script setup lang="ts">
const { $welcome } = useNuxtApp()
const message = $welcome()
</script>
```

`pages/welcome.vue`
```ts
<template>
  <WelcomeMessage />
</template>

<script setup>
import WelcomeMessage from '~/components/WelcomeMessage.vue'
</script>
```

`tests/integration/welcome.spec.ts`
```ts
import { describe, it, expect } from 'vitest'
import { setup, $fetch } from '@nuxt/test-utils'

await setup({
  testDir: __dirname,
})

describe('Página /welcome', () => {
  it('renderiza a mensagem do plugin via componente', async () => {
    const html = await $fetch('/welcome')
    expect(html).toContain('Bem-vindo ao sistema!')
  })
})
```

**O que está sendo testado aqui?**
- A página /welcome foi carregada com sucesso.
- O componente WelcomeMessage foi renderizado.
- O plugin $welcome foi chamado corretamente dentro do componente.
- A mensagem final renderizada está presente no HTML.

### Back-End (Golang)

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

## Executando os Testes

### Front-End (Nuxt)
```bash
npm run test
```

### Back-End (Golang)
```bash
go test ./... -v
```

## Referências
**Nuxt:**
- [Testing Nuxt 3](https://nuxt.com/docs/getting-started/testing)
- [Vitest](https://vitest.dev/)
- [MSW](https://mswjs.io/)

**Golang:**
- [Golang Testing](https://golang.org/pkg/testing/)
- [Testify](https://github.com/stretchr/testify)
- [SQLMock (opcional)](https://github.com/DATA-DOG/go-sqlmock)
- [DockerTest (opcional)](https://github.com/ory/dockertest)