# Kubernetes com AKS

## O que é o Kubernetes (K8s)

Kubernetes quer dizer timoneiro em grego, é um sistema Open Source para gerenciamento de contêineres.

- Criado em 2003 nomeado de BORG
- 2014 Projeto Seven of Nine
- 2015 Virou Open Source
- Principais projetos do GITHUB
- Na Azure é Nomeado AKS Azure Kubernetes Server

### Com ele podemos:

- Orquestrar Cluster
- Agendar execução de containers
- Descoberta de novos serviços
- Balanceamento de carga
- Alocação de recursos
- Monitoramento dos APPS

### Arquitetura de um Cluster

<img src="https://drive.google.com/file/d/1PMsFJfjZobiXJSsbqGQb3ZR08ABwekc-/preview" width="640" height="480" allow="autoplay"></iframe>

- **Master** é o ponto central, que recebe as configurações por meio do arquivo **.YAML**. Gerencia os **Nodes**;
- **Nodes** é a máquina ativa, aqui ficam os serviços necessários para rodar um POD, entre esses serviços está o Docker.
- **POD** funcionam como uma coleção logica dos nossos containers.

## Onde aplicar?

- Aplicação precisa ser escalada?
- Ela esta pronta para rodar em containers?
- Microsserviços devem olhar com bons olhos para Kubernetes.

Pontos que o Kubernetes contem e devem ser avaliados a necessidade:

- Replicação de Contêineres;
- Recuperação automática de containers em caso de falha;
- Rollback e balanceamento de carga;
- Verificar saúde do container.

## Componentes do K8s

- **Master Node**:
  - **ETC** é o banco de dados, responsável por armazenar todos os dados em formato chave : valor.
    🌐[Documentação útil](htpps://etcd.io/docs)
   - **API Server** é um servidor de aplicações que se comunicam com o cluster via json.

- **Workeder node:** são a representaçaõ dos serviços abaixo:
  - **Kubelet** é o a gente que faz o gerenciamento dos contêineres. Cria, modifica e verifica;
  - **Kube Proxy** mantem as configurações da rede em todos os elementos do Cluster com base em endereçamento dos IPS;
  - **POD** é aonde rodamos nosso container. Realiza escalonamento horizontal

##

##
