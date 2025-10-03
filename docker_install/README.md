# Instalar o Docker #

&xrArr; Para utilizar o Docker, as ferramentas Docker Engine e Docker Desktop precisam ser instaladas, pois o Engine é o coração da aplicação, rodado em uma VM, enquanto o Desktop é a interface. 

&xrArr; Por rodar em uma VM, o Docker precisa que o kvm esteja habilitado. [Verificar KVM.](https://docs.docker.com/desktop/setup/install/linux/#kvm-virtualization-support) Para executar o kvm, portanto também o Docker dentro de uma VM, são necessários [passos adicionais.](./nested_virtualization.md)

## Docker engine ## 

&xrArr; Para instalar o Docker Engine, é necessário adicionar o repositório apt do Docker às fontes do sistema: 

```shell
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

&xrArr; Após, os pacotes Docker devem ser instalados:

```shell
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

&xrArr; Uma verificação pode ser feita com:

```shell
sudo docker run hello-world
```

&xrArr; [Documentação.](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## Docker Desktop ##

&xrArr; Para a instalação do Docker Desktop, é necessário que o pacote seja baixado. [Debian.](https://desktop.docker.com/linux/main/amd64/docker-desktop-amd64.deb?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-linux-amd64&_gl=1*1ec4021*_gcl_au*OTQ0NTQ5NTc2LjE3NDc2MjY4ODE.*_ga*NjA1NzkxNTUxLjE3NDc2MjY4ODI.*_ga_XJWPQMJYHQ*czE3NDc2OTYyODckbzckZzEkdDE3NDc2OTY4OTIkajYwJGwwJGgwJGRlOTFQZ3hwRjRFZjdtWjdyaXBVY3U3ZVNDMnpRX3lMUk9B)

&xrArr; Na pasta onde o pacote estiver armazenado, o comando para instalação deve ser executado: 

```shell
sudo apt-get install ./docker-desktop-amd64.deb
```

&xrArr; O Docker Desktop pode ser iniciado com o seguinte comando: 

```shell
systemctl --user start docker-desktop
```

## Sign In ##

&xrArr; O Docker utiliza o Pass para armazenar as credenciais em arquivos GPG. Antes de entrar em uma conta, o Pass deve ser inicializado na máquina.

&xrArr; Primeiro devee ser gerada uma chave GPG para inicializar o Pass: 

```shell
gpg --generate-key
```
>Será solicitado nome e email além da criação de uma senha. 

&xrArr; O GPG gera um par de chaves e no terminal será exibido uma mensagem com um identificador GPG:

```shell
...
pubrsa3072 2022-03-31 [SC] [expires: 2024-03-30]
 3ABCD1234EF56G78
uid          Molly <molly@example.com>
```

&xrArr; Este GPG ID será utilizado na inicialização do Pass:

```shell
pass init <your_generated_gpg-id_public_key>
```

&xrArr; Após estes passos, será possível entrar na conta utilizando a máquina. 