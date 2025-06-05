# ⚙️ Automação do Workflow ETL com Prefect
Este documento explica como o processo ETL (Extract, Transform, Load) é automatizado usando o <a href="https://www.prefect.io/">Prefect</a>, incluindo as etapas e comandos necessários para inicializar e fazer o deploy do workflow.

## O que é o Prefect?
Prefect é um sistema moderno de orquestração de workflows, projetado para agendar, monitorar e gerenciar pipelines de dados de forma eficiente. Neste projeto, o Prefect é utilizado para automatizar o processo ETL, lidando com a execução das tarefas de maneira estruturada e controlada.
### O ecossistema do Prefect inclui:

- Prefect Server: servidor local que inclui uma interface para orquestração.
- Workers: agentes leves que escutam por execuções agendadas e as executam.
- Deployments (Implantações): definem o código do fluxo, configurações e agendamentos.

## Etapas para Inicializar o Workflow ETL
### Siga os passos abaixo para executar e agendar o processo ETL:

1. Iniciar o Servidor do Prefect
- Este comando inicia o ambiente de orquestração do Prefect localmente, incluindo a API e interface web.
- Este terminal deve permanecer aberto durante o uso do Prefect localmente
<pre><code class="language-bash">prefect server start</code></pre>
---
2. Iniciar o Worker
- O worker é responsável por executar os fluxos atribuídos ao seu pool. Este comando cria e inicia um worker conectado ao pool especificado.
- O worker ficará escutando o pool etl-taiga, mas não executará nada até que um deployment seja registrado.
<pre><code class="language-bash">prefect worker start --pool etl-taiga</code></pre>
---
3. Criar o Deploy do Fluxo ETL
- Este comando registra todos os fluxos e agendamentos definidos no arquivo <code>prefect.yaml</code>:</p>
<pre><code class="language-bash">prefect deploy --all</code></pre>

Isso irá:
- Ler a configuração definida no prefect.yaml
- Registrar o deployment
- Associá-lo ao pool etl-taiga
- Seguir o agendamento configurado

### Uma vez implantado, se houver agendamento definido, o worker executará automaticamente o workflow.
Etapa | Descrição
-- | --
prefect server start | Inicia o servidor de orquestração do Prefect
prefect worker start --pool etl-taiga | Cria e inicia um worker para o workflow ETL
prefect deploy --all | Registra e implanta os fluxos no pool de trabalho configurado