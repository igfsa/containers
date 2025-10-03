# Passos #

&xrArr; Criar e iniciar o container

&xrArr; Deploy no fly.io 

&xrArr; Configuração de portas e subdomínio da Hospedagem

## Criar e iniciar o container ##

&xrArr; Para criar um container, após a [instalação do Docker](../docker_install/README.md), deverá ser criado um diretório para arquivos e aplicações que serão utilizados no container. 

&xrArr; Neste diretório, um script para Docker (geralmente um Dockerfile) deve ser criado. Este script irá conter as instruções de inicialização do container (instalação de aplicações, pastas e projetos a serem copiados, liberação de acessos e outros). 

&xrArr; A estrutura inicial é similar à esta:

```
/projeto/
├── public/          
│   └──   
|-- src
│   └──   
└── Dockerfile
```

&xrArr; O script Dockerfile é similar à este:

``` Dockerfile
# Start your image with a node base image
FROM node:18-alpine

# The /app directory should act as the main application directory
WORKDIR /app

# Copy the app package and package-lock.json file
COPY package*.json ./

# Copy local directories to the current local directory of our docker image (/app)
COPY ./src ./src
COPY ./public ./public

# Install node packages, install serve, build the app, and remove dependencies at the end
RUN npm install \
    && npm install -g serve \
    && npm run build \
    && rm -fr node_modules

EXPOSE 3000

# Start the app using serve command
CMD [ "serve", "-s", "build" ]
```

&xrArr; Após esta preparação, é necessário que o container seja iniciado. O comando abaixo demonstra esse procedimento, utilizando a saída 8088:80:

``` shell 
$ docker run -d -p 8088:80 --name welcome-to-docker
```

&xrArr; [Docker GitHub.](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## Deploy no fly.io ##

&xrArr; O [fly.io](https://fly.io/) permite hospedar virtualmente containers, rodando qualquer imagem Docker. 

&xrArr; Com o fly.io [instalado e configurado](../flyio_install/README.md), uma vez na pasta raiz do projeto, é possível iniciar a construção para o fly.io: 

```shell
fly launch --name nome-da-sua-api --no-deploy
```


&xrArr; A opção `--no-deploy` não sobe as máquinas, apenas inicia o projeto e gera um arquivo fly.tml. Caso necessário, é através dele que configurações como ambiente e build podem ser feitas. Após a alteração dessas configurações, pode ser feio o deploy do projeto. **Após a construção do projeto com `launch`, as alterações feitas são enviadas com `deploy`.**

```shell
fly deploy
```

### Valores fly.io ###

&xrArr; <https://fly.io/docs/about/pricing/#compute>

### Variáveis de Ambiente ###

&xrArr; O Fly.io permite que variáveis de ambiente sejam enviadas e armazenadas de forma segura na instância:

```shell
fly secrets set VAR='senha!@#' 
```
>Atenção: para caracteres especiais, é necessário que o texto esteja entre `' '` 

&xrArr; Este comando envia as variáveis de forma criptografada para o ambiente do fly.io.


