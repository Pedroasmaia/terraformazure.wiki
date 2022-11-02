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