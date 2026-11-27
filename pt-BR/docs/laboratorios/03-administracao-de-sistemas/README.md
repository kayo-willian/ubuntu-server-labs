# Lab 03 - Administração de sistemas no Ubuntu Server

[English](../../../../docs/labs/03-system-administration/README.md) · [Índice dos laboratórios](../../README.md) · [Laboratório anterior](../02-redes-no-ubuntu-server/README.md) · [Próximo laboratório](../04-usuarios-grupos-permissoes/README.md)

## Objetivo

Começar a administrar um Ubuntu Server pela linha de comando e compreender as informações básicas, os recursos, os serviços e os componentes do sistema que um administrador precisa monitorar e gerenciar.

Este laboratório dá continuidade à configuração anterior de rede e SSH. O Ubuntu Server agora será gerenciado remotamente pelo terminal SSH do PC hospedeiro.

O foco não é memorizar comandos, mas compreender quais informações cada comando fornece e como utilizá-las durante a administração e o diagnóstico de servidores.

---

## Ambiente

O servidor utilizado neste laboratório é uma máquina virtual Ubuntu Server 24.04.4 LTS executada no VirtualBox.

A administração remota é realizada por SSH a partir do hospedeiro Ubuntu.

O servidor é acessado utilizando:

```bash
ssh -p 2222 kayo@127.0.0.1
```

A configuração NAT do VirtualBox encaminha a porta TCP `2222` do hospedeiro ao serviço SSH no Ubuntu Server.

---

## 1. Identificação do sistema

### `hostnamectl`

O comando `hostnamectl` exibe informações sobre o hostname do sistema, sistema operacional, kernel, arquitetura e ambiente de virtualização.

Utilizei esse comando para identificar as características básicas do Ubuntu Server.

Informações relevantes identificadas:

```text
Static hostname: ubuntu-server
Operating System: Ubuntu 24.04.4 LTS
Kernel: Linux 6.8.0-138-generic
Architecture: x86-64
Virtualization: VirtualBox
```

O hostname identifica o servidor como:

```text
ubuntu-server
```

O hostname é diferente do endereço IP do servidor. O hostname identifica o sistema, enquanto o endereço IP é utilizado para comunicação de rede.

Essa distinção é importante na administração de servidores porque tanto nomes quanto endereços são utilizados normalmente para identificar e acessar sistemas.

---

## 2. Informações da CPU

### `lscpu`

O comando `lscpu` exibe informações detalhadas sobre a arquitetura da CPU e os processadores disponíveis para o sistema Linux.

Utilizei-o para determinar a capacidade de CPU atribuída à máquina virtual.

As informações relevantes foram:

```text
Architecture: x86_64
CPU(s): 2
```

A máquina virtual tem duas CPUs virtuais atribuídas a ela.

O comando também identificou o processador apresentado à máquina virtual como um Intel Core i7-3770.

A maior parte das informações detalhadas retornadas por `lscpu`, como flags da CPU e informações sobre vulnerabilidades, não foi necessária para o inventário inicial do sistema.

A lição administrativa importante é saber como obter informações da CPU ao investigar desempenho do sistema ou disponibilidade de recursos.

---

## 3. Memória e swap

### `free -h`

O comando `free -h` exibe a utilização de RAM e swap do sistema em formato legível por humanos.

O servidor informou aproximadamente:

```text
Memory:
Total:       1.9 GiB
Used:        327 MiB
Available:   1.6 GiB

Swap:
Total:       2.0 GiB
Used:        0 B
```

O valor `available` é particularmente útil para determinar quanta memória está realisticamente disponível para novos processos.

A swap fornece espaço adicional de memória apoiado em armazenamento em disco. É consideravelmente mais lenta que a RAM e, em geral, não é desejável que um servidor dependa muito dela durante a operação normal.

No momento do teste, o servidor não utilizava swap.

---

## 4. Utilização de armazenamento

### `df -h`

O comando `df -h` exibe a utilização de disco dos sistemas de arquivos em formato legível por humanos.

O sistema de arquivos principal era:

```text
Filesystem: /dev/mapper/ubuntu--vg-ubuntu--lv
Mounted on: /
Size:       12G
Used:       4.7G
Available:  6.0G
Usage:      44%
```

O sistema de arquivos `/` é o sistema de arquivos raiz e contém a instalação principal do Ubuntu Server e seus arquivos associados.

O sistema também contém um sistema de arquivos separado para `/boot`:

```text
Size:       2.0G
Used:       104M
Available:  1.7G
Usage:      6%
```

A configuração de armazenamento utiliza LVM, representado por:

```text
/dev/mapper/ubuntu--vg-ubuntu--lv
```

O LVM será estudado em maior detalhe em uma tarefa futura de administração.

O comando `df` é particularmente importante no diagnóstico porque um sistema de arquivos que atinge sua capacidade máxima pode causar falhas em serviços e aplicações.

---

## 5. Serviços em execução

### `systemctl --type=service --state=running`

Servidores Linux executam muitos serviços em segundo plano que fornecem diferentes funcionalidades.

O comando `systemctl` pode ser utilizado para inspecionar e gerenciar serviços controlados pelo `systemd`.

O comando foi utilizado para identificar os serviços em execução no servidor naquele momento.

Entre os serviços observados estavam:

```text
cron.service
dbus.service
rsyslog.service
ssh.service
systemd-journald.service
systemd-networkd.service
systemd-resolved.service
systemd-timesyncd.service
systemd-udevd.service
udisks2.service
```

Alguns dos serviços mais relevantes nesta etapa são:

### `ssh.service`

Fornece acesso remoto ao servidor por SSH.

### `systemd-networkd.service`

Gerencia a configuração de rede e as interfaces de rede.

### `systemd-resolved.service`

Fornece funcionalidades de resolução DNS.

### `rsyslog.service`

Fornece funcionalidades de registro de logs do sistema.

### `cron.service`

Fornece execução de tarefas agendadas.

### `systemd-journald.service`

Coleta logs do sistema e dos serviços utilizados pela infraestrutura de registros do systemd.

O conceito importante é que as funcionalidades de um servidor são fornecidas por múltiplos serviços operando em segundo plano.

---

## 6. Compreensão dos estados de serviços

Durante a configuração anterior do SSH, o serviço SSH forneceu um exemplo prático de gerenciamento de serviços.

O estado inicial era:

```text
Active: inactive (dead)
```

O serviço foi iniciado utilizando:

```bash
sudo systemctl start ssh
```

Após iniciá-lo, o estado mudou para:

```text
Active: active (running)
```

Isso demonstrou que instalar um serviço e executar um serviço são operações diferentes.

Um pacote pode estar instalado no sistema enquanto seu serviço associado não está em execução.

Os comandos básicos de gerenciamento de serviços introduzidos neste laboratório são:

```bash
systemctl status <service>
systemctl start <service>
systemctl stop <service>
systemctl restart <service>
systemctl enable <service>
systemctl disable <service>
```

Esses comandos serão explorados em maior detalhe durante a continuação deste laboratório.

---

## 7. SSH como ferramenta de administração de servidores

O SSH agora é o principal método utilizado para administrar este Ubuntu Server.

A conexão é estabelecida a partir do hospedeiro Ubuntu utilizando:

```bash
ssh -p 2222 kayo@127.0.0.1
```

Após a autenticação, o prompt do shell muda para:

```text
kayo@ubuntu-server:~$
```

Isso indica que os comandos inseridos no terminal estão sendo executados no Ubuntu Server, e não na máquina hospedeira.

O fluxo de administração é, portanto:

```text
Ubuntu Host
     |
     | SSH
     | 127.0.0.1:2222
     v
VirtualBox NAT
     |
     | Port Forwarding
     | 10.0.2.15:22
     v
Ubuntu Server
```

Isso permite administrar o servidor sem interagir diretamente com o console da VM.

A partir deste ponto, a administração do laboratório será realizada principalmente pelo terminal SSH.

---

## 8. Inventário inicial do sistema

As informações coletadas durante a inspeção inicial podem ser resumidas como:

```text
Ubuntu Server
├── Hostname: ubuntu-server
├── OS: Ubuntu 24.04.4 LTS
├── Architecture: x86_64
├── CPU: 2 vCPUs
├── RAM: 1.9 GiB
├── Swap: 2.0 GiB
├── Root filesystem: 12 GiB
├── Root usage: 44%
├── SSH: active
└── Virtualization: VirtualBox
```

Esse tipo de inventário é útil quando um administrador recebe acesso a um servidor pela primeira vez, pois estabelece uma referência inicial dos recursos e da configuração do sistema.

---

## Diagnóstico

O serviço SSH forneceu o primeiro cenário real de diagnóstico administrativo neste projeto.

Inicialmente, o serviço SSH estava instalado, mas inativo:

```text
Active: inactive (dead)
```

O serviço foi iniciado com:

```bash
sudo systemctl start ssh
```

O serviço foi então verificado como:

```text
Active: active (running)
```

Também foi confirmado que o daemon SSH estava escutando na porta TCP 22.

A conexão remota inicialmente falhou devido a uma configuração incorreta de encaminhamento de portas do VirtualBox.

Após corrigir a regra de encaminhamento, o acesso remoto por SSH foi estabelecido com sucesso.

Isso demonstrou um princípio importante de diagnóstico:

> Verifique cada camada de um serviço antes de alterar a configuração.

Neste caso, a investigação verificou:

```text
SSH service
    ↓
SSH listening port
    ↓
VirtualBox port forwarding
    ↓
Host connection
```

---

## Principais aprendizados

* `hostnamectl` pode ser utilizado para identificar o sistema operacional, hostname, kernel, arquitetura e ambiente de virtualização.
* `lscpu` fornece informações sobre os recursos de CPU disponíveis para o Linux.
* `free -h` é útil para monitorar a utilização de RAM e swap.
* `df -h` é útil para monitorar a utilização de armazenamento dos sistemas de arquivos.
* Servidores Linux dependem de serviços em segundo plano para fornecer funcionalidades do sistema.
* `systemctl` é a interface principal para gerenciar serviços do systemd.
* Um serviço pode estar instalado sem estar ativo naquele momento.
* O SSH permite que administradores gerenciem servidores Linux remotamente pela linha de comando.
* O diagnóstico de servidores deve verificar cada camada do sistema antes de realizar alterações.
* Estabelecer uma referência inicial do sistema é útil para diagnóstico e administração futuros.

---

## Estado do laboratório

**Em andamento**

O inventário inicial do sistema e o ambiente de administração remota foram estabelecidos.

As próximas atividades terão foco na administração prática de servidores Linux, incluindo gerenciamento de serviços, atualizações do sistema, pacotes, usuários, permissões, processos, logs e outras tarefas comuns dos administradores Linux.

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
