# Lab 02 - Redes no Ubuntu Server

[English](../../../../docs/labs/02-ubuntu-server-networking/README.md) · [Índice dos laboratórios](../../README.md) · [Laboratório anterior](../01-instalacao/README.md) · [Próximo laboratório](../03-administracao-de-sistemas/README.md)

## Objetivo

Compreender a configuração e a operação básica de redes de um Ubuntu Server, incluindo interfaces de rede, endereçamento IP, roteamento, DNS, testes de conectividade e administração remota por SSH.

O objetivo deste laboratório não era modificar a configuração de rede, mas compreender como o Ubuntu Server lida com redes e verificar se o servidor estava corretamente conectado e acessível.

---

## Ambiente

A VM Ubuntu Server foi configurada utilizando o VirtualBox com um adaptador de rede NAT.

O servidor recebeu sua configuração de rede automaticamente via DHCP.

---

## 1. Identificação das interfaces de rede

### `ip addr`

O comando `ip addr` exibe as interfaces de rede e os endereços IP configurados no sistema Linux.

Utilizei esse comando para identificar a interface de rede atribuída à VM Ubuntu Server e verificar seu endereço IPv4.

A interface principal identificada foi:

```text
enp0s3
```

O servidor recebeu o seguinte endereço IPv4:

```text
10.0.2.15/24
```

A interface loopback também estava presente:

```text
lo
127.0.0.1/8
```

A interface `enp0s3` estava ativa e configurada via DHCP.

No Cisco IOS, um equivalente conceitual para verificar rapidamente as interfaces e seus endereços IP seria:

```text
show ip interface brief
```

Os comandos não são equivalentes em sintaxe ou saída, mas ambos são utilizados normalmente para obter uma visão rápida das interfaces de rede e do endereçamento.

---

## 2. Tabela de roteamento

### `ip route`

O comando `ip route` exibe a tabela de roteamento utilizada pelo sistema Linux.

O servidor possuía as seguintes rotas relevantes:

```text
default via 10.0.2.2 dev enp0s3
10.0.2.0/24 dev enp0s3
```

O gateway padrão era:

```text
10.0.2.2
```

A rede diretamente conectada era:

```text
10.0.2.0/24
```

A rota padrão permite que o tráfego destinado a redes fora da rede local `10.0.2.0/24` seja encaminhado por `10.0.2.2`.

Uma comparação conceitual no Cisco IOS seria:

```text
show ip route
```

---

## 3. Testes de conectividade

A conectividade de rede foi testada em diferentes níveis para determinar se o servidor conseguia se comunicar com a rede local, endereços IP externos e nomes de domínio.

### Gateway local

```bash
ping -c 4 10.0.2.2
```

O teste foi bem-sucedido, sem perda de pacotes.

Isso verificou a conectividade com o gateway padrão configurado.

### Endereço IP externo

```bash
ping -c 4 8.8.8.8
```

O teste foi bem-sucedido com:

```text
0% packet loss
```

Isso confirmou que o servidor conseguia alcançar um endereço IP externo.

### Nome de domínio

```bash
ping -c 4 google.com
```

O teste também foi bem-sucedido.

Isso foi importante porque testou não apenas a conectividade de rede, mas também a resolução de nomes DNS.

---

## 4. Configuração DNS

### `resolvectl status`

O comando `resolvectl status` foi utilizado para inspecionar a configuração DNS utilizada pelo sistema naquele momento.

O servidor DNS configurado era:

```text
10.0.2.3
```

O domínio de busca DNS era:

```text
home
```

Como `ping google.com` foi bem-sucedido, a resolução DNS funcionava corretamente no teste.

---

## 5. Configuração do Netplan

O Ubuntu Server utiliza o Netplan como camada de configuração das interfaces de rede.

O arquivo de configuração Netplan disponível foi identificado com:

```bash
ls /etc/netplan/
```

A configuração foi então inspecionada com:

```bash
sudo cat /etc/netplan/50-cloud-init.yaml
```

A configuração continha:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Essa configuração significa que a interface `enp0s3` obtém sua configuração IPv4 automaticamente via DHCP.

Nenhuma configuração manual de IP estático foi aplicada durante este laboratório.

---

## 6. Estado da rede e `networkctl`

### `sudo netplan status`

O comando foi utilizado para verificar o estado atual da configuração do Netplan.

### `networkctl status enp0s3`

O comando `networkctl` forneceu informações adicionais sobre a interface de rede.

A interface foi apresentada como:

```text
State: routable (configured)
```

A interface estava online e tinha DHCP4 configurado.

As informações relevantes incluíam:

```text
DHCP4: 10.0.2.2
DNS: 10.0.2.3
Driver: e1000
Speed: 1Gbps
Duplex: full
MTU: 1500
```

Isso forneceu uma visão mais detalhada de como a interface de rede estava operando.

---

## 7. Administração remota por SSH

Após verificar a configuração de rede do servidor, a etapa seguinte foi acessar o Ubuntu Server remotamente, em vez de interagir com o console da VM.

O OpenSSH Server havia sido instalado durante a instalação do Ubuntu Server.

### Verificação do serviço SSH

Inicialmente, o serviço foi encontrado inativo:

```bash
sudo systemctl status ssh
```

O estado relevante era:

```text
Active: inactive (dead)
```

Isso demonstrou uma distinção importante:

Instalar um serviço não significa necessariamente que ele esteja em execução naquele momento.

O serviço SSH foi iniciado com:

```bash
sudo systemctl start ssh
```

Após iniciá-lo, o estado foi verificado novamente:

```bash
sudo systemctl status ssh
```

O serviço então estava:

```text
Active: active (running)
```

A saída também confirmou que o `sshd` estava escutando na porta 22:

```text
Server listening on 0.0.0.0 port 22.
Server listening on :: port 22.
```

---

## 8. Verificação da porta de escuta SSH

Os sockets de escuta foram verificados com:

```bash
sudo ss -tlnp | grep :22
```

O resultado mostrou:

```text
LISTEN ... 0.0.0.0:22
LISTEN ... [::]:22
```

Isso confirmou que o servidor SSH estava escutando conexões de entrada na porta TCP 22.

O comando `ss` é útil ao diagnosticar serviços porque permite ao administrador verificar se um processo realmente está escutando na porta de rede esperada.

---

## 9. Encaminhamento de portas NAT do VirtualBox

A VM Ubuntu Server utiliza uma rede NAT.

Por isso, o hospedeiro Ubuntu não pode simplesmente conectar-se diretamente ao endereço `10.0.2.15` do convidado como se ambas as máquinas estivessem conectadas à mesma rede física.

Uma regra de encaminhamento de portas NAT do VirtualBox foi configurada para disponibilizar o serviço SSH.

O encaminhamento foi configurado como:

```text
Host: 127.0.0.1:2222
        |
        v
Guest: 10.0.2.15:22
```

Isso significa que uma conexão à porta `2222` no hospedeiro Ubuntu é encaminhada pelo VirtualBox à porta `22` no Ubuntu Server.

---

## 10. Diagnóstico SSH

A primeira tentativa de conexão remota falhou:

```bash
ssh -p 2222 kayo@127.0.0.1
```

A conexão retornou:

```text
kex_exchange_identification: read: Connection reset by peer
Connection reset by 127.0.0.1 port 2222
```

Também foi realizado um teste de conectividade na porta encaminhada:

```bash
nc -vz 127.0.0.1 2222
```

O resultado indicou que a conexão estava sendo recusada.

Nesse momento, já havia sido verificado que o serviço SSH dentro do servidor estava em execução e escutando na porta 22.

O problema acabou sendo identificado como uma configuração incorreta de porta na regra de encaminhamento do VirtualBox.

Após corrigir a porta encaminhada, a conexão SSH foi tentada novamente.

---

## 11. Acesso remoto bem-sucedido

A conexão SSH final foi bem-sucedida utilizando:

```bash
ssh -p 2222 kayo@127.0.0.1
```

Após a autenticação, o servidor exibiu:

```text
Welcome to Ubuntu 24.04.4 LTS
```

O prompt do shell mudou para:

```text
kayo@ubuntu-server:~$
```

Isso confirmou que a sessão de terminal estava sendo executada no Ubuntu Server.

A distinção importante é:

```text
kayo@ubuntu:~$
```

representa a máquina hospedeira Ubuntu, enquanto:

```text
kayo@ubuntu-server:~$
```

representa o Ubuntu Server executado dentro da VM.

A partir desse ponto, o Ubuntu Server será administrado principalmente por SSH a partir do terminal do PC hospedeiro.

---

## Resumo do diagnóstico

| Problema | Investigação | Solução |
| --- | --- | --- |
| Serviço SSH estava inativo | `systemctl status ssh` | Iniciado com `systemctl start ssh` |
| Conexão SSH estava sendo reiniciada | Verificação do serviço SSH e das portas de escuta | Confirmado que `sshd` escutava na porta 22 |
| Hospedeiro não conseguia conectar à porta 2222 | `nc -vz 127.0.0.1 2222` | Corrigido o encaminhamento de portas do VirtualBox |
| Conexão SSH bem-sucedida | `ssh -p 2222 kayo@127.0.0.1` | Administração remota estabelecida |

---

## Principais aprendizados

* As interfaces de rede Linux podem ser inspecionadas com `ip addr`.
* As informações de roteamento Linux podem ser inspecionadas com `ip route`.
* O gateway padrão determina para onde o tráfego fora da rede local é encaminhado.
* A configuração DNS pode ser inspecionada com `resolvectl status`.
* O Netplan define a configuração de rede aplicada ao Ubuntu Server.
* `networkctl` fornece informações detalhadas sobre o estado das interfaces de rede.
* Um serviço pode estar instalado sem estar ativo naquele momento.
* `systemctl` é utilizado para inspecionar e gerenciar serviços do sistema.
* `ss` pode verificar se um serviço está escutando em uma porta de rede.
* O SSH fornece acesso remoto ao servidor pela linha de comando.
* O NAT do VirtualBox exige encaminhamento de portas quando o hospedeiro precisa acessar um serviço executado dentro do convidado.
* O diagnóstico deve isolar cada camada da conexão, em vez de alterar várias configurações simultaneamente.
* Agora o Ubuntu Server pode ser administrado remotamente pelo terminal do PC hospedeiro por SSH.

---

## Estado do laboratório

**Concluído**

O ambiente básico de redes do Ubuntu Server foi inspecionado e validado, e a administração remota por SSH foi estabelecida com sucesso.

As próximas tarefas de administração do servidor serão realizadas remotamente pelo terminal SSH, em vez do console da VM.

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
