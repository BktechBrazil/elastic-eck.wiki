## 2.1 - Introdução ao Elasticsearch

O Elasticsearch é um mecanismo de busca e análise distribuído, construído sobre o Apache Lucene 10 (a partir da versão 9.x). É o componente central do Elastic Stack e serve como base para armazenamento, pesquisa e análise de dados em escala.

Três características definem o Elasticsearch:

- **Busca e análise em tempo real**: permite realizar buscas complexas e agregar resultados sobre grandes volumes de dados, com respostas em milissegundos.
- **Distribuído por natureza**: projetado desde o início para funcionar em múltiplos servidores ao mesmo tempo, distribuindo dados e consultas automaticamente entre os nodes do cluster.
- **Schema dinâmico**: armazena dados no formato JSON sem exigir uma estrutura rígida pré-definida. O Elasticsearch detecta os tipos de campo automaticamente ao indexar o primeiro documento.

---

## 2.2 - Arquitetura do Elasticsearch

A arquitetura do Elasticsearch é construída em torno de alguns conceitos fundamentais. Entendê-los é essencial antes de instalar e operar qualquer cluster.

### 2.2.1 - Cluster

Um cluster é um conjunto de um ou mais nodes (servidores) que trabalham juntos para armazenar dados e processar operações de busca e indexação. Todo cluster tem um nome único, definido pelo parâmetro `cluster.name` no arquivo `elasticsearch.yml`. Nodes só se juntam a um cluster se compartilharem o mesmo nome.

> **E no ECK?** O `cluster.name` é controlado pelo operator e recebe o nome do recurso `Elasticsearch`. Um recurso chamado `lab-es` gera um cluster chamado `lab-es`.

### 2.2.2 - Node e tipos de node

Um node é um único servidor que faz parte do cluster. Cada node pode desempenhar um ou mais papéis (roles), definidos pelo parâmetro `node.roles` no `elasticsearch.yml`. Os principais roles no Elasticsearch 9.x são:

| Role | O que faz |
|------|-----------|
| `master` | Gerencia o estado do cluster: criação e exclusão de índices, adição e remoção de nodes, alocação de shards |
| `data` | Armazena dados e executa operações de busca e agregação |
| `data_hot` / `data_warm` / `data_cold` / `data_frozen` | Roles especializados para data tiers (ILM) |
| `ingest` | Executa pipelines de ingestão para transformar documentos antes de indexá-los |
| `ml` | Executa jobs de Machine Learning |
| `remote_cluster_client` | Permite participar de operações de busca entre clusters |
| `coordinating` (implícito) | Recebe requisições, distribui entre os nodes e consolida os resultados. Todo node atua como coordenador por padrão |

> Em ambientes de laboratório e desenvolvimento, é comum usar nodes com todos os roles ativos (configuração padrão). Em produção, recomenda-se separar os roles para isolar a carga de trabalho.
>
> **E no ECK?** Cada node é um **pod**. Os roles continuam sendo definidos com `node.roles`, mas dentro do bloco `config` de um `nodeSet` no manifesto. Um cluster com roles separados é um manifesto com vários `nodeSets` (por exemplo, um para `master` e outro para `data`).

### 2.2.3 - Índice

Um índice é uma coleção de documentos com características semelhantes. É identificado por um nome em letras minúsculas e é a unidade principal de armazenamento e pesquisa no Elasticsearch. Um cluster pode ter quantos índices forem necessários.

### 2.2.4 - Shards e réplicas

**Shard**: cada índice é dividido em um ou mais fragmentos chamados shards. Cada shard é uma instância independente do Lucene e pode ser armazenado em nodes diferentes do cluster. Isso permite distribuir tanto o volume de dados quanto o processamento das consultas entre múltiplos nodes.

**Réplica**: cada shard primário pode ter uma ou mais cópias em outros nodes, chamadas réplicas. As réplicas cumprem duas funções: garantem que os dados continuem acessíveis se um node falhar, e participam das operações de busca, aumentando o throughput de leitura.

### 2.2.5 - Balanceamento e resiliência

O Elasticsearch distribui shards e réplicas automaticamente entre os nodes disponíveis, equilibrando o uso de disco e memória. Quando um node falha, o cluster promove automaticamente as réplicas dos shards afetados a primários e redistribui os dados para restaurar o nível de replicação configurado, sem intervenção manual.

### 2.2.6 - Escalabilidade

Para aumentar a capacidade do cluster, basta adicionar novos nodes. O Elasticsearch redistribui os shards automaticamente, sem necessidade de parar o serviço ou reindexar os dados.

---

### Analogia entre Elasticsearch e banco de dados relacional

Para quem vem de bancos de dados relacionais, esta tabela ajuda a criar uma referência inicial. As analogias não são perfeitas (o Elasticsearch tem um modelo de dados bem diferente), mas servem como ponto de partida:

| Banco de dados relacional | Elasticsearch |
|:-------------------------:|:-------------:|
| Banco de dados | Índice |
| Tabela | ~~Tipo~~ (removido) |
| Linha | Documento |
| Coluna | Campo (field) |

**Sobre o conceito de "tipo"**: nas versões antigas do Elasticsearch (até a 6.x), um índice podia conter múltiplos "tipos", que funcionavam de forma parecida com tabelas. Esse conceito foi depreciado na versão 7.x e **removido completamente a partir da versão 8.0**. No Elasticsearch 9.x, cada índice comporta apenas um tipo de documento. A analogia mais próxima hoje é: um índice equivale a uma tabela, e o cluster equivale ao banco de dados.

A diferença mais importante do modelo relacional é que o Elasticsearch **não usa JOINs** entre índices. Em vez de normalizar os dados em múltiplas tabelas, a prática recomendada é desnormalizar: armazenar em um único documento todas as informações que serão consultadas juntas.

---

## 2.3 - Visão geral da instalação

No ECK, instalar o Elastic Stack é montar uma pilha de camadas, de baixo para cima. Cada camada depende da anterior:

```
┌──────────────────────────────────────────────────────────────┐
│  Elasticsearch (lab-es)  +  Kibana (lab-kb)       namespace: elastic
├──────────────────────────────────────────────────────────────┤
│  Operator ECK 3.4.1                        namespace: elastic-system
├──────────────────────────────────────────────────────────────┤
│  Kubernetes 1.31 (kubeadm) · Calico · local-path · metrics-server
├──────────────────────────────────────────────────────────────┤
│  containerd · swap desligado · módulos e sysctl do kernel
├──────────────────────────────────────────────────────────────┤
│  VM Ubuntu Server 22.04/24.04 · 8 vCPU · 16 GB RAM · 100 GB
└──────────────────────────────────────────────────────────────┘
```

A instalação está dividida em três etapas:

| Etapa | O que faz | Resultado |
|---|---|---|
| **1 – Preparação do ambiente** | Ajusta o sistema operacional: swap, módulos de kernel, parâmetros de rede, `vm.max_map_count` e o runtime de containers | VM pronta para receber o Kubernetes |
| **2 – Instalação do Kubernetes** | Cria um cluster Kubernetes de um nó com `kubeadm`, rede de pods, armazenamento dinâmico, métricas e o Helm | Nó `Ready`, StorageClass padrão e Helm instalados |
| **3 – Operator ECK e deploy do Elastic Stack** | Instala o operator ECK e implanta o Elasticsearch e o Kibana com manifestos YAML | Cluster `lab-es` `green`, Kibana acessível e dados de exemplo carregados |

### Ambiente do laboratório

| Item | Especificação |
|---|---|
| VM | 8 vCPU · 16 GB de RAM · 100 GB de disco |
| Sistema operacional | Ubuntu Server 22.04 ou 24.04 LTS |
| Acesso | Usuário com `sudo` e acesso à internet |
| Topologia | Kubernetes **single-node**: o mesmo nó é control plane e worker |
| Namespaces | `elastic-system` (operator) e `elastic` (Elasticsearch e Kibana) |

O Elasticsearch é dimensionado com `requests.memory: 4Gi` e heap de 2 GB, e o Kibana com 1 a 2 GB. Isso deixa folga na VM para o Kubernetes e para os exercícios de ingestão.

> **Como executar os laboratórios:** todos os comandos desta página rodam no **terminal da VM**. Copie cada bloco inteiro e cole no terminal. Os manifestos YAML são criados na própria VM, dentro da pasta `~/eck-lab/manifests`, com comandos `cat <<'EOF'` que você também copia desta página.

---

## 2.4 - Etapa 1: Preparação do ambiente

### 2.4.1 - Por que preparar o host antes?

Kubernetes e Elasticsearch fazem exigências específicas ao sistema operacional. Se você pular esta etapa, os sintomas aparecem lá na frente e são confusos: o kubelet se recusa a subir porque o **swap** está ligado, o pod do Elasticsearch entra em *crash loop* porque o **`vm.max_map_count`** está baixo, ou os pods não conseguem se comunicar porque faltam **módulos de kernel de rede**. Preparar o host primeiro elimina a maior parte dos problemas de laboratório.

### 2.4.2 - O que vamos configurar

| Ajuste | Para que serve |
|---|---|
| **Atualização e utilitários** | Sistema em dia e ferramentas básicas (`curl`, `gnupg`, `apt-transport-https`, `ca-certificates`) para adicionar repositórios com segurança. `conntrack` e `socat` são exigidos pelo `kubeadm` e pelo `kubectl port-forward` |
| **Swap desligado** | O kubelet exige swap desativado por padrão. O agendador do Kubernetes decide com base na memória real disponível, e o swap "esconde" a pressão de memória |
| **Módulo `overlay`** | Sistema de arquivos usado pelos containers (camadas de imagem) |
| **Módulo `br_netfilter`** | Faz o tráfego que passa por *bridges* de rede Linux ser visível ao `iptables`, o que a rede de pods (CNI) precisa para aplicar regras |
| **`net.ipv4.ip_forward=1`** | Permite o roteamento de pacotes entre pods e nós |
| **`net.bridge.bridge-nf-call-iptables=1`** (e ip6) | Garante que o `iptables` processe o tráfego em bridge |
| **`vm.max_map_count=1048576`** | Exigência do **Elasticsearch**. O Elasticsearch usa *memory-mapped files* (`mmap`) para acessar os índices, e cada segmento consome áreas de mapeamento de memória. O padrão do Linux (65530) é baixo demais: para o Elasticsearch 8.16 ou superior, o valor exigido é **1048576** |
| **containerd** | O runtime que de fato executa os containers. É configurado com `SystemdCgroup = true`, alinhado ao gerenciador de cgroups do Ubuntu (systemd); desalinhar isso causa instabilidade no kubelet |

> **E no ECK?** A documentação do ECK oferece várias formas de aplicar o `vm.max_map_count`: direto no host, por um init container privilegiado ou por um DaemonSet. Como o laboratório tem uma única VM, aplicamos direto no host: todos os pods do Elasticsearch herdam o valor e não precisamos de containers privilegiados.

### 2.4.3 - Laboratório: preparando a VM

> **Pré-requisito:** VM Ubuntu Server 22.04/24.04 LTS com 8 vCPU, 16 GB de RAM, 100 GB de disco e acesso `sudo`.
> **Tempo estimado:** 15 a 20 minutos.

#### Passo 1 — Atualizar o sistema e instalar utilitários

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y curl gnupg apt-transport-https ca-certificates conntrack socat
```

**Resultado esperado:** os pacotes são instalados (ou aparecem como `already the newest version`) sem erros.

#### Passo 2 — Definir o hostname

```bash
sudo hostnamectl set-hostname eck-lab
```

**Como verificar:** `hostnamectl` mostra `Static hostname: eck-lab`. Esse será o nome do nó no Kubernetes.

#### Passo 3 — Desligar o swap

```bash
sudo swapoff -a
sudo sed -i.bak '/\bswap\b/ s/^/#/' /etc/fstab
```

O primeiro comando desliga o swap agora; o segundo comenta a linha de swap no `/etc/fstab` (guardando uma cópia em `/etc/fstab.bak`) para que ele continue desligado após reiniciar.

**Como verificar:**

```bash
free -h
```

**Resultado esperado:** a linha `Swap` mostra `0B`:

```
               total        used        free      shared  buff/cache   available
Mem:            15Gi       242Mi        14Gi       1.0Mi       719Mi        14Gi
Swap:             0B          0B          0B
```

#### Passo 4 — Carregar os módulos de kernel

```bash
sudo tee /etc/modules-load.d/k8s.conf <<'EOF'
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

O arquivo em `/etc/modules-load.d/` faz os módulos serem carregados automaticamente a cada boot; o `modprobe` carrega agora.

**Como verificar:**

```bash
lsmod | grep -E 'overlay|br_netfilter'
```

**Resultado esperado:** os dois módulos aparecem:

```
br_netfilter           32768  0
bridge                311296  1 br_netfilter
overlay               151552  0
```

#### Passo 5 — Parâmetros de rede e `vm.max_map_count`

```bash
sudo tee /etc/sysctl.d/99-eck.conf <<'EOF'
# /etc/sysctl.d/99-eck.conf
# Parâmetros de kernel para Kubernetes + Elasticsearch (ECK).

# --- Rede exigida pelo Kubernetes (tráfego em bridge visível ao iptables) ---
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1

# --- Exigência do Elasticsearch (memory-mapped files), ES 8.16+ / 9.x ---
vm.max_map_count                    = 1048576
EOF

sudo sysctl --system
```

O `sysctl --system` aplica todos os arquivos de `/etc/sysctl.d/` imediatamente. Como o arquivo fica gravado, os valores também valem após reiniciar.

**Como verificar:**

```bash
sysctl net.ipv4.ip_forward vm.max_map_count
```

**Resultado esperado:**

```
net.ipv4.ip_forward = 1
vm.max_map_count = 1048576
```

#### Passo 6 — Instalar e configurar o containerd

```bash
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null

# Alinhar o containerd ao systemd (cgroups):
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

**Como verificar:**

```bash
grep SystemdCgroup /etc/containerd/config.toml
systemctl is-active containerd
```

**Resultado esperado:**

```
            SystemdCgroup = true
active
```

> Se o `grep` não mostrar `SystemdCgroup = true`, a versão do containerd instalada gerou o arquivo com outra estrutura. Abra `/etc/containerd/config.toml`, localize a seção de opções do runtime `runc` e ajuste o valor manualmente antes de seguir. ⚠️ VALIDAR (comportamento do `sed` com o containerd 2.x não confirmado)

#### Checklist da Etapa 1

Rode o bloco abaixo. Todas as linhas devem mostrar **OK**:

```bash
echo -n "swap:        "; free -h | awk '/Swap/{print ($2=="0B"||$2=="0Bi"||$3=="0B")?"OK":"VERIFICAR ("$2")"}'
echo -n "vm.max_map:  "; [ "$(sysctl -n vm.max_map_count)" = "1048576" ] && echo OK || echo FALHOU
echo -n "ip_forward:  "; [ "$(sysctl -n net.ipv4.ip_forward)" = "1" ] && echo OK || echo FALHOU
echo -n "br_netfilter:"; lsmod | grep -q br_netfilter && echo " OK" || echo " FALHOU"
echo -n "containerd:  "; systemctl is-active --quiet containerd && echo OK || echo FALHOU
```

**Resultado esperado:**

```
swap:        OK
vm.max_map:  OK
ip_forward:  OK
br_netfilter: OK
containerd:  OK
```

---

## 2.5 - Etapa 2: Instalação do Kubernetes

### 2.5.1 - Kubernetes: o essencial para o curso

Kubernetes é um **orquestrador de containers**: você declara *o que* quer rodando (por exemplo, "um container com 4 GB de memória e este disco"), e o Kubernetes trabalha para manter a realidade igual à declaração. Essa ideia, descrever o **estado desejado** e deixar o sistema convergir para ele, é a base de tudo o que faremos.

Um cluster Kubernetes tem duas metades:

**Control plane** (o "cérebro"):

| Componente | Função |
|---|---|
| **kube-apiserver** | A porta de entrada. Todo comando `kubectl` conversa com ele |
| **etcd** | O banco de dados que guarda o estado do cluster |
| **kube-scheduler** | Decide em qual nó cada pod vai rodar |
| **kube-controller-manager** | Laços de controle que corrigem desvios do estado desejado |

**Nós de trabalho** (onde as cargas rodam):

| Componente | Função |
|---|---|
| **kubelet** | Agente que roda em cada nó e conversa com o container runtime |
| **container runtime** (containerd) | Executa de fato os containers |
| **kube-proxy / CNI** | Dão rede aos pods |

No laboratório, **um único nó acumula os dois papéis**. Por padrão, o control plane recebe um *taint* (`node-role.kubernetes.io/control-plane`) que impede pods comuns de rodar nele; como só temos esse nó, vamos **remover o taint** para que ele também aceite cargas.

**Objetos que você vai usar o tempo todo:**

| Objeto | O que é |
|---|---|
| **Pod** | A menor unidade do Kubernetes: um ou mais containers que rodam juntos |
| **Namespace** | Um "compartimento" lógico para organizar recursos (usaremos `elastic-system` e `elastic`) |
| **StatefulSet** | Controla pods que precisam de identidade e disco estáveis, como os nós do Elasticsearch |
| **Service** | Nome e endereço de rede estáveis para acessar um conjunto de pods |
| **PersistentVolumeClaim (PVC)** | Um pedido de disco. O Elasticsearch usa PVCs para guardar os dados de forma durável |
| **PersistentVolume (PV)** | O disco que atende a um PVC |
| **StorageClass** | A "receita" que cria PVs automaticamente para os PVCs |
| **Secret** | Guarda dados sensíveis, como senhas e certificados |

### 2.5.2 - Os componentes que vamos instalar

| Componente | Para que serve no laboratório |
|---|---|
| **kubeadm, kubelet, kubectl** | `kubeadm` cria o cluster; `kubelet` roda os pods no nó; `kubectl` é a ferramenta de linha de comando para operar o cluster |
| **Calico** (CNI) | Dá rede aos pods. Sem um CNI o nó fica `NotReady` |
| **local-path-provisioner** | StorageClass que cria PVs automaticamente em diretórios do próprio nó. É o que atende os PVCs do Elasticsearch |
| **metrics-server** | Coleta uso de CPU e memória de nós e pods, usado pelo `kubectl top` |
| **Helm** | O "gerenciador de pacotes" do Kubernetes. Instala o operator ECK a partir do chart oficial da Elastic |

> **E no ECK?** O ECK aceita dois tipos de volume: **locais** (presos a um nó, como os do `local-path`) e **de rede** (podem ser reanexados em outro nó). Os locais costumam ter bom desempenho, mas se o nó cair o pod fica `Pending` até o nó voltar. No laboratório de um nó isso não faz diferença; em produção, a escolha do armazenamento é uma decisão importante.

### 2.5.3 - Laboratório: instalando o Kubernetes

> **Pré-requisito:** Etapa 1 concluída, com o checklist todo **OK**.
> **Tempo estimado:** 30 a 45 minutos.

#### Passo 1 — Definir as versões do laboratório

As versões usadas nos comandos ficam em um arquivo de variáveis. O `source` no `~/.bashrc` faz as variáveis serem carregadas em todo terminal novo:

```bash
mkdir -p ~/eck-lab/manifests

cat <<'EOF' > ~/eck-lab/versions.env
# Versões fixadas do curso
export ECK_VERSION="3.4.1"
export STACK_VERSION="9.4.2"
export K8S_VERSION="1.31"

# Namespaces padrão do curso
export ECK_NAMESPACE="elastic-system"
export LAB_NAMESPACE="elastic"
EOF

grep -q 'eck-lab/versions.env' ~/.bashrc || echo 'source ~/eck-lab/versions.env' >> ~/.bashrc
source ~/eck-lab/versions.env
echo "ECK=$ECK_VERSION  STACK=$STACK_VERSION  K8S=$K8S_VERSION"
```

**Resultado esperado:**

```
ECK=3.4.1  STACK=9.4.2  K8S=1.31
```

#### Passo 2 — Instalar kubeadm, kubelet e kubectl

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

O `apt-mark hold` trava a versão dos pacotes: o upgrade do Kubernetes deve ser feito de forma manual e controlada, nunca por um `apt-get upgrade` comum.

**Como verificar:**

```bash
kubeadm version -o short
kubectl version --client
```

**Resultado esperado:** as duas versões começam com `v1.31`.

#### Passo 3 — Inicializar o control plane

O `--pod-network-cidr` precisa combinar com o CNI. O Calico usa `192.168.0.0/16` por padrão:

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

**Resultado esperado:** depois de alguns minutos, a mensagem:

```
Your Kubernetes control-plane has initialized successfully!
```

O `kubeadm` imprime em seguida instruções para configurar o acesso e para adicionar outros nós. Não é preciso executá-las: o próximo passo faz a configuração do acesso.

> Se o `kubeadm init` falhar no *preflight* com `conntrack not found`, instale a dependência com `sudo apt-get install -y conntrack socat` e execute o `kubeadm init` novamente.

#### Passo 4 — Configurar o `kubectl`

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes
```

**Resultado esperado:** o nó aparece como `NotReady`, porque ainda falta a rede de pods:

```
NAME      STATUS     ROLES           AGE     VERSION
eck-lab   NotReady   control-plane   3m40s   v1.31.14
```

#### Passo 5 — Instalar a rede de pods (Calico)

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/custom-resources.yaml
```

Aguarde a rede subir (1 a 2 minutos) e o nó ficar `Ready`:

```bash
kubectl get nodes -w
```

**Resultado esperado:** o status muda de `NotReady` para `Ready`. Pressione `Ctrl+C` para sair do modo de acompanhamento (`-w`).

```
NAME      STATUS     ROLES           AGE     VERSION
eck-lab   NotReady   control-plane   4m18s   v1.31.14
eck-lab   Ready      control-plane   4m28s   v1.31.14
```

#### Passo 6 — Permitir cargas no nó de control plane

Como só temos um nó, removemos o *taint* que bloqueia pods comuns:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

**Resultado esperado:** `node/eck-lab untainted`.

**Como verificar a instalação do Kubernetes:**

```bash
kubectl get nodes
kubectl get pods -A | grep -v Running
```

**Resultado esperado:** o nó está `Ready`, e o segundo comando mostra só o cabeçalho (todos os pods do sistema estão `Running`):

```
NAME      STATUS   ROLES           AGE     VERSION
eck-lab   Ready    control-plane   4m48s   v1.31.14
NAMESPACE          NAME                                       READY   STATUS    RESTARTS   AGE
```

#### Passo 7 — StorageClass dinâmica (local-path) como padrão

O Elasticsearch precisa que os PVCs sejam atendidos automaticamente:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.30/deploy/local-path-storage.yaml

kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

kubectl get storageclass
```

**Resultado esperado:** a StorageClass `local-path` aparece marcada como `(default)`:

```
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  1s
```

#### Passo 8 — Instalar o metrics-server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Em laboratório single-node, o certificado do kubelet é autoassinado: habilitamos TLS inseguro
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

**Como verificar** (aguarde cerca de 1 minuto após o patch):

```bash
kubectl top nodes
```

**Resultado esperado:** uma linha com o uso de CPU e memória do nó `eck-lab`.

#### Passo 9 — Instalar o Helm

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

**Resultado esperado:** o Helm é instalado em `/usr/local/bin/helm` e o `helm version` mostra uma versão 3.x:

```
version.BuildInfo{Version:"v3.21.3", GitCommit:"...", GitTreeState:"clean", GoVersion:"go1.26.5"}
```

#### Checklist da Etapa 2

```bash
kubectl get nodes
kubectl get storageclass
kubectl top nodes
helm version --short
```

**Resultado esperado:** nó `Ready`, `local-path (default)`, métricas do nó e versão do Helm.

---

## 2.6 - Etapa 3: Operator ECK e deploy do Elastic Stack

### 2.6.1 - A mudança de paradigma

Em uma instalação tradicional, instalar o Elastic Stack é baixar o pacote, editar o `elasticsearch.yml`, abrir portas, configurar TLS na mão, criar usuários e repetir tudo para cada nó. No ECK, **tudo isso vira um documento YAML declarativo**, e o operator executa e mantém.

O operator estende o Kubernetes com **CRDs** (Custom Resource Definitions), tipos novos de recurso como `Elasticsearch` e `Kibana`. Você aplica um manifesto; o operator observa esse recurso e cria o resto:

```
   você  ──kubectl apply──▶  recurso Elasticsearch (CRD)
                                    │  o operator observa
                                    ▼
   operator ECK ──cria──▶ StatefulSet · Pods · PVCs · Services · Secrets (TLS e senha)
```

### 2.6.2 - Instalação do operator

O ECK pode ser instalado de duas formas equivalentes:

| Método | Como | Quando usar |
|---|---|---|
| **Helm** (usado no laboratório) | Chart oficial `eck-operator` do repositório `https://helm.elastic.co` | Instalação versionada, fácil de atualizar e de parametrizar |
| **Manifestos YAML** | `crds.yaml` + `operator.yaml` publicados pela Elastic | Ambientes sem Helm |

Na instalação padrão (**cluster-wide**), o operator é instalado no namespace `elastic-system` junto com todas as CRDs e pode gerenciar recursos em todos os namespaces do cluster. Também existe a instalação **restrita**, em que o operator gerencia só alguns namespaces, usada quando o operator não pode ter permissões no cluster inteiro.

### 2.6.3 - O que o operator cria

A partir de um recurso `Elasticsearch` chamado `lab-es` e de um `Kibana` chamado `lab-kb`, o operator gera, entre outros:

| Objeto Kubernetes | Nome | Função |
|---|---|---|
| **StatefulSet** | `lab-es-es-default` | Controla os pods do `nodeSet` `default`, com identidade e disco estáveis |
| **Pod** | `lab-es-es-default-0` | O nó do Elasticsearch |
| **PVC** | `elasticsearch-data-lab-es-es-default-0` | Disco durável dos dados |
| **Service** | `lab-es-es-http` | Endpoint HTTPS do cluster (porta 9200) |
| **Service** | `lab-es-es-transport` | Comunicação interna entre os nós (porta 9300) |
| **Service** | `lab-es-es-internal-http` e `lab-es-es-default` | Serviços internos usados pelo operator e pelo StatefulSet |
| **Secret** | `lab-es-es-elastic-user` | Senha do superusuário `elastic` |
| **Secret** | `lab-es-es-http-certs-public` | Certificado TLS do HTTP e a CA pública |
| **Deployment e Pod** | `lab-kb-kb` | O Kibana |
| **Service** | `lab-kb-kb-http` | Endpoint HTTPS do Kibana (porta 5601) |

Os nomes seguem o padrão `<nome-do-recurso>-es-...` para o Elasticsearch e `<nome-do-recurso>-kb-...` para o Kibana. Por isso o Service do Kibana `lab-kb` se chama `lab-kb-kb-http`.

> Você nunca cria esses objetos à mão. Você descreve o *desejo* (`Elasticsearch`, `Kibana`), e o operator materializa e **reconcilia** o resto: se você apagar um pod, ele volta; se mudar o YAML, o cluster converge para a nova configuração.

### 2.6.4 - Anatomia do recurso Elasticsearch

O bloco central do manifesto é o **`nodeSets`**: uma lista de grupos de nós com a mesma configuração. Cada `nodeSet` tem:

| Campo | O que define |
|---|---|
| `name` | Nome do grupo (entra no nome do StatefulSet e dos pods) |
| `count` | Quantos nós o grupo tem |
| `config` | Conteúdo que vai para o `elasticsearch.yml` de cada nó (por exemplo, `node.roles`, `node.store.allow_mmap`) |
| `podTemplate` | Personalização do pod: recursos de CPU e memória, variáveis de ambiente (como `ES_JAVA_OPTS`), afinidade, tolerâncias |
| `volumeClaimTemplates` | O disco (PVC) de cada nó. O nome do volume deve ser sempre `elasticsearch-data` |

**Memória e heap.** O operator calcula o heap da JVM automaticamente a partir de `resources.limits.memory`. A variável `ES_JAVA_OPTS` sobrescreve esse cálculo. No laboratório fixamos o heap em 2 GB (`-Xms2g -Xmx2g`), metade do limite de 4 GB do container: a outra metade fica para o cache de arquivos do sistema operacional, usado pelo Lucene. Duas regras continuam valendo como em qualquer instalação: `-Xms` igual a `-Xmx` e heap de no máximo 50% da memória do container.

**CPU.** O manifesto pede 1 CPU (`requests.cpu: "1"`) e não define limite de CPU. Sem limite, o Elasticsearch pode usar todos os núcleos do nó em momentos de pico, o que é conveniente no laboratório.

### 2.6.5 - Segurança por padrão

O ECK **liga a segurança por padrão**:

- TLS em toda a comunicação, tanto HTTP quanto transport;
- uma **CA privada por cluster**, com certificados emitidos e renovados pelo operator para os nomes de DNS dos Services (por exemplo, `lab-es-es-http.elastic.svc`);
- o usuário `elastic`, com a role `superuser`, e a senha guardada no Secret `<nome>-es-elastic-user`.

Em produção, é comum trocar a CA pelo certificado da organização e integrar a um provedor de identidade. No laboratório usamos o que o operator gera.

### 2.6.6 - Formas de acesso

Os Services criados pelo operator são do tipo `ClusterIP`: só são acessíveis de dentro do cluster. Para acessar de fora:

| Forma | Como funciona | Uso |
|---|---|---|
| **`kubectl port-forward`** | Cria um túnel do terminal até o Service | Laboratório: simples, sem expor nada na rede |
| **`NodePort` / `LoadBalancer`** | Expõe o Service fora do cluster | Comum em produção |
| **Ingress** | Roteador HTTP(S) com nome de host | Produção, com vários serviços atrás de um mesmo endereço |

### 2.6.7 - Laboratório: instalando o operator e implantando o Elastic Stack

> **Pré-requisito:** Etapa 2 concluída.
> **Tempo estimado:** 30 a 40 minutos.

#### Passo 1 — Instalar o operator ECK com Helm

```bash
helm repo add elastic https://helm.elastic.co
helm repo update
helm install elastic-operator elastic/eck-operator \
  -n ${ECK_NAMESPACE} --create-namespace --version ${ECK_VERSION}
```

**Como verificar:**

```bash
kubectl -n ${ECK_NAMESPACE} get pods
kubectl get crd | grep k8s.elastic.co
kubectl -n ${ECK_NAMESPACE} logs statefulset/elastic-operator | tail -5
```

**Resultado esperado:** o pod do operator `Running` e as CRDs do ECK registradas:

```
NAME                 READY   STATUS    RESTARTS   AGE
elastic-operator-0   1/1     Running   0          18s

agents.agent.k8s.elastic.co                            2026-08-07T12:48:58Z
apmservers.apm.k8s.elastic.co                          2026-08-07T12:48:58Z
autoopsagentpolicies.autoops.k8s.elastic.co            2026-08-07T12:48:58Z
beats.beat.k8s.elastic.co                              2026-08-07T12:48:58Z
elasticmapsservers.maps.k8s.elastic.co                 2026-08-07T12:48:58Z
elasticsearchautoscalers.autoscaling.k8s.elastic.co    2026-08-07T12:48:58Z
elasticsearches.elasticsearch.k8s.elastic.co           2026-08-07T12:48:58Z
enterprisesearches.enterprisesearch.k8s.elastic.co     2026-08-07T12:48:58Z
kibanas.kibana.k8s.elastic.co                          2026-08-07T12:48:58Z
logstashes.logstash.k8s.elastic.co                     2026-08-07T12:48:58Z
packageregistries.packageregistry.k8s.elastic.co       2026-08-07T12:48:58Z
stackconfigpolicies.stackconfigpolicy.k8s.elastic.co   2026-08-07T12:48:58Z
```

> **Alternativa sem Helm (apenas referência, não execute se já instalou com Helm):**
>
> ```bash
> kubectl create -f https://download.elastic.co/downloads/eck/${ECK_VERSION}/crds.yaml
> kubectl apply -f https://download.elastic.co/downloads/eck/${ECK_VERSION}/operator.yaml
> ```

#### Passo 2 — Criar o namespace do laboratório

```bash
kubectl create namespace ${LAB_NAMESPACE}
```

**Resultado esperado:** `namespace/elastic created`.

#### Passo 3 — Criar o manifesto do Elasticsearch

```bash
cd ~/eck-lab

cat <<'EOF' > manifests/elasticsearch.yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: lab-es
spec:
  version: 9.4.2
  nodeSets:
    - name: default
      count: 1
      config:
        node.store.allow_mmap: true
      podTemplate:
        spec:
          containers:
            - name: elasticsearch
              env:
                - name: ES_JAVA_OPTS
                  value: -Xms2g -Xmx2g
              resources:
                requests:
                  memory: 4Gi
                  cpu: "1"
                limits:
                  memory: 4Gi
      volumeClaimTemplates:
        - metadata:
            name: elasticsearch-data
          spec:
            accessModes: [ReadWriteOnce]
            resources:
              requests:
                storage: 20Gi
            storageClassName: local-path
EOF
```

O que este manifesto pede:

| Campo | Valor | Significado |
|---|---|---|
| `metadata.name` | `lab-es` | Nome do cluster e prefixo de todos os objetos criados |
| `spec.version` | `9.4.2` | Versão do Elasticsearch |
| `nodeSets[0].name` / `count` | `default` / `1` | Um grupo com um nó, com todos os roles |
| `config.node.store.allow_mmap` | `true` | Mantém o uso de `mmap`, possível porque o `vm.max_map_count` foi ajustado no host |
| `ES_JAVA_OPTS` | `-Xms2g -Xmx2g` | Heap fixo de 2 GB |
| `resources` | request 4Gi / 1 CPU, limit 4Gi | Memória garantida e máxima do container |
| `volumeClaimTemplates` | 20Gi, `local-path` | Disco de 20 GB criado pela StorageClass do laboratório |

#### Passo 4 — Criar o manifesto do Kibana

```bash
cat <<'EOF' > manifests/kibana.yaml
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: lab-kb
spec:
  version: 9.4.2
  count: 1
  elasticsearchRef:
    name: lab-es
  podTemplate:
    spec:
      containers:
        - name: kibana
          resources:
            requests:
              memory: 1Gi
              cpu: 500m
            limits:
              memory: 2Gi
EOF
```

O campo `elasticsearchRef` liga o Kibana ao cluster `lab-es`. O operator configura sozinho a URL do Elasticsearch, a CA e as credenciais do Kibana: não há `kibana.yml` para editar nem enrollment token.

#### Passo 5 — Aplicar os manifestos

```bash
kubectl apply -n ${LAB_NAMESPACE} -f manifests/elasticsearch.yaml
kubectl apply -n ${LAB_NAMESPACE} -f manifests/kibana.yaml
kubectl -n ${LAB_NAMESPACE} get pods -w
```

**Resultado esperado:** os pods passam por `Pending`, `Init`, `PodInitializing` e chegam a `Running`. Aguarde os dois ficarem `1/1 Running` (1 a 3 minutos) e pressione `Ctrl+C`:

```
NAME                         READY   STATUS            RESTARTS   AGE
lab-es-es-default-0          0/1     Pending           0          0s
lab-kb-kb-5cc5cc5ff8-hpwv4   0/1     Init:0/1          0          0s
lab-es-es-default-0          0/1     Init:0/2          0          5s
lab-es-es-default-0          0/1     PodInitializing   0          11s
lab-es-es-default-0          0/1     Running           0          12s
lab-kb-kb-5cc5cc5ff8-hpwv4   0/1     Running           0          4s
```

Depois confira a saúde dos recursos:

```bash
kubectl -n ${LAB_NAMESPACE} get elasticsearch
kubectl -n ${LAB_NAMESPACE} get kibana
```

**Resultado esperado:**

```
NAME     HEALTH   NODES   VERSION   PHASE   AGE
lab-es   green    1       9.4.2     Ready   3m
NAME     HEALTH   NODES   VERSION   AGE
lab-kb   green    1       9.4.2     3m
```

> Nos primeiros minutos é normal ver o `HEALTH` do Elasticsearch como `unknown` e o do Kibana como `red`: o Kibana só fica `green` depois que o Elasticsearch termina de subir. O `kubectl get` aceita um tipo de recurso por vez quando usado com `-w`; por isso os dois comandos são separados.

#### Passo 6 — Explorar o que o operator criou

```bash
kubectl -n ${LAB_NAMESPACE} get statefulset,pod,pvc,svc,secret | grep lab-
```

**Resultado esperado:** um StatefulSet, os pods do Elasticsearch e do Kibana, um PVC `Bound` de 20Gi, os Services e vários Secrets:

```
statefulset.apps/lab-es-es-default   1/1     5m
pod/lab-es-es-default-0          1/1     Running   0          5m
pod/lab-kb-kb-5cc5cc5ff8-hpwv4   1/1     Running   0          5m
persistentvolumeclaim/elasticsearch-data-lab-es-es-default-0   Bound    pvc-65bf...   20Gi   RWO   local-path   5m
service/lab-es-es-default         ClusterIP   None             <none>        9200/TCP   5m
service/lab-es-es-http            ClusterIP   10.104.22.182    <none>        9200/TCP   5m
service/lab-es-es-internal-http   ClusterIP   10.96.184.26     <none>        9200/TCP   5m
service/lab-es-es-transport       ClusterIP   None             <none>        9300/TCP   5m
service/lab-kb-kb-http            ClusterIP   10.103.196.68    <none>        5601/TCP   5m
secret/lab-es-es-elastic-user              Opaque   1      5m
secret/lab-es-es-http-certs-public         Opaque   2      5m
...
```

Para ver a configuração completa do recurso e os eventos:

```bash
kubectl -n ${LAB_NAMESPACE} describe elasticsearch lab-es | sed -n '/Events/,$p'
kubectl -n ${LAB_NAMESPACE} get elasticsearch lab-es -o yaml | less
```

Pressione `q` para sair do `less`.

#### Passo 7 — Provar a reconciliação

Apague o pod do Elasticsearch e observe o Kubernetes recriá-lo:

```bash
kubectl -n ${LAB_NAMESPACE} delete pod lab-es-es-default-0
kubectl -n ${LAB_NAMESPACE} get pods -w
```

**Resultado esperado:** o pod passa por `Terminating`, é recriado (`Pending` → `Init` → `PodInitializing` → `Running`) com o **mesmo nome** e volta a usar o **mesmo PVC**, portanto com os mesmos dados. Pressione `Ctrl+C` quando ele estiver `1/1 Running`.

```
lab-es-es-default-0          1/1     Terminating       0          22m
lab-es-es-default-0          0/1     Pending           0          0s
lab-es-es-default-0          0/1     Init:0/2          0          1s
lab-es-es-default-0          0/1     Init:1/2          0          4s
lab-es-es-default-0          0/1     PodInitializing   0          5s
lab-es-es-default-0          1/1     Running           0          30s
```

#### Passo 8 — Obter a senha do usuário `elastic`

```bash
PASSWORD=$(kubectl -n ${LAB_NAMESPACE} get secret lab-es-es-elastic-user \
  -o go-template='{{.data.elastic | base64decode}}')
echo "Senha do elastic: $PASSWORD"
```

**Resultado esperado:** uma senha aleatória de 24 caracteres, gerada pelo operator. Anote: ela é usada para entrar no Kibana.

> A variável `PASSWORD` só existe no terminal atual. Em um terminal novo, execute este passo de novo.

#### Passo 9 — Acessar o Elasticsearch

Abra um túnel até o Service HTTP do Elasticsearch e consulte a saúde do cluster:

```bash
pkill -f "port-forward.*9200" || true
kubectl -n ${LAB_NAMESPACE} port-forward service/lab-es-es-http 9200 &
sleep 2
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/health?pretty"
```

O `pkill` encerra túneis antigos na porta 9200, o `&` deixa o `port-forward` rodando em segundo plano e o `sleep 2` dá tempo para o túnel abrir antes do `curl`. A opção `-k` aceita o certificado sem validá-lo (a validação é feita no próximo passo).

**Resultado esperado:**

```json
{
  "cluster_name" : "lab-es",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 1,
  "number_of_data_nodes" : 1,
  ...
  "unassigned_shards" : 0,
  ...
  "active_shards_percent_as_number" : 100.0
}
```

#### Passo 10 — Validar o TLS com a CA do cluster

Extraia a CA pública e o certificado do servidor do Secret criado pelo operator:

```bash
kubectl -n ${LAB_NAMESPACE} get secret lab-es-es-http-certs-public -o go-template='{{index .data "ca.crt" | base64decode}}' > ca.crt
kubectl -n ${LAB_NAMESPACE} get secret lab-es-es-http-certs-public -o go-template='{{index .data "tls.crt" | base64decode}}' > tls.crt
```

Veja para quais nomes o certificado foi emitido (*Subject Alternative Names*):

```bash
openssl x509 -in tls.crt -noout -text | grep -A1 "Subject Alternative"
```

**Resultado esperado:**

```
            X509v3 Subject Alternative Name:
                DNS:lab-es-es-http.elastic.es.local, DNS:lab-es-es-http, DNS:lab-es-es-http.elastic.svc, DNS:lab-es-es-http.elastic, DNS:lab-es-es-internal-http.elastic.svc, DNS:lab-es-es-internal-http.elastic, DNS:*.lab-es-es-default.elastic.svc
```

O certificado vale para os nomes internos do Kubernetes, **não para `localhost`**. Por isso um `curl --cacert ca.crt https://localhost:9200` falha com `no alternative certificate subject name matches target host name 'localhost'`: é o TLS funcionando corretamente. Para validar o certificado pelo túnel, use `--resolve`, que faz o nome do certificado apontar para `127.0.0.1`:

```bash
curl --cacert ca.crt --resolve "lab-es-es-http.elastic.svc:9200:127.0.0.1" -u "elastic:$PASSWORD" https://lab-es-es-http.elastic.svc:9200
```

**Resultado esperado:** a resposta do Elasticsearch, agora sem `-k`:

```json
{
  "name" : "lab-es-es-default-0",
  "cluster_name" : "lab-es",
  "cluster_uuid" : "Z80CqjewS0GgF7pINRG5KA",
  "version" : {
    "number" : "9.4.2",
    "build_flavor" : "default",
    "build_type" : "docker",
    ...
    "lucene_version" : "10.4.0",
    ...
  },
  "tagline" : "You Know, for Search"
}
```

> Dentro do cluster Kubernetes, as aplicações acessam o Elasticsearch pelo nome `https://lab-es-es-http.elastic.svc:9200` e validam o TLS com essa mesma CA, sem precisar de `-k` nem de `--resolve`.

#### Passo 11 — Acessar o Kibana

Abra um túnel até o Service do Kibana escutando em todas as interfaces da VM, para que o navegador da sua máquina consiga acessar:

```bash
pkill -f "port-forward.*5601" || true
kubectl -n ${LAB_NAMESPACE} port-forward --address 0.0.0.0 service/lab-kb-kb-http 5601 &
```

**Resultado esperado:** `Forwarding from 0.0.0.0:5601 -> 5601`.

No navegador, abra:

- **VM remota (nuvem):** `https://<IP_DA_VM>:5601`
- **VM local (VirtualBox, KVM etc.):** `https://localhost:5601` ou `https://<IP_DA_VM>:5601`

Aceite o aviso de certificado autoassinado e faça login com o usuário **`elastic`** e a senha obtida no Passo 8.

**Resultado esperado:** a página inicial do Kibana.

> O `--address 0.0.0.0` expõe o Kibana em todas as interfaces da VM. Em uma VM na internet, restrinja o acesso à porta 5601 no firewall para o seu IP.

#### Passo 12 — Carregar os dados de exemplo

No Kibana:

1. Abra a página **Integrations** pelo campo de busca global (no topo da tela) e procure por **Sample Data**.
2. Clique em **Sample Data** para abrir a página **Add data**.
3. Instale os conjuntos **Sample eCommerce orders** e **Sample web logs**, clicando em **Install data** em cada um.

**Como verificar** (no terminal da VM):

```bash
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cat/indices/kibana_sample*?v"
```

**Resultado esperado:** os dois índices aparecem, com status `yellow`:

```
health status index                        uuid                   pri rep docs.count ...
yellow open   kibana_sample_data_ecommerce rQiXec_RToWmsvLvBYCnbA   1   1       4675 ...
yellow open   kibana_sample_data_logs      ...                      1   1        ... ...
```

O `yellow` indica que as **réplicas** não foram alocadas: os índices foram criados com 1 réplica (`rep = 1`), e o Elasticsearch nunca coloca a réplica no mesmo nó do shard primário. Com um único nó, a réplica fica sem lugar.

#### Passo 13 — Ajustar as réplicas para o cluster de um nó

Remova as réplicas dos índices de exemplo e crie um template para que os índices de laboratório (`lab-*`) já nasçam sem réplicas:

```bash
curl -k -u "elastic:$PASSWORD" -X PUT "https://localhost:9200/kibana_sample_data_*/_settings" \
  -H 'Content-Type: application/json' \
  -d '{ "index": { "number_of_replicas": 0 } }'

curl -k -u "elastic:$PASSWORD" -X PUT "https://localhost:9200/_index_template/lab-defaults" \
  -H 'Content-Type: application/json' \
  -d '{ "index_patterns": ["lab-*"], "template": { "settings": { "number_of_replicas": 0 } } }'
```

**Resultado esperado:** `{"acknowledged":true}` para cada comando. Confira:

```bash
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cat/indices/kibana_sample*?v"
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/health?pretty" | grep status
```

**Resultado esperado:** os índices de exemplo com `health green` e `rep 0`, e o cluster com `"status" : "green"`.

> Isso vale **só para o laboratório**. Em produção, com vários nós, mantenha pelo menos 1 réplica: é ela que protege os dados quando um nó falha.

#### Checklist da Etapa 3

```bash
kubectl -n ${ECK_NAMESPACE} get pods
kubectl -n ${LAB_NAMESPACE} get elasticsearch lab-es
kubectl -n ${LAB_NAMESPACE} get kibana lab-kb
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cat/indices/kibana_sample*?v"
```

**Resultado esperado:** operator `Running`, `lab-es` e `lab-kb` com `HEALTH green`, e os dois índices de exemplo `green`. Se o Kibana abriu no navegador e você entrou com o usuário `elastic`, o ambiente do curso está pronto.

---

## 2.7 - Retomando o ambiente após reiniciar a VM

O Kubernetes, o operator, o Elasticsearch e o Kibana voltam sozinhos quando a VM reinicia. O que **não** volta são os túneis `port-forward` e a variável `PASSWORD`, que existem só no terminal onde foram criados. Para retomar o trabalho:

```bash
kubectl get nodes
kubectl -n elastic get elasticsearch,kibana

PASSWORD=$(kubectl -n elastic get secret lab-es-es-elastic-user \
  -o go-template='{{.data.elastic | base64decode}}')

pkill -f "port-forward" || true
kubectl -n elastic port-forward service/lab-es-es-http 9200 &
kubectl -n elastic port-forward --address 0.0.0.0 service/lab-kb-kb-http 5601 &
sleep 2
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/health?pretty" | grep status
```

**Resultado esperado:** nó `Ready`, `lab-es` e `lab-kb` `green` e `"status" : "green"`.

---

## 2.8 - Solução de problemas

Antes de tudo, consulte o status dos recursos e os eventos recentes:

```bash
kubectl -n elastic get elasticsearch,kibana
kubectl -n elastic describe elasticsearch lab-es | sed -n '/Events/,$p'
kubectl -n elastic get events --sort-by=.lastTimestamp | tail -20
```

| Sintoma | Causa provável | Correção |
|---|---|---|
| Pod do Elasticsearch em `CrashLoopBackOff` logo no início; log com `max virtual memory areas vm.max_map_count [65530] is too low` | `vm.max_map_count` não aplicado no host | Refaça o Passo 5 da Etapa 1 e apague o pod para ele ser recriado: `kubectl -n elastic delete pod lab-es-es-default-0` |
| PVC em `Pending` e pod do Elasticsearch sem agendar | Não há StorageClass padrão | Confira com `kubectl get storageclass` e refaça o Passo 7 da Etapa 2 |
| Pod em `Pending` com `Insufficient memory` ou `Insufficient cpu` no `kubectl describe pod` | A soma dos `requests` passa do que a VM tem | Confira o consumo com `kubectl top nodes` e `kubectl top pods -n elastic`; reduza os `requests` ou remova cargas que não estão em uso |
| Nada acontece depois do `kubectl apply` | Operator parado ou CRDs ausentes | `kubectl -n elastic-system get pods`, `kubectl -n elastic-system logs statefulset/elastic-operator \| tail -40` e `kubectl get crd \| grep k8s.elastic.co` |
| `port-forward` com `address already in use` | Um túnel antigo ainda usa a porta | `pkill -f "port-forward" \|\| true` e abra o túnel de novo |
| `services "lab-kb-http" not found` | Nome do Service errado | O Service do Kibana é `lab-kb-kb-http` |
| `curl --cacert` com `no alternative certificate subject name matches target host name 'localhost'` | O certificado não vale para `localhost` | Use `--resolve` (Passo 10 da Etapa 3) ou `-k` |
| Cluster `yellow` | Réplicas sem um segundo nó para alocar | Em um nó só, use `number_of_replicas: 0` (Passo 13 da Etapa 3) |
| Cluster `red` | Shard primário indisponível | Verifique disco (`df -h`), PVC e logs do pod; use `curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/allocation/explain?pretty"` |
| Disco da VM cheio | Imagens de container e PVCs | `sudo crictl rmi --prune` remove imagens sem uso; confira com `df -h /var/lib` |

Comandos rápidos de diagnóstico:

```bash
kubectl get nodes -o wide
kubectl get pods -A | grep -vi running
kubectl -n elastic get elasticsearch,kibana,pods,pvc,svc
kubectl -n elastic logs lab-es-es-default-0 | tail -40
```

---

## Resumo do capítulo

- O Elasticsearch é distribuído: um **cluster** tem **nodes** com **roles**, e cada **índice** é dividido em **shards** primários e **réplicas**.
- A instalação no ECK é feita em camadas: **preparação da VM** (swap, kernel, `vm.max_map_count`, containerd), **Kubernetes** (kubeadm, Calico, local-path, metrics-server, Helm) e **ECK** (operator e recursos `Elasticsearch` e `Kibana`).
- O operator cria sozinho StatefulSets, pods, PVCs, Services, certificados TLS e a senha do usuário `elastic`, e reconcilia o ambiente se algo sair do estado desejado.
- O acesso no laboratório é feito com `kubectl port-forward`; o certificado vale para os nomes internos do Kubernetes.
- Em um cluster de um nó, as réplicas não podem ser alocadas: no laboratório usamos `number_of_replicas: 0`.

---

## Origem do conteúdo

**2.1 e 2.2 - Introdução e arquitetura do Elasticsearch**
- [Clusters, nodes, and shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards)
- [Node roles](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards/node-roles)
- [Distributed architecture](https://www.elastic.co/docs/deploy-manage/distributed-architecture)
- [Index basics](https://www.elastic.co/docs/manage-data/data-store/index-basics)
- [Settings managed by ECK](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/settings-managed-by-eck)

**2.4 - Etapa 1: Preparação do ambiente**
- [Virtual memory (ECK)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/virtual-memory)
- [Kubernetes – Container runtimes (containerd, cgroup driver, módulos e sysctl)](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes – Installing kubeadm (swap)](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

**2.5 - Etapa 2: Instalação do Kubernetes**
- [Kubernetes – Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Kubernetes – Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Kubernetes – Cluster components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes – Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Kubernetes – Storage classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes – Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Calico – Quickstart for Kubernetes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart)
- [local-path-provisioner](https://github.com/rancher/local-path-provisioner)
- [metrics-server](https://github.com/kubernetes-sigs/metrics-server)
- [Helm – Installing Helm](https://helm.sh/docs/intro/install/)
- [Storage recommendations (ECK)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/storage-recommendations)

**2.6 - Etapa 3: Operator ECK e deploy do Elastic Stack**
- [Elastic Cloud on Kubernetes](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s)
- [Install ECK](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/install)
- [Install ECK using a Helm chart](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/install-using-helm-chart)
- [Install ECK using the YAML manifests](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/install-using-yaml-manifest-quickstart)
- [Deploy an Elasticsearch cluster](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/elasticsearch-deployment-quickstart)
- [Deploy a Kibana instance](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/kibana-instance-quickstart)
- [Connect Kibana to an Elasticsearch cluster](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/k8s-kibana-es)
- [Nodes orchestration (nodeSets)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/nodes-orchestration)
- [Node configuration](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/node-configuration)
- [Volume claim templates](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/volume-claim-templates)
- [Manage compute resources (heap e CPU)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/manage-compute-resources)
- [Accessing services (senha, Services e CA)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/accessing-services)
- [Sample data](https://www.elastic.co/docs/manage-data/ingest/sample-data)
- [Update index settings API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-put-settings)
- [Create or update index template API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-put-index-template)
- [Cluster health API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-health)

**2.8 - Solução de problemas**
- [Troubleshoot ECK](https://www.elastic.co/docs/troubleshoot/deployments/cloud-on-k8s/kubernetes)
- [Common problems (ECK)](https://www.elastic.co/docs/troubleshoot/deployments/cloud-on-k8s/common-problems)
- [Cluster allocation explain API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-allocation-explain)
