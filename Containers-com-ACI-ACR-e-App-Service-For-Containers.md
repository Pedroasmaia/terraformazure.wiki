# Containers com ACI ACR e App Service For Containers

## Docker Básico

- Docker é uma plataforma opensource para contêineres.
- Contêineres é a forma de empacotar aplicações de forma padronizadas
- Assim é a diferença entre usar VMs e Containers:
<center>
![Imagem](https://drive.google.com/file/d/1LxdOW5eia7Cg1w9BYYV8BpkIokVJpJz9/preview)
</center>

### Principais diferenças:

- **Hypervisor** é um monitor da máquina virtual. É um processo que cria e roda máquinas virtuais, compartilhando os recursos da infraestrutura com as VMs.
- **Runtime** responsável pela execução dos contêineres.

## Principais vantagens do contêineres

- Economia de recursos
- Menor Tamanho
- Inicialização mais rápida
- Atualizações simplificadas
- Problemas de Deploy:
  - Desenvolvedor usa o mesmo ambiente do de produção

## Componentes do Docker

- **Docker Daemon** é o software do Docker, podemos usar o REST API ou o Docker CLI.
- **Docker Image** é uma imagem que contem todos os dados para rodar o nosso container.
- **Docker Container** Criado a partir de uma imagem.
- **Dockerfile** Escrito tudo o que precisaremos na nossa imagem.
- **Docker Compose** Definirmos cada aplicação por conteiner
- **Docker Swarm** é onde podemos orquestrar nossos contêineres. Similar ao Kubernetes

## Principais comandos do Docker

- **Docker Version** para ver a versão do Docker;
- **Docker** images para listar as imagens do host;
- **Docker search** + parametro para procurar a imagem;
- **Docker image pull** + nome da imagem para coloca-la na nossa máquina;
- **Docker run** + nome da imagem;
- **Docker ps** verifica o conteiner;
- **Docker status** verifica o status conteiner;
- **Docker inspect** passando o Id ou alias;
- **Docker rmi** Deleta a imagem;
- **Docker exec** passa o comando pra dentro do conteiner;
- **Docker start** inicia o comando;
- **Docker stop** para o comando.

## ACR | Azure Container Registry

Nos permite gerenciar imagens e itens de contêineres de forma privada. É um concorrente de Docker Hub.

### Porque usar?

- Tamanho de Imagens;
- Imagens na VNET Do azure, facilitando nas entregas;
- Confiabilidade;
- Autenticação, utilizando também o Azure AD;
- Múltiplas regiões do Azure na camada Premium.

## Usando a Imagem do ACR Localmente

```powershell
az acr login --name nomedoacr

docker pull linkdoracr/nomedaimagem

docker run -d -p 8080:80 linkdoconteiner
# Numero da porta + link do conteiner
```

## ACI Azure Container Instances

Oferece uma maneira de excecutar um conteiner sem a necessidade de ter uma máquina virtual

- Um DNS com um IP público, e podemos liberar portas

## App Service For Container

Um Web App que hospeda uma imagem docker