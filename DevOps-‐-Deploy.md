# 🛠️ Devops Deploy

Esta documentação descreve o funcionamento do processo automatizado de deploy da aplicação, incluindo o pipeline ETL, backend em Go e frontend em Node.js. Todos os processos são executados no ambiente Windows Server, com automação baseada em scripts `.bat`.

## Especificações Técnicas do Servidor

### Informações Gerais

| Item                   | Descrição                             |
|------------------------|----------------------------------------|
| **Sistema Operacional**| Windows Server 2022 - 64 bits          |
| **Arquitetura**        | x64                                    |
| **CPU**                | 1 núcleo (Core)                        |
| **Memória RAM**        | 6 GB                                   |

### Rede

| Item                      | Valor                        |
|---------------------------|------------------------------|
| **Interface de rede**     | Modo Bridge                  |
| **IP Estático (Interno)** | `192.168.15.2`               |
| **Sub-rede**              | 255.255.255.0 (`/24`)        |
| **Gateway**               | `fe80::6ad4:cff:fe1c:3440%8` |

- O modo bridge permite que o servidor seja acessado diretamente pela rede da empresa, com o IP interno fixo acima.

---

## Acesso em Rede e Segurança

Será disponibilizado uma ISO com servidor Prefect, backend e frontend, acessível somente a usuários conectados à rede local da empresa, com controle de acesso via firewall e portas liberadas com segurança.

1. Portas que liberadas no servidor

Aplicação | Porta | Descrição
-- | -- | --
Prefect Server | 4200 | Interface de administração ETL
Backend (Go) | 8081 | API REST do ETL
Frontend (Vite) | 3000 | Interface web do ETL

2. Configuração na Rede Interna da Empresa

Cenário: Só usuários da empresa (na mesma LAN) podem acessar

- Não usar redirecionamento de portas no roteador.
- Não usar IP público ou abrir portas na internet.
- Garantir que a rede seja segura (sem Wi-Fi público).

3. Rotas de acesso:

O servidor tem IP local 192.168.15.2, os usuários poderão acessar via:

- Prefect: http://192.168.15.2:4200
- API: http://192.168.15.2:8081
- Frontend: http://192.168.15.2:3000

---

## Automatização de Aplicações

A automação do servidor realiza os seguintes passos principais:

1. Inicia o servidor Prefect e a aplicação(worker) do ETL em python.
2. Inicia o backend (Go).
3. Inicia o frontend (Node.js com Nuxt).

---

## Estrutura dos Componentes

### 1. ETL com Prefect

- **Servidor Prefect**:
  - Iniciado com `start_etl_server.bat`.
  - Roda localmente na porta `4200`.
  - Responsável por servir a interface web e agendar os fluxos.

- **Limpeza de execuções antigas**:
  - Executada via `delete_flow.bat`, que remove runs antigos para evitar sobrecarga e conflitos.

- **Worker Prefect**:
  - Iniciado com `start_etl.bat`.
  - Conecta-se ao servidor Prefect e escuta agendamentos ativos.
  - Executa o processo ETL programado a cada **10 minutos**, definido no `prefect.yaml`.

**Fluxo:**
```text
start_etl_server.bat -> delete_flow.bat -> start_etl.bat
```

---

### 2. Backend (Go)

- Executado via:
  ```bash
  go run main.go
  ```
- Servidor HTTP simples que escuta na porta `8081`.
- Pode ser configurado com `.env` ou `config.json`, se necessário.
- Importante: o processo deve ser executado com a versão adequada do Go instalada.

---

### 3. Frontend (Node.js + Nuxt)

- Iniciado com:
  ```bash
  npm run dev
  ```
- Roda localmente na porta `3000`.
- A interface é acessível por navegadores na rede, desde que as portas estejam liberadas no firewall.

## 
