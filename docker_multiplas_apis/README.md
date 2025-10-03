# Múltiplas API's em um container # 

&xrArr; É possível executar várias API's em um mesmo container e em apenas uma VM, configurando cada API em uma pasta diferente e também executando em uma porta diferente. 

## Criar e iniciar o container ##

&xrArr; Para criar um container em uma VM com múltiplas API's, é necessário que o diretório base possua todos os projetos a serem implementados na API.  

&xrArr; É necessário que exista um script para configurar um servidor Web, que fará o redirecionamento de portas. No caso será utilizado o `nginx`. Também é necessário um arquivo `supervisord.conf`, que irá iniciar as API's e após o deploy, para o `fly.io`, será criado um arquivo `fly.toml`, que possui as regras da VM. 

&xrArr; Um arquivo `Dockerfile` também será utilizado.

&xrArr; A estrutura inicial de pastas do projeto é similar à esta:

```
/multi-api-fly/
├── api1-publish/
│   └── Api1.dll (e demais arquivos publicados)
├── api2-publish/
│   └── ...
├── api3-publish/
│   └── ...
├── nginx/
│   └── nginx.conf
├── Dockerfile
├── fly.toml (gerado pelo `fly launch`)
├── supervisord.conf
```

&xrArr; O script Dockerfile é similar à este:

``` Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app

# Copia as APIs publicadas
COPY api1/ /app/api1-publish/
COPY api2/ /app/api2-publish/
COPY api3/ /app/api3-publish/

# Instala Nginx
RUN apt-get update && apt-get install -y nginx supervisor && rm -rf /var/lib/apt/lists/*

# Copia conf do nginx
COPY nginx/nginx.conf /etc/nginx/nginx.conf

# Arquivo supervisor para iniciar as 3 APIs
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# Expõe porta 80
EXPOSE 80

# Entrypoint
CMD ["/usr/bin/supervisord"]
```

&xrArr; O script `nginx.conf` é similar à este:

```
events {}

http {
    server {
        listen 80;

        location /api1/ {
            proxy_pass http://localhost:5000/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            rewrite ^/api1(/.*)$ $1 break;
        }

        location /api2/ {
            proxy_pass http://localhost:5001/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            rewrite ^/api2(/.*)$ $1 break;
        }

        location /api3/ {
            proxy_pass http://localhost:5002/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            rewrite ^/api3(/.*)$ $1 break;
        }
    }
}
```
> As linhas a seguir garantem o redirecionamento completo da aplicação, permitindo que um [link de encaminhamento](./README.md#redirecionamento-de-url) direcione corretamente:
> 
>           proxy_pass http://localhost:5001/;
> 
>           proxy_set_header Host $host;
> 
>           proxy_set_header X-Real-IP $remote_addr;
> 
>           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
> 
>           rewrite ^/api1(/.*)$ $1 break; 
> Permite o uso de url's externas para acessar o endereço.

&xrArr; O script `supervisord.conf` é similar à este:

```
[supervisord]
nodaemon=true

[program:api1]
environment=ASPNETCORE_URLS=http://0.0.0.0:5000
command=dotnet /app/api1/api1.dll
autorestart=true

[program:api2]
environment=ASPNETCORE_URLS=http://0.0.0.0:5001
command=dotnet /app/api2/api2.dll
autorestart=true

[program:api3]
environment=ASPNETCORE_URLS=http://0.0.0.0:5002
command=dotnet /app/api3/api3.dll
autorestart=true

[program:nginx]
command=/usr/sbin/nginx -g "daemon off;"
autorestart=true
```

&xrArr; Em ambos scripts, a configuração das portas de cada API (`5000`, `5001` e `5002`) é indicada.

&xrArr; Após esta preparação, é necessário que o fly.io seja produzido, porém não inicializado, assim gerando o script `fly.toml`. 

``` shell
$ fly launch --name nome-da-api --no-deploy
```

&xrArr; O arquivo deve possuir as configurações como abaixo:

``` 
# fly.toml app configuration file generated for webapp-wispy-resonance-1962 on 2025-05-20T21:55:35-03:00
#
# See https://fly.io/docs/reference/configuration/ for information about how to use this file.
#

app = 'webapp-wispy-resonance-1962'
primary_region = 'gru'

[build]
  dockerfile = "Dockerfile"

[env]
  ASPNETCORE_URLS = "http://+:5000"

[http_service]
  internal_port = 80
  force_https = true
  auto_stop_machines = 'stop'
  auto_start_machines = true
  min_machines_running = 0
  processes = ['app']

[[services]]
  internal_port = 80
  protocol = "tcp"

  [[services.ports]]
    handlers = ["http"]
    port = 80

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443

[[vm]]
  memory = '256mb'
  cpu_kind = 'shared'
  cpus = 1
```
> O arquivo possui as configurações de portas e máquina para a instância do fly.io

&xrArr; Após a configuração com os arquivos acima, o deploy do projeto pode ser feito: 

``` shell
$ fly deploy
```

&xrArr; Depois da configuração e do primeiro deploy, para realizar alterações dos projetos, basta construir a aplicação atualizada na pasta base do projeto e realizar o deploy no fly. 

## Redirecionamento de url ##

&xrArr; Para utilizar a aplicação em uma instância virtual através de outro endereço, regras de roteamento devem ser configuradas. 

&xrArr; O exemplo utiliza uma webapi construída com .net e um domínio hospedado na Hostgator.

### O projeto .net ###

&xrArr; Em Program.cs, devem ser inseridas as configurações de caminho base (`app.UsePathBase();`, necessário incluir `using Microsoft.OpenApi.Models;`). Caso seja utilizados controllers, configurações de roteamento e mapeamento adicionais são necessárias. 

``` csharp
using Microsoft.OpenApi.Models;
...
app.UsePathBase("/webapp");

// Necessário apenas ao usar controllers
app.UseRouting();
...
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers();
});
...
```

&xrArr; O fly.io faz o redirecionamento HTTPS, então esta função não precisa ser incluída no projeto .net. As configurações em JSON também não precisam ser incluídas.

``` c5sharp
...
app.UseHttpsRedirection();
...
```

### Subdomínio Hostgator ###

&xrArr; Com a máquina já criada, é necessário configurar o subdomínio na hospedagem. 

&xrArr; No cPanel, em Domínios &rarr; Editor de Zona DNS, no domínio desejado deve ser incluído um registro A e um registro AAAA. 

&xrArr; No Campo nome deve ser inserido subdomínio.domínio.com para os dois registros. No registro A, o endereço IPV4 deve ser inserido e no AAAA deve ser inserido o endereço IPV6. 
