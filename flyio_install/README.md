# Instalar o fly.io (flyctl) #

&xrArr; Para instalação no linux é necessário executar o script:

```shell
curl -L https://fly.io/install.sh | sh
```

&xrArr; Após a instalação, é necessário adicionar em `~/.bashrc` ou `~/.bash_profile` ou `~/.profile` ou `/etc/profile` o seguinte trecho:

```shell
## Variaveis para uso do fly.io

export FLYCTL_INSTALL="~/.fly"
export PATH="$FLYCTL_INSTALL/bin:$PATH"
```

&xrArr; Após, é necessário que seja realizada autenticação na plataforma: 

```shell
fly auth login
```
