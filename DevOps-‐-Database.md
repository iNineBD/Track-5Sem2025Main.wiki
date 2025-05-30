# Documentação: Banco de Dados em DevOps e Atlas Schema Migration

## 🧩 Sumário

<details>
<summary><strong>🎯 1. A Importância do Banco de Dados no Cenário DevOps</strong></summary>

- [⚙️ 1.1 Contexto Atual](#11-contexto-atual)
- [⚙️ 1.2 Database DevOps: Integrando o Banco ao Pipeline](#12-database-devops-integrando-o-banco-ao-pipeline)
- [⚙️ 1.3 Benefícios Estratégicos](#13-benefícios-estratégicos)
</details>

<details>
<summary><strong>🎯 2. Atlas: Ferramenta de Versionamento de Schema</strong></summary>

- [⚙️ 2.1 Visão Geral do Atlas](#21-visão-geral-do-atlas)
- [⚙️ 2.2 Principais Características](#22-principais-características)
</details>

<details>
<summary><strong>🎯 3. Configuração do Ambiente Atlas</strong></summary>

- [⚙️ 3.1 Arquivo de Configuração (atlas.hcl)](#31-arquivo-de-configuração-atlashcl)
- [⚙️ 3.2 Comando de Inspeção](#32-comando-de-inspeção)
</details>

<details>
<summary><strong>🎯 4. Arquitetura do Data Warehouse</strong></summary>

- [⚙️ 4.1 Modelo Dimensional](#41-modelo-dimensional)
- [⚙️ 4.2 Tabelas de Dimensão](#42-tabelas-de-dimensão)
- [⚙️ 4.3 Tabelas de Fato](#43-tabelas-de-fato)
- [⚙️ 4.4 Relacionamentos e Integridade](#44-relacionamentos-e-integridade)
</details>

<details>
<summary><strong>🎯 5. Operações de Migração</strong></summary>

- [⚙️ 5.1 Geração de Migrações](#51-geração-de-migrações)
- [⚙️ 5.2 Aplicação de Migrações](#52-aplicação-de-migrações)
- [⚙️ 5.3 Relacionamentos e Integridade](#53-relacionamentos-e-integridade)
</details>

<details>
<summary><strong>🎯 6. Benefícios da Implementação</strong></summary>

- [⚙️ 6.1 Rastreabilidade Completa](#61-rastreabilidade-completa)
- [⚙️ 6.2 Sincronização entre Ambientes](#62-sincronização-entre-ambientes)
- [⚙️ 6.3 Colaboração Eficiente](#63-colaboração-eficiente)
- [⚙️ 6.4 Rollback Seguro](#64-rollback-seguro)
- [⚙️ 6.5 Integração CI/CD](#65-integração-cicd)
</details>

<details>
<summary><strong>🎯 7. Melhores Práticas</strong></summary>

- [⚙️ 7.1 Nomenclatura Consistente](#71-nomenclatura-consistente)
- [⚙️ 7.2 Migrações Incrementais](#72-migrações-incrementais)
- [⚙️ 7.3 Testes de Migração](#73-testes-de-migração)
- [⚙️ 7.4 Backup Preventivo](#74-backup-preventivo)
- [⚙️ 7.5 Documentação](#75-documentação)
</details>

<details>
<summary><strong>🎯 8. Evolução do Esquema (V1 → V2 → V3)</strong></summary>

- [⚙️ 8.1 Compatibilidade do sistema com o banco](#81-compatibilidade-do-sistema-com-o-banco)
- [⚙️ 8.2 Mudanças de V1 para V2](#82-mudanças-de-v1-para-v2)
- [⚙️ 8.3 Mudanças de V2 para V3](#83-mudanças-de-v2-para-v3)
</details>

<details>
<summary><strong>🎯 9. Conclusão</strong></summary>
</details>

## 1. A Importância do Banco de Dados no Cenário DevOps

### 1.1 Contexto Atual

No cenário moderno de desenvolvimento de software, o DevOps revolucionou a forma como desenvolvemos, testamos e implantamos aplicações. Entretanto, por muito tempo, o banco de dados permaneceu como um gargalo neste processo, sendo frequentemente tratado como um componente à parte do pipeline de CI/CD. Esta abordagem fragmentada criava inconsistências entre ambientes, dificultava rollbacks e comprometia a confiabilidade das aplicações.

### 1.2 Database DevOps: Integrando o Banco ao Pipeline

Database DevOps representa a extensão natural dos princípios DevOps para o gerenciamento de banco de dados, proporcionando:

**Versionamento de Schema**: Assim como o código-fonte, o schema do banco de dados deve ser versionado, permitindo rastreabilidade completa das mudanças estruturais.

**Automação de Deployments**: Migrações automáticas eliminam erros manuais e garantem consistência entre ambientes de desenvolvimento, teste e produção.

**Integração Contínua**: O schema do banco se torna parte integral do pipeline CI/CD, sendo testado e validado em cada alteração.

**Rollback Seguro**: Capacidade de reverter mudanças de schema de forma controlada e segura.

### 1.3 Benefícios Estratégicos

A adoção de práticas DevOps para banco de dados resulta em:

- **Redução de Tempo de Deploy**: Automatização elimina processos manuais demorados
- **Maior Confiabilidade**: Testes automatizados previnem erros em produção
- **Colaboração Aprimorada**: Desenvolvedores e DBAs trabalham com ferramentas e processos unificados
- **Visibilidade Total**: Histórico completo de mudanças facilita auditoria e troubleshooting
- **Escalabilidade**: Processos padronizados suportam crescimento da equipe e complexidade do projeto

## 2. Atlas: Ferramenta de Versionamento de Schema

### 2.1 Visão Geral do Atlas 

[Atlas](https://github.com/ariga/atlas) é uma ferramenta moderna e poderosa para gerenciamento de schema de banco de dados, desenvolvida especificamente para atender às demandas do DevOps moderno. Diferentemente de ferramentas tradicionais, o Atlas adota uma abordagem declarativa e oferece integração nativa com linguagens de programação.

### 2.2 Principais Características

**Schema as Code**: Permite definir o schema do banco usando arquivos de configuração versionáveis, facilitando revisões e colaboração.

**Detecção Automática de Mudanças**: O Atlas compara automaticamente o estado atual do banco com o estado desejado, gerando migrações precisas.

**Suporte Multi-Database**: Compatível com PostgreSQL, MySQL, SQLite, MariaDB e outros SGBDs populares.

**Integração com ORMs**: Suporte nativo para GORM, Ent, Prisma e outros frameworks populares.

**Validação de Schema**: Análise estática que identifica problemas potenciais antes da aplicação das mudanças.

## 3. Configuração do Ambiente Atlas

### 3.1 Arquivo de Configuração (atlas.hcl)

O projeto utiliza uma configuração Atlas específica para integração com GORM e PostgreSQL:

```hcl
env "gorm" {
  driver = "go://github.com/iNineBD/Track-5Sem2025Server/src/pkg/models.GetModels"
  url = "postgres://<usuario>:<senha>@<host>:<porta>/<database>?sslmode=disable"
  dev = "docker://postgres/15/dev?search_path=public"
  
  migration {
    dir = "file://migrations"
  }
}
```

**Análise da Configuração**:

- **driver**: Especifica o driver GORM personalizado que define os modelos da aplicação
- **url**: String de conexão com o banco PostgreSQL de produção, utilizando o schema 'dw'
- **dev**: Ambiente de desenvolvimento usando PostgreSQL 15 em container Docker
- **migration.dir**: Diretório onde as migrações são armazenadas

### 3.2 Comando de Inspeção

Para capturar o estado atual do schema do banco:

```bash
atlas schema inspect -u "postgres://<usuario>:<senha>@<host>:<porta>/<database>?sslmode=disable" > xxxxxx.hcl
```

Este comando gera um arquivo HCL que representa fielmente a estrutura atual do banco de dados.

## 4. Arquitetura do Data Warehouse

### 4.1 Modelo Dimensional

O projeto implementa um Data Warehouse seguindo o modelo dimensional com estrutura star schema, otimizado para análises de dados de cartões e projetos.

### 4.2 Tabelas de Dimensão

**dim_time**: Dimensão temporal granular com referências para dia, mês, ano, hora e minuto, permitindo análises temporais detalhadas.

**dim_user**: Armazena informações dos usuários incluindo credenciais e função (role), essencial para análises por perfil de usuário.

**dim_project**: Contém dados dos projetos com descrição e referência à plataforma, fundamental para análises por projeto.

**dim_card**: Define os cartões com nome e descrição, base para análises de produtividade.

**dim_platform**: Categoriza as plataformas onde os projetos são desenvolvidos.

**dim_status**: Estados possíveis dos cartões (em andamento, concluído, etc.).

**dim_tag**: Sistema de etiquetagem para categorização adicional dos cartões.

**dim_role**: Funções dos usuários no sistema.

### 4.3 Tabelas de Fato

**fato_cards**: Tabela central que registra eventos relacionados aos cartões, conectando todas as dimensões e incluindo métricas quantitativas como `qtd_cards`.

### 4.4 Relacionamentos e Integridade

O modelo implementa chaves estrangeiras rigorosas garantindo integridade referencial entre todas as dimensões e a tabela fato, com políticas NO_ACTION para prevenir exclusões acidentais.

## 5. Operações de Migração

### 5.1 Geração de Migrações

Para criar uma nova migração baseada nas diferenças detectadas:

```bash
atlas migrate diff V3 \
  --dir "file://migrations" \
  --to "file://xxxxx.hcl" \
  --dev-url "docker://postgres/15/test"
```

**Parâmetros Explicados**:
- **V3**: Nome da versão da migração
- **--dir**: Diretório de destino das migrações
- **--to**: Schema de destino (estado desejado)
- **--dev-url**: Banco temporário para cálculos de diff

### 5.2 Aplicação de Migrações

Para aplicar migrações no banco de produção:

```bash
atlas migrate apply \
  --allow-dirty \
  --url "postgres://<usuario>:<senha>@<host>:<porta>/<database>?sslmode=disable" \
  --dir file://migrations \
  --revisions-schema atlas_schema_revisions
```

**Parâmetros Críticos**:
- **--allow-dirty**: Permite aplicação mesmo com mudanças não commitadas
- **--url**: Banco de destino
- **--revisions-schema**: Schema para controle de versões do Atlas

## 6. Benefícios da Implementação

### 6.1 Rastreabilidade Completa

Cada mudança no schema é documentada e versionada, proporcionando histórico completo das evoluções do banco de dados.

### 6.2 Sincronização entre Ambientes

A abordagem declarativa garante que desenvolvimento, teste e produção mantenham schemas idênticos.

### 6.3 Colaboração Eficiente

Desenvolvedores podem revisar mudanças de schema através de pull requests, aplicando os mesmos processos usados para código.

### 6.4 Rollback Seguro

Capacidade de reverter mudanças problemáticas de forma controlada e previsível.

### 6.5 Integração CI/CD

Migrações automáticas integradas ao pipeline de deployment eliminam intervenções manuais.

## 7. Melhores Práticas

### 7.1 Nomenclatura Consistente

Adotar padrões consistentes para tabelas, colunas e constraints facilita manutenção e compreensão.

### 7.2 Migrações Incrementais

Preferir múltiplas migrações pequenas ao invés de grandes alterações monolíticas.

### 7.3 Testes de Migração

Sempre testar migrações em ambiente isolado antes da aplicação em produção.

### 7.4 Backup Preventivo

Realizar backups antes de aplicar migrações significativas.

### 7.5 Documentação

Manter documentação atualizada sobre mudanças de schema e seus impactos.

## 8. Evolução do Esquema (V1 → V2 → V3)

### 8.1 Compatibilidade do sistema com o Banco 
 | **Sistema** | **BD** |
  | :---: | :--- |
  | [Sprint 1](https://github.com/iNineBD/Track-5Sem2025Main/tree/sprint-1) | [V1](https://github.com/iNineBD/Track-5Sem2025Server/blob/83b957eb35a806efee5d3d001b1d51d0862dd4da/versionsBD/V1) | 
  | [Sprint 2](https://github.com/iNineBD/Track-5Sem2025Main/tree/sprint-2) | [V2](https://github.com/iNineBD/Track-5Sem2025Server/blob/83b957eb35a806efee5d3d001b1d51d0862dd4da/versionsBD/V2) |
  | [Sprint 3](https://github.com/iNineBD/Track-5Sem2025Main/tree/sprint-3) | [V3](https://github.com/iNineBD/Track-5Sem2025Server/blob/83b957eb35a806efee5d3d001b1d51d0862dd4da/versionsBD/V3) |

### 8.2 Mudanças de V1 para V2
Adição de novas tabelas de dimensão temporal:

dim_time, dim_day, dim_month, dim_year, dim_hour, dim_minute.

Renomeação de colunas:

Padronização para `id_*` e `nome_*` (ex: id_project em vez de id).

Nova tabela dim_card:

Armazena informações específicas de cartões.

Modificação em fato_cards:

Adição de `id_time` (relacionamento com dim_time).

Remoção de `created_date` e `modified_date`.

### 8.3 Mudanças de V2 para V3
Nova tabela dim_platform:

Armazena plataformas onde os projetos são desenvolvidos.

Modificação em dim_project:

Adição de `id_platform` (FK para dim_platform).

Ajustes em dim_user:

Adição de `email` e `password` (dados de autenticação).

## 9. Conclusão

A integração do Atlas no pipeline DevOps representa um avanço significativo na gestão de banco de dados, proporcionando o mesmo nível de controle e automação que já aplicamos ao código-fonte. Esta abordagem não apenas melhora a confiabilidade e eficiência dos deployments, mas também democratiza o acesso às informações de schema, permitindo que toda a equipe contribua de forma mais efetiva para a evolução da arquitetura de dados.

O modelo dimensional implementado no projeto demonstra como estruturas de dados bem planejadas, combinadas com ferramentas modernas de versionamento, criam uma base sólida para análises avançadas e crescimento sustentável da aplicação.

Repositório com documentação da ferramenta : https://github.com/ariga/atlas