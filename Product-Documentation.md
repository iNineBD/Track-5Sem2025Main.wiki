# 🚧 In Progress


## 1. Visão Geral do Produto
- Objetivo do sistema
- Público-alvo
- Principais funcionalidades
- Contexto do problema que o produto resolve

## 2. Arquitetura do Sistema
- Descrição dos principais componentes (Frontend, Backend, ETL, Banco de Dados, etc.)
- Tecnologias utilizadas
- Diagrama de arquitetura

## 3. Requisitos Funcionais e Não Funcionais
- Lista e descrição dos requisitos levantados
- Indicação de status: implementado, em progresso, não iniciado

## 4. Fluxos de Uso e Casos de Uso
- Explicação do fluxo de funcionalidades (ex: login, cadastro, dashboard de indicadores)
- Casos de uso com descrição, atores, ações, pré-condições e pós-condições

## 5. Wireframes e Design de Interface
- Link para os protótipos no Figma
- Descrição dos componentes e comportamentos da UI

## 6. Dependências Externas
- APIs utilizadas (ex: Taiga)
- Bibliotecas/frameworks essenciais
- Serviços externos (ex: DigitalOcean, GitHub Actions)

## 7. Segurança e Considerações Técnicas
- Como são tratados dados sensíveis
- Autenticação/autorização
- Tratamento de erros e logs

<br>

---
---
### EXEMPLO ABAIXO
---
---

<br>

# 📘 Product Documentation

## 📌 Overview
This section presents a high-level view of the system, including its goals, scope, and key features.

- **Product Name:** Track
- **Target Audience:** Project teams and managers
- **Main Objective:** Monitor and visualize project management indicators integrated with Taiga
- **Core Features:**
  - Integration with Taiga API
  - Project tracking dashboards
  - KPI visualization
  - User management and authentication
  - Automated ETL pipelines for data processing

---

## 🏗️ System Architecture
Overview of the application's architecture and technologies used.

- **Frontend:** Nuxt.js (Vue)
- **Backend:** GoLang
- **ETL/Data Pipeline:** Python + AWS Glue
- **Database:** PostgreSQL
- **DevOps:** GitHub Actions, Docker, DigitalOcean

![Architecture Diagram](link-to-your-architecture-image)

---

## 📋 Requirements

### ✅ Functional Requirements
- [FR01] Allow login with user authentication
- [FR02] List all active projects integrated from Taiga
- [FR03] Display indicators per project
- [FR04] Allow visualization of sprint progress and issue tracking

### ❌ Non-Functional Requirements
- [NFR01] System must be responsive
- [NFR02] Data must be updated every 24 hours
- [NFR03] Ensure availability of at least 99.5%

---

## 🔄 User Flows and Use Cases

### Example Flow: Viewing Project Indicators
1. User logs in
2. User selects a project from the list
3. System retrieves and displays KPIs from the ETL-processed data

### Use Case: View Sprint Progress
- **Actor:** Project Manager
- **Precondition:** Logged in and project selected
- **Steps:** Navigate to Indicators → Select Sprint → View metrics
- **Postcondition:** Sprint performance is displayed

---

## 🎨 User Interface

- UI prototypes are available in Figma:
  [Wireframes](https://www.figma.com/design/Cwg09HW9o8iOQ8hKjYlLXK/Untitled?node-id=0-1&p=f&t=fwIKVwqYRZ1fFAUT-0)

Each screen includes:
- Project List View
- Project Dashboard View
- Sprint & KPI Visualization

---

## 📡 External Dependencies

- **Taiga API** — Used for retrieving project and sprint data
- **GitHub Actions** — CI/CD automation
- **DigitalOcean** — Hosting environment
- **Docker** — Containerization and environment standardization

---

## 🔐 Security Considerations

- **Authentication:** JWT-based
- **Data Privacy:** Sensitive fields hashed in ETL using SHA-256
- **Logging:** Errors and events stored for debugging and audit

---

## 🧩 Design Principles

- Follows MVC pattern in Backend
- Separation of concerns in frontend (components/pages/stores)
- Scalable ETL pipelines with modular scripts
- Infrastructure as code with Terraform (for AWS resources)

---

## 📎 Related Links

- [Documentation Pattern](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Documentation-Pattern)
- [Requirements Tracking](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Requirements-Tracking)
- [CI/CD Documentation](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Continuous-Integration-(CI))
- [Database Schema](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Database)
- [Unit and Integration Testing](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Unit-Testing-and-Integration)
