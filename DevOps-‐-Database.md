# Documentação: Banco de Dados em DevOps e Atlas Schema Migration

## 🧩 Summary
- 🎯 <a href="#A Importância do Banco de Dados no Cenário DevOps">1 A Importância do Banco de Dados no Cenário DevOps</a>
  - ⚙️ <a href="#Contexto Atual">1.1 Contexto Atual</a> 
  - ⚙️ <a href="#Database DevOps: Integrando o Banco ao Pipeline">1.2 Database DevOps: Integrando o Banco ao Pipeline</a> 
  - ⚙️ <a href="#Benefícios Estratégicos">1.3 Benefícios Estratégicos</a> 
- 🎯 <a href="#Atlas: Ferramenta de Versionamento de Schema">2 Atlas: Ferramenta de Versionamento de Schema</a>
  - ⚙️ <a href="#Visão Geral do Atlas ">2.1 Visão Geral do Atlas </a> 
  - ⚙️ <a href="#Principais Características">2.2 Principais Características</a> 
- 🎯 <a href="#Configuração do Ambiente Atlas">3 Configuração do Ambiente Atlas</a>
  - ⚙️ <a href="#Arquivo de Configuração (atlas.hcl)">3.1 Arquivo de Configuração (atlas.hcl)</a> 
  - ⚙️ <a href="#Comando de Inspeção">3.2 Comando de Inspeção</a> 
- 🎯 <a href="#Arquitetura do Data Warehouse">4 Arquitetura do Data Warehouse</a>
  - ⚙️ <a href="#Modelo Dimensional">4.1 Modelo Dimensional</a> 
  - ⚙️ <a href="#Tabelas de Dimensão">4.2 Tabelas de Dimensão</a> 
  - ⚙️ <a href="#Tabelas de Fato">4.3 Tabelas de Fato</a> 
  - ⚙️ <a href="#Relacionamentos e Integridade">4.4 Relacionamentos e Integridade</a> 
- 🎯 <a href="#Operações de Migração">5 Operações de Migração</a>
  - ⚙️ <a href="#Relacionamentos e Integridade">5.1 Geração de Migrações</a> 
  - ⚙️ <a href="#Aplicação de Migrações">5.2 Aplicação de Migrações</a> 
  - ⚙️ <a href="#Relacionamentos e Integridade">5.3 Relacionamentos e Integridade</a> 
- 🎯 <a href="#Benefícios da Implementação">6 Benefícios da Implementação</a>
  - ⚙️ <a href="#Rastreabilidade Completa">6.1 Rastreabilidade Completa</a> 
  - ⚙️ <a href="#Sincronização entre Ambientes">6.2 Sincronização entre Ambientes</a> 
  - ⚙️ <a href="#Colaboração Eficiente">6.3 Colaboração Eficiente</a> 
  - ⚙️ <a href="#Rollback Seguro">6.4 Rollback Seguro</a> 
  - ⚙️ <a href="#Integração CI/CD">6.5 Integração CI/CD</a> 
- 🎯 <a href="#Arquitetura do Data Warehouse">4 Arquitetura do Data Warehouse</a>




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

### 8.1 Mudanças de V1 para V2
Adição de novas tabelas de dimensão temporal:

dim_time, dim_day, dim_month, dim_year, dim_hour, dim_minute.

Renomeação de colunas:

Padronização para `id_*` e `nome_*` (ex: id_project em vez de id).

Nova tabela dim_card:

Armazena informações específicas de cartões.

Modificação em fato_cards:

Adição de `id_time` (relacionamento com dim_time).

Remoção de `created_date` e `modified_date`.

### 8.2 Mudanças de V2 para V3
Nova tabela dim_platform:

Armazena plataformas onde os projetos são desenvolvidos.

Modificação em dim_project:

Adição de `id_platform` (FK para dim_platform).

Ajustes em dim_user:

Adição de `email` e `password` (dados de autenticação).

## 9. Conclusão

A integração do Atlas no pipeline DevOps representa um avanço significativo na gestão de banco de dados, proporcionando o mesmo nível de controle e automação que já aplicamos ao código-fonte. Esta abordagem não apenas melhora a confiabilidade e eficiência dos deployments, mas também democratiza o acesso às informações de schema, permitindo que toda a equipe contribua de forma mais efetiva para a evolução da arquitetura de dados.

O modelo dimensional implementado no projeto demonstra como estruturas de dados bem planejadas, combinadas com ferramentas modernas de versionamento, criam uma base sólida para análises avançadas e crescimento sustentável da aplicação.