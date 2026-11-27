# Lab 06 — Servidor web

[English](../../../../docs/labs/06-web-server/README.md) · [Índice dos laboratórios](../../README.md) · [Laboratório anterior](../05-pacotes-e-atualizacoes/README.md)

## Objetivo

Implantar um servidor web básico no Ubuntu Server utilizando Nginx e torná-lo acessível a partir da máquina hospedeira por meio do encaminhamento de portas do VirtualBox.

O laboratório aborda gerenciamento de serviços, portas TCP, requisições HTTP, arquivos de configuração do Nginx e implantação de conteúdo web básico.

---

## Ambiente

| Item | Configuração |
| --- | --- |
| Sistema operacional | Ubuntu Server 24.04.4 LTS |
| Virtualização | VirtualBox |
| Servidor web | Nginx |
| Protocolo | HTTP |
| Porta do servidor | TCP 80 |
| Porta do hospedeiro | TCP 8080 |
| Encaminhamento de portas | NAT do VirtualBox |

---

## 1. Instalação do Nginx

O Nginx foi instalado utilizando APT:

```bash
sudo apt install nginx
```

Após a instalação, o serviço foi verificado com:

```bash
sudo systemctl status nginx
```

O serviço estava em execução com sucesso:

```text
Active: active (running)
```

O serviço também foi exibido como:

```text
enabled
```

indicando que o Nginx está configurado para iniciar automaticamente durante a inicialização do sistema.

---

## 2. Teste local do servidor web

O servidor Nginx foi testado diretamente a partir do Ubuntu Server:

```bash
curl http://localhost
```

O servidor retornou a página HTML padrão do Nginx.

Isso confirmou que o Nginx estava instalado corretamente e respondendo localmente a requisições HTTP.

---

## 3. Verificação das portas de escuta

As portas TCP de escuta do servidor foram inspecionadas com:

```bash
sudo ss -tlnp
```

O Nginx foi encontrado escutando em:

```text
0.0.0.0:80
[::]:80
```

Uma consulta mais específica também foi utilizada:

```bash
sudo ss -tlnp | grep nginx
```

Resultado:

```text
LISTEN  0  511  0.0.0.0:80  0.0.0.0:*  users:(("nginx"...))
LISTEN  0  511  [::]:80     [::]:*     users:(("nginx"...))
```

Isso confirmou que o Nginx estava escutando conexões HTTP na porta TCP 80.

---

## 4. Encaminhamento de portas do VirtualBox

Como a máquina virtual utilizava rede NAT, uma regra de encaminhamento de portas do VirtualBox foi configurada.

| Campo | Valor |
| --- | --- |
| Nome | HTTP |
| Protocolo | TCP |
| IP do hospedeiro | `127.0.0.1` |
| Porta do hospedeiro | `8080` |
| IP do convidado | Padrão |
| Porta do convidado | `80` |

Isso criou o seguinte caminho:

```text
Host Machine
127.0.0.1:8080
       │
       │ VirtualBox NAT
       ▼
Ubuntu Server
      :80
       │
       ▼
     Nginx
```

---

## 5. Acesso ao Nginx a partir do hospedeiro

O servidor web foi acessado com sucesso a partir da máquina hospedeira utilizando um navegador web:

```text
http://127.0.0.1:8080
```

A página padrão do Nginx foi exibida com sucesso.

Isso confirmou que o serviço não apenas funcionava localmente, mas também estava acessível pela configuração de encaminhamento de portas do VirtualBox.

---

## 6. Diretório raiz web do Nginx

O diretório web padrão do Nginx foi inspecionado:

```bash
ls -l /var/www/html
```

O diretório continha:

```text
index.nginx-debian.html
```

A página padrão foi inspecionada com:

```bash
sudo cat /var/www/html/index.nginx-debian.html
```

Isso demonstrou que o Nginx serve conteúdo web a partir de `/var/www/html` nesta configuração.

---

## 7. Criação de uma página web personalizada

Uma página HTML personalizada foi criada:

```bash
sudo nano /var/www/html/index.html
```

O seguinte conteúdo foi utilizado:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Ubuntu Server Lab</title>
</head>
<body>
    <h1>Ubuntu Server</h1>
    <p>Nginx is running successfully.</p>
    <p>Lab 06 - Web Server</p>
</body>
</html>
```

Após criar a página, o servidor foi testado localmente:

```bash
curl http://localhost
```

O conteúdo HTML personalizado foi retornado com sucesso.

---

## 8. Teste final no navegador

A página personalizada foi acessada a partir da máquina hospedeira:

```text
http://127.0.0.1:8080
```

O navegador exibiu:

```text
Ubuntu Server

Nginx is running successfully.

Lab 06 - Web Server
```

Isso confirmou o caminho completo de comunicação da máquina hospedeira ao servidor web executado dentro da VM Ubuntu Server.

---

## Fluxo de comunicação

```text
Web Browser
     │
     │ HTTP :8080
     ▼
127.0.0.1
     │
     │ VirtualBox Port Forwarding
     ▼
Ubuntu Server VM
     │
     │ TCP :80
     ▼
   Nginx
     │
     ▼
/var/www/html/index.html
     │
     ▼
   HTML Response
```

---

## Comandos praticados

| Comando | Finalidade |
| --- | --- |
| `sudo apt install nginx` | Instalar Nginx |
| `sudo systemctl status nginx` | Verificar estado do serviço Nginx |
| `curl http://localhost` | Testar HTTP localmente |
| `sudo ss -tlnp` | Exibir sockets TCP de escuta |
| `sudo ss -tlnp \| grep nginx` | Exibir sockets de escuta do Nginx |
| `ls -l /var/www/html` | Listar conteúdo do diretório raiz web |
| `sudo cat <file>` | Ler um arquivo protegido |
| `sudo nano <file>` | Editar um arquivo com privilégios administrativos |

---

## Principais aprendizados

* O Nginx é um servidor web capaz de servir conteúdo HTTP.
* Serviços podem ser gerenciados com `systemctl`.
* A porta TCP 80 é utilizada pelo serviço HTTP do Nginx neste laboratório.
* `ss` pode identificar serviços de rede em escuta.
* `curl` pode testar um serviço HTTP diretamente a partir do servidor.
* `/var/www/html` é o diretório raiz web utilizado na configuração padrão do Nginx neste laboratório.
* O NAT do VirtualBox pode disponibilizar um serviço de uma VM ao hospedeiro por meio do encaminhamento de portas.
* A porta do hospedeiro e a porta do convidado não precisam ser iguais.
* Um serviço estar acessível localmente não significa automaticamente que esteja acessível a partir de outra máquina.

---

## Estado do laboratório

**Concluído**

Um servidor web Nginx funcional foi implantado no Ubuntu Server, testado localmente, disponibilizado por meio do encaminhamento de portas do VirtualBox e acessado com sucesso a partir da máquina hospedeira.

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
