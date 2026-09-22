# Elastic Stack no Kubernetes com ECK

**Curso BKTECH**

Apostila e wiki do curso de **Elastic Stack executado sobre Kubernetes com o ECK (Elastic Cloud on Kubernetes)**. Em vez de instalar Elasticsearch e Kibana por pacotes em servidores, todo o ciclo de vida do Elastic Stack (provisionar, configurar, proteger, escalar e atualizar) é descrito em manifestos YAML e executado pelo **operator ECK**.

---

## Para quem é este curso

Profissionais de infraestrutura, SRE/DevOps, dados, observabilidade e segurança que vão operar o Elastic Stack em Kubernetes. Não é preciso ser especialista em Kubernetes: o curso monta o cluster do zero e explica os conceitos necessários ao longo do caminho.

## O que você vai construir

Um ambiente completo do Elastic Stack em um cluster Kubernetes, montado em uma única VM, operado de ponta a ponta: instalação do Kubernetes e do operator, deploy do Elasticsearch e do Kibana, consultas, mapeamentos, ingestão de dados, dashboards, ciclo de vida de índices, machine learning, observabilidade, segurança, upgrade, dimensionamento e IA generativa.

---

## Versões do curso

Todos os comandos, manifestos e telas desta apostila foram escritos para as versões abaixo.

| Componente | Versão |
|---|---|
| Operator ECK | **3.4.1** |
| Elastic Stack (Elasticsearch, Kibana, Elastic Agent, Beats, Logstash) | **9.4.2** na instalação · **9.4.4** a partir do capítulo de Migração e Upgrade |
| Kubernetes | **1.31** (vanilla, instalado com `kubeadm`) |
| Namespaces | `elastic-system` (operator) · `elastic` (clusters do curso) |

> As versões ficam centralizadas no arquivo [`../_assets/versions.env`](../_assets/versions.env) do repositório.

## Ambiente de laboratório

| Item | Especificação |
|---|---|
| VM | 8 vCPU · 16 GB de RAM · 100 GB de disco |
| Sistema operacional | Ubuntu Server 22.04 ou 24.04 LTS |
| Kubernetes | Single-node (o mesmo nó é control plane e worker), rede Calico, StorageClass `local-path`, metrics-server |
| Ferramentas | `kubectl` e `helm` |

---

## Como usar esta apostila

- Siga os capítulos **na ordem** na primeira vez: cada laboratório parte do ambiente deixado pelo anterior.
- Cada capítulo tem a mesma estrutura: **teoria** (seções numeradas), **laboratório** (passos com comando, resultado esperado e verificação) e, no fim, a seção **Origem do conteúdo**, que indica de onde veio cada parte do texto.
- Os manifestos YAML dos laboratórios ficam nas pastas `manifests/` de cada módulo do repositório e são referenciados pelo caminho relativo (por exemplo, [`../02-deploy-elastic-stack-eck/manifests/elasticsearch.yaml`](../02-deploy-elastic-stack-eck/manifests/elasticsearch.yaml)).
- Quando algo falhar, consulte o guia [`../_assets/troubleshooting.md`](../_assets/troubleshooting.md).

### Convenções

| Símbolo | Significado |
|---|---|
| `$ comando` | Comando executado no terminal da **VM** (host) |
| `# comando` | Comando executado **dentro de um pod** (indicado no texto) |
| `GET /_cluster/health` | Requisição feita no **Console** (Dev Tools) do Kibana |
| ⚠️ VALIDAR | Trecho que ainda não foi confirmado na documentação oficial da Elastic (em revisão) |

---

## Índice

| Nº | Capítulo | O que você aprende | Módulo do repositório | Status |
|---|---|---|---|---|
| 00 | **Home** (esta página) | Apresentação, versões, ambiente e índice | – | ✅ Em revisão |
| 01 | [Introdução ao Elastic Stack](01-Introducao-ao-Elastic-Stack.md) | História, produtos, opções de implantação, o que é o ECK, licenças e conceitos fundamentais | – (conceitual) | ✅ Em revisão |
| 02 | [Preparação do Ambiente](02-Preparacao-do-Ambiente.md) | Preparar a VM: swap, módulos de kernel, `sysctl`, `vm.max_map_count`, containerd | [00-preparacao-ambiente](../00-preparacao-ambiente/) | 🕓 A escrever |
| 03 | [Instalação do Kubernetes e do Operator ECK](03-Instalacao-do-Kubernetes-e-do-ECK.md) | `kubeadm`, Calico, StorageClass, metrics-server, Helm, operator ECK e quickstart | [01-instalacao-kubernetes](../01-instalacao-kubernetes/) | 🕓 A escrever |
| 04 | [Deploy do Elastic Stack com ECK](04-Deploy-do-Elastic-Stack-com-ECK.md) | Arquitetura do Elasticsearch, objetos criados pelo operator, `nodeSets`, TLS, Secrets, acesso e dados de exemplo | [02-deploy-elastic-stack-eck](../02-deploy-elastic-stack-eck/) | 🕓 A escrever |
| 05 | [Explorando os Dados: Query DSL](05-Query-DSL.md) | CRUD, bulk, consultas, filtros e agregações | [03-query-dsl](../03-query-dsl/) | 🕓 A escrever |
| 06 | [Índice, Nós, Shards e Segments](06-Indice-Nos-Shards-e-Segments.md) | Papéis de nó como `nodeSets`, shards, réplicas, segments, alocação | [04-nos-shards-segments-eck](../04-nos-shards-segments-eck/) | 🕓 A escrever |
| 07 | [Index Settings: Mapping, Analyzers e Aliases](07-Index-Settings-Mapping-Analyzers-e-Aliases.md) | Mappings, dynamic templates, analyzers, normalizers, aliases, reindex | [05-index-settings-mapping](../05-index-settings-mapping/) | 🕓 A escrever |
| 08 | [Ingestão de Dados](08-Ingestao-de-Dados.md) | Ingest pipelines, Beats, Logstash e Elastic Agent (standalone e Fleet) como recursos do ECK | [06-ingestao-dados-eck](../06-ingestao-dados-eck/) | 🕓 A escrever |
| 09 | [Kibana: Visualização e Gestão](09-Kibana.md) | Data views, Discover, KQL, Lens, dashboards, saved objects, usuários e roles | [07-kibana-dashboards](../07-kibana-dashboards/) | 🕓 A escrever |
| 10 | [Index Lifecycle Management (ILM)](10-ILM.md) | Fases, rollover, data streams e arquitetura hot-warm com `nodeSets` | [08-ilm-eck](../08-ilm-eck/) | 🕓 A escrever |
| 11 | [Machine Learning](11-Machine-Learning.md) | Nó de ML, trial Enterprise, detecção de anomalias | [09-machine-learning](../09-machine-learning/) | 🕓 A escrever |
| 12 | [Observabilidade](12-Observabilidade.md) | Logs, métricas e APM no ECK | – (novo, a partir do Curso Self-Managed) | 🕓 A escrever |
| 13 | [Security](13-Security.md) | SIEM, regras de detecção, Timeline e MITRE ATT&CK | – (novo, a partir do Curso Self-Managed) | 🕓 A escrever |
| 14 | [Migração e Upgrade](14-Migracao-e-Upgrade.md) | Upgrade do operator e rolling upgrade do Stack para 9.4.4 | [10-migracao-upgrade-eck](../10-migracao-upgrade-eck/) | 🕓 A escrever |
| 15 | [Capacity Plan](15-Capacity-Plan.md) | Requests e limits, heap, escala e `ElasticsearchAutoscaler` | [11-capacity-plan-eck](../11-capacity-plan-eck/) | 🕓 A escrever |
| 16 | [Search e GenAI](16-Search-e-GenAI.md) | Busca semântica, LLM local no cluster, Playground e Agent Builder | [12-genai-eck](../12-genai-eck/) | 🕓 A escrever |

> ⚠️ **Índice provisório.** A numeração e os nomes dos capítulos 02 a 16 são uma proposta e podem mudar na validação. Os links dos capítulos ainda não escritos só funcionarão quando as páginas forem criadas.

---

## Referências oficiais

- Documentação do ECK: [elastic.co/docs/deploy-manage/deploy/cloud-on-k8s](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s)
- Documentação da Elastic: [elastic.co/docs](https://www.elastic.co/docs)
- Notas de versão: [elastic.co/docs/release-notes](https://www.elastic.co/docs/release-notes)
- Repositório do ECK (exemplos e issues): [github.com/elastic/cloud-on-k8s](https://github.com/elastic/cloud-on-k8s)

---

*Material didático da BKTech. Elasticsearch, Kibana, Logstash, Beats, Elastic Agent e ECK são marcas da Elastic N.V.*

---

## Origem do conteúdo

**elastic-eck (repositório BktechBrazil/elastic-eck)**
- `README.md` (raiz): público, "o que você vai construir", ambiente de laboratório, convenções (`$` / `#`, namespaces), trilha de módulos e aviso sobre os módulos 09 e 12.
- `_assets/versions.env`: versões ECK 3.4.1, Stack 9.4.2, Kubernetes 1.31 e namespaces.
- `01-instalacao-kubernetes/README.md`: componentes do cluster (Calico, local-path, metrics-server).
- Estrutura de pastas do repositório: coluna "Módulo do repositório" do índice.

**Curso Self-Managed**
- `Home.md` contém apenas o título, então não houve conteúdo a importar. A lista de páginas do Self-Managed foi usada para definir os capítulos novos 12 (Observabilidade, a partir de `09-‐-Observabilidade.md`) e 13 (Security, a partir de `10-‐-Security.md`).

**Decisões do projeto**
- Versão 9.4.4 a partir do capítulo de upgrade e inclusão de Observabilidade e Security como capítulos novos: decisões registradas em 22/09/2026.
- Numeração da wiki: a página 01 é a introdução conceitual (sem módulo correspondente no repositório), por isso a numeração da wiki fica **uma ou mais posições à frente** da numeração das pastas do repositório. ⚠️ VALIDAR (proposta de numeração e posição dos capítulos 12 e 13)

**Documentação oficial (pasta Docs\\)**
- `deploy-manage/deploy/cloud-on-k8s.md`: link da documentação do ECK e compatibilidade do Kubernetes 1.31 com o ECK 3.4.
