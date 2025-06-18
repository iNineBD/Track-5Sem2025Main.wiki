# 🛠️ Devops Documentação de Deploy On-Premise – Aplicação ETL + Backend + Frontend

## Introdução

Esta documentação tem como objetivo descrever o processo completo de deploy da aplicação em um ambiente **on-premise**, utilizando o sistema operacional Windows Server 2022 (64-bit). Toda a estrutura do sistema será instalada e configurada diretamente no servidor local da empresa, permitindo total controle, segurança e disponibilidade da aplicação sem depender de recursos externos.

O processo de deploy foi projetado para ser prático e replicável por meio de uma imagem .iso personalizada.

![image](https://github.com/user-attachments/assets/0a1e07f0-c7b4-4912-ad2b-561d252809cc)

## Especificações Técnicas do Servidor

- Informações Gerais

| Item                   | Descrição                             |
|------------------------|----------------------------------------|
| **Sistema Operacional**| Windows Server 2022 - 64 bits          |
| **Arquitetura**        | x64                                    |
| **CPU**                | 1 núcleo (Core)                        |
| **Memória RAM**        | 6 GB                                   |

- Rede

| Item                      | Valor                        |
|---------------------------|------------------------------|
| **Interface de rede**     | Modo Bridge                  |
| **IP Estático (Interno)** | `192.168.15.2`               |
| **Sub-rede**              | 255.255.255.0 (`/24`)        |
| **Gateway**               | `fe80::6ad4:cff:fe1c:3440%8` |

- _O modo bridge permite que o servidor seja acessado diretamente pela rede da empresa, com o IP interno fixo acima._

---

## Acesso em Rede e Segurança

Será disponibilizado uma ISO com servidor Prefect, backend e frontend, acessível somente a usuários conectados à rede local da empresa, com controle de acesso via firewall e portas liberadas com segurança.

1. Portas a serem liberadas no servidor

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

## Funcionamento da Automatização das Aplicações

A automação do servidor realiza os seguintes passos principais:

1. Inicia o servidor Prefect e a aplicação(worker) do ETL em python.
2. Inicia o backend (Go).
3. Inicia o frontend (Node.js com Nuxt).

### Estrutura dos Componentes

1. ETL com Prefect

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

2. Backend (Go)

- Executado via:
  ```bash
  go run main.go
  ```
- Servidor HTTP simples que escuta na porta `8081`.
- Pode ser configurado com `.env` ou `config.json`, se necessário.
- Importante: o processo deve ser executado com a versão adequada do Go instalada.

---

3. Frontend (Node.js + Nuxt)

- Iniciado com:
  ```bash
  npm run dev
  ```
- Roda localmente na porta `3000`.
- A interface é acessível por navegadores na rede, desde que as portas estejam liberadas no firewall.

---

## Escalabilidade e Testes de Carga

- Estágio 1 - Carga Atual
  - 10 usuários simultâneos
  - Média de 30 a 40 usuarios mensais

- Tempo médio de resposta dos Endpoints
![image](https://github.com/user-attachments/assets/62964cd3-d212-4565-b4b0-aa74da9fb1ab)

- Uso de CPU
![image](https://github.com/user-attachments/assets/ae0d2579-4c04-4719-95a2-4a53b13a1aa7)


- Estágio 2 - Escala de 3 meses
  - Dobro da carga anterior
  - 20 usuários simultâneos
  - 80 usuarios mensais
 
- Tempo médio de resposta dos Endpoints
![image](https://github.com/user-attachments/assets/507a0ab6-8e45-416d-b7a7-ef30d3fd5f20)

- Uso de CPU
![image](https://github.com/user-attachments/assets/12a69251-d7a6-40e8-9f6e-3854cf67dddf)


- Estágio 3 - Escala de 6 meses
  - Dobro da carga anterior
  - 40 usuários simultâneos
  - 160 usuarios mensais

- Tempo médio de resposta dos Endpoints
![image](https://github.com/user-attachments/assets/79d9050b-9343-4c0c-b66e-421a5c8f5557)

- Uso de CPU
![image](https://github.com/user-attachments/assets/9840ad6f-130a-476e-8386-d8d345ac7e06)


- Estágio 4 - Escala de 1 ano
  - Dobro da carga anterior
  - 80 usuários simultâneos
  - 320 usuarios mensais

- Tempo médio de resposta dos Endpoints
![image](https://github.com/user-attachments/assets/1869ecaa-f1f8-461b-b632-61d99634f838)

- Uso de CPU
![image](https://github.com/user-attachments/assets/4e85fe14-c9bb-4054-b5fc-6a21e4f009e6)


### Proposta de Deploy

implementar proposta de custo sobre oque implementar depois da escala de 1 ano


## Gastos continuos

A manutenção de um servidor local (on-premise) exige planejamento financeiro para garantir sua operação contínua, segura e estável. Para isso, é necessário ter gastos continuos para se manter o servidor operante mantendo as 3 aplicações rodando corretamente.

### Mão de Obra Técnica
Suporte técnico para administração do servidor, atualizações de software, monitoramento, backup e resolução de problemas.
 - Cargo: Técnico de Suporte / Administrador de Sistemas
 - Carga horária estimada: 20 horas mensais (meio período)
 - Custo estimado: R$ 1.200,00 a R$ 2.000,00 por mês

### Licenciamento de Software
Licenças necessárias para o sistema operacional e softwares utilizados.

Software | Tipo de Licença | Custo estimado mensal
-- | -- | --
Windows Server 2022 | Licença OEM ou CAL | R$ 100,00 a R$ 300,00
Antivírus Corporativo | Por servidor | R$ 20,00 a R$ 50,00

### Rede e Internet
Internet estável para o servidor e comunicação interna.
 - Plano recomendado: Internet empresarial
 - Custo estimado: R$ 150,00 a R$ 500,00 por mês


Categoria | Faixa de Custo Estimada
-- | --
Mão de Obra Técnica | R$ 1.200 – R$ 2.000
Licenciamento | R$ 100 – R$ 350
Internet e Rede | R$ 150 – R$ 500
Total Aproximado | R$ 1.450 – R$ 2.850 / mês