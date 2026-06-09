# Teste técnico para Site Reliability Engineer (SRE).
# Attus Procuradoria Digital
## Luciana Xavier da Silva

## 01 - Descreva um incidente em ambiente de produção que você tenha resolvido. Informe qual era o sintoma, como você investigou e qual foi a causa raiz.
Sintoma: Alertas de indisponibilidade e lentidão severa, picos de latência, em um dos microsserviços críticos da GloboPlay hospedados em nuvem GCP.
O monitoramento começou a reportar códigos de erro HTTP 5xx na camada de comunicação. E os alertsas chegaram via Slack no time DevOps.

Investigação: Iniciei a análise através do Grafana e Prometheus, identificando um comportamento anômalo de consumo de CPU e memória nos pods relacionados ao serviço.
Paralelamente, consultei o status da aplicação diretamente pelo Tsuru para verificar a saúde dos containers e se o serviço havia sofrido alguma parada.
Em seguida, utilizei ferramentas de CLI e inspeção de logs estruturados através do Cloud Logging na GCP para correlacionar o horário exato do incidente com os picos de requisições recebidas.

Causa Raiz e Resolução: A investigação revelou um vazamento de memória, memory leak, decorrente de uma falha em uma query não otimizada, disparada após um deploy recente. 
Sob carga, o comportamento causava o estouro dos limites configurados no Kubernetes, disparando o Out Of Memory nos pods.
Após atualizar o time sobre o que eu havia debugado e consultar um DevOps mais experiênte, realizei mitigação imediata para reestabelecer o serviço.
Apliquei o restart controlado das réplicas e realizei o scale up temporário dos recursos enquanto o time de engenharia de software isolava o problema no código.
A solução definitiva envolveu a correção da consulta e o ajuste preventivo nas regras de liveness e readiness probes.

## 02 - Imagine que você estruturará a observabilidade do zero em múltiplos ambientes (desenvolvimento, homologação e produção) aplicados ao Kubernetes. Quais seriam as suas estratégias, ferramentas e desafios na implementação?
Estratégias: A estratégia central baseia-se nos pilares da observabilidade: Métricas, Logs e Traces, estruturada com isolamento de escopo por Namespaces no Kubernetes e segregação de ambientes por clusters/contas de nuvem distintas para evitar ruído e contaminação de dados.
Ferramentas:
* Métricas: Implantação do Prometheus, coleta e armazenamento temporal, integrado ao Grafana para visualização centralizada em painéis de métricas de infraestrutura: cluster, nós, pods  e métricas de negócio.
* Logs: Utilização de agentes de coleta rodando como DaemonSets no cluster para direcionar logs estruturados em JSON para um repositório centralizado como Elasticsearch ou Cloud Logging.
* Traces: mostram "qual parte" do sistema está lenta ou falhando.

Alertas: Configuração de regras rígidas integradas a canais de comunicação Slack. Os limites de alerta seriam flexíveis e tolerantes em Dev/Homologação, e altamente rigorosos em Produção.

Desafios: O principal desafio reside no controle de custos de armazenamento e na prevenção da "fadiga de alertas".
Para mitigar isso, deve-se calibrar os alertas com base no impacto real ao usuário foco em sintomas e documentar rotinas operacionais em runbooks claras para responder a cada incidente gerado.

## 03 - Como você definiria os SLIs e os SLOs de um serviço crítico? Cite um exemplo e explique o que é o Error Budget.
* Definição de SLI Service Level Indicator: É a métrica quantitativa que mede o desempenho do serviço em tempo real. Deve ser diretamente ligada à experiência do usuário ex: latência, taxa de erro, vazão.
* Definição de SLO Service Level Objective: É a meta de confiabilidade definida para o SLI, acordada entre os times de negócio e engenharia ex: o serviço deve responder com sucesso em X% das vezes.

Exemplo Prático: Serviço API de autenticação ou consulta judicial.
SLI: Proporção de requisições HTTP válidas que retornaram código de status de sucesso menor que 500 em menos de 200 milissegundos.
SLO: O SLI deve ser verdadeiro para 99,5% das requisições ao longo de um período móvel de 30 dias.

Error Budget Orçamento de Erro: É o espaço total para falhas permitido pelo SLO.

Matematicamente, se o SLO de disponibilidade é de 99,5%, o Error Budget é o complemento de 100% - 99,5% = 0,5%.

Ele funciona como uma moeda de troca: enquanto houver orçamento disponível, o time de desenvolvimento tem liberdade para acelerar deploys e inovações; se o orçamento for completamente consumido, o time de SRE aciona um gatilho de segurança operacional, congelando novos deploys e direcionando o foco do time exclusivamente para correções de estabilidade e confiabilidade.

## 04 - Relate uma atividade operacional à qual você aplicou automação com o intuito de reduzir o trabalho manual (toil): descreva a tarefa, as ferramentas utilizadas e o resultado obtido.
A Tarefa Toil: Criação manual e repetitiva de infraestrutura como buckets de armazenamento, redes e instâncias de máquinas virtuais e provisionamento de rotinas de acessos para novos microsserviços ou novos desenvolvedores nos ambientes corporativos.
Essa abordagem gerava inconsistência de padrões, falhas humanas e desalinhamento entre os ambientes de Dev e Produção.
Ferramentas Utilizadas:
Terraform, Infraestrutura como Código - IaC, GitLab para versionamento e automação de pipelines de CI/CD, além de Shell Scripting / Bash para tratamentos de automação de baixo nível.

Resultado Obtido: Toda a infraestrutura foi mapeada e declarada em arquivos de configuração versionados. O processo de criação de recursos foi reduzido de horas de trabalho manual para poucos minutos através da execução automatizada da pipeline.
Eliminamos completamente o retrabalho, garantimos a rastreabilidade das alterações via commits e asseguramos que o ambiente de homologação fosse um espelho exato do ambiente produtivo, minimizando erros em tempo de deploy.

## 05 - De que maneira você utiliza a Inteligência Artificial em seu cotidiano profissional atualmente?
Utilizo a Inteligência Artificial Generativa como um acelerador de produtividade técnico e operacional. No meu dia a dia como engenheira, adoto ferramentas baseadas em LLMs como Google Gemini e Google AI Studio atuando como um "copiloto técnico" de forma consultiva.
Minhas principais frentes de uso envolvem:
* Otimização e depuração de código: Construção, revisão e validação rápida de scripts de automação em Python ou Bash, além da criação e linting de manifestos do Kubernetes (YAML) e arquivos do Terraform.
* Consultas Técnicas e Engenharia de Prompts: Uso a IA para interpretar estruturas densas de logs ou decodificar mensagens de erro complexas de sistemas distribuídos com mais rapidez.
* Documentação Técnica: Engenharia de confiabilidade exige documentação robusta de arquiteturas.
Utilizo modelos de linguagem para auxiliar na escrita clara de post-mortems de incidentes e na estruturação de bases de conhecimento, wikis e Confluence, para os times.
Essa abordagem diminui o tempo gasto com tarefas de busca de sintaxe e aumenta a minha eficiência analítica nas tomadas de decisão de infraestrutura.

# Contato:
* **Luciana Xavier da Silva** - *Curriculum no LinkedIn* - [Luciana Xavier](https://www.linkedin.com/in/luciana-xavier-da-silva-61052614/)
