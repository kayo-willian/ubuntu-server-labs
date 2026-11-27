# Lab 01 - Instalação do Ubuntu Server

[English](../../../../docs/labs/01-installation/README.md) · [Índice dos laboratórios](../../README.md) · [Próximo laboratório](../02-redes-no-ubuntu-server/README.md)

## Visão geral

Este laboratório documenta a instalação manual e a configuração inicial do Ubuntu Server 24.04 LTS em uma máquina virtual no VirtualBox.

A instalação foi realizada manualmente, em vez de utilizar o VirtualBox Unattended Installation, para compreender o processo de instalação, a configuração inicial do sistema e as decisões envolvidas na implantação de um servidor Linux.

## Objetivo do laboratório

O objetivo deste laboratório era:

* Instalar o Ubuntu Server 24.04 LTS em uma máquina virtual.
* Compreender as principais etapas do processo de instalação do Ubuntu Server.
* Configurar os parâmetros iniciais de rede e armazenamento.
* Criar um usuário administrativo local.
* Configurar o hostname do servidor.
* Instalar o OpenSSH Server para futura administração remota.
* Realizar a primeira inicialização e verificar se a instalação foi concluída com sucesso.
* Começar a explorar o sistema de arquivos e a linha de comando do Linux.

## Ambiente

### Sistema hospedeiro

| Componente | Especificação |
| --- | --- |
| Sistema operacional | Ubuntu Linux |
| CPU | Intel Core i7-3770 |
| RAM | 16 GB DDR3 |
| Armazenamento | SSD de 120 GB |
| Virtualização | VirtualBox |

### Máquina virtual

| Componente | Especificação |
| --- | --- |
| Nome da VM | `Ubuntu-Server-Lab` |
| Sistema operacional | Ubuntu Server 24.04 LTS |
| ISO | `ubuntu-24.04.4-live-server-amd64.iso` |
| CPU | 2 vCPU |
| RAM | 2048 MB |
| Disco | 25 GB |
| Tipo de disco | VDI |
| Alocação de armazenamento | Alocado dinamicamente |
| Rede | NAT |

## Instalação

### Tipo de instalação

A opção de instalação padrão **Ubuntu Server** foi selecionada.

A opção **Ubuntu Server (minimized)** não foi selecionada.

A instalação padrão foi escolhida porque o objetivo deste laboratório é conhecer o ambiente Ubuntu Server e suas ferramentas de administração antes de otimizar o sistema para consumo mínimo de recursos.

### Configuração de rede

A máquina virtual foi configurada com um adaptador de rede **NAT** no VirtualBox.

Inicialmente, o Ubuntu Server foi deixado para obter sua configuração de rede automaticamente via DHCP.

Um endereço IP estático intencionalmente não foi configurado durante a instalação.

A configuração de rede e o endereçamento estático serão estudados separadamente para que os conceitos sejam compreendidos, em vez de configurados sem contexto.

### Configuração de armazenamento

A máquina virtual utiliza um disco VDI de 25 GB alocado dinamicamente.

A configuração automática de armazenamento fornecida pelo instalador do Ubuntu foi selecionada.

Um esquema de armazenamento personalizado não foi utilizado.

Essa decisão foi intencional porque o particionamento manual introduz conceitos adicionais que não são necessários para a primeira instalação.

O objetivo inicial era familiarizar-se com o Ubuntu Server antes de estudar a estrutura do sistema de arquivos e o gerenciamento de partições em maior detalhe.

### Usuário e hostname

Um usuário local foi criado durante a instalação:

```text
Username: kayo
Hostname: ubuntu-server
```

A conta de usuário foi utilizada para o login inicial após a instalação.

O prompt do shell posteriormente confirmou o hostname e o nome de usuário:

```text
kayo@ubuntu-server:~$
```

O `$` no final do prompt indica que a sessão atual está sendo executada como usuário comum, e não diretamente como `root`.

### Configuração SSH

A opção **Install OpenSSH server** foi habilitada durante a instalação.

Nenhuma chave SSH foi importada nesta etapa.

O OpenSSH foi instalado porque o SSH será utilizado posteriormente para administrar remotamente o Ubuntu Server a partir do sistema hospedeiro Ubuntu.

A arquitetura pretendida é:

```text
Ubuntu Host
     |
     | SSH
     v
Ubuntu Server VM
```

A administração remota por SSH será explorada em um laboratório posterior.

### Snaps de servidor em destaque

Nenhum Featured Server Snap foi selecionado.

O instalador ofereceu várias aplicações de servidor, incluindo serviços como MicroK8s e Mosquitto.

Essas aplicações intencionalmente não foram instaladas porque não são necessárias para o ambiente inicial do Ubuntu Server.

Manter a instalação focada também facilita a compreensão de cada serviço quando ele for introduzido posteriormente.

## Primeira inicialização

Após a conclusão da instalação, o sistema foi reiniciado.

O servidor chegou com sucesso ao prompt de login:

```text
ubuntu-server login:
```

A conta `kayo`, criada anteriormente, foi então utilizada para fazer login.

Após a autenticação, o shell exibiu:

```text
kayo@ubuntu-server:~$
```

Isso confirmou que a instalação do Ubuntu Server estava operacional e que a conta de usuário conseguia iniciar uma sessão de shell com sucesso.

## Verificação inicial pela linha de comando

Após o primeiro login, vários comandos básicos foram utilizados para compreender o ambiente atual.

### `whoami`

O comando `whoami` exibe o nome de usuário associado à sessão de shell atual.

```bash
whoami
```

Resultado esperado:

```text
kayo
```

Isso foi utilizado para verificar se a sessão estava sendo executada com a conta de usuário esperada.

### `pwd`

O comando `pwd` significa **Print Working Directory** (exibir diretório de trabalho).

```bash
pwd
```

O resultado foi:

```text
/home/kayo
```

Isso mostrou que o shell iniciou no diretório home do usuário.

O símbolo `~` exibido no prompt do shell é uma abreviação do diretório home do usuário atual.

Portanto:

```text
~ = /home/kayo
```

### `ls`

O comando `ls` lista o conteúdo do diretório atual.

```bash
ls
```

Inicialmente, o comando não produziu saída visível porque o diretório home do usuário não continha arquivos comuns visíveis naquele momento.

Um resultado vazio também é um resultado válido de comando e indica que não havia entradas de diretório visíveis para exibir.

### `ls -la`

O seguinte comando foi então utilizado:

```bash
ls -la
```

As opções adicionais fornecem uma listagem mais detalhada e incluem arquivos ocultos.

Foram observados arquivos como os seguintes:

```text
.bashrc
.profile
```

O Linux normalmente trata nomes de arquivos iniciados com `.` como ocultos em uma listagem comum de `ls`.

`.bashrc` contém configurações utilizadas pelo Bash, enquanto `.profile` contém configurações do ambiente do shell que podem ser carregadas quando a sessão de login do usuário é iniciada.

Esses arquivos foram observados, mas não modificados.

## Exploração do sistema de arquivos Linux

O sistema de arquivos Linux utiliza uma estrutura hierárquica de diretórios.

O topo dessa hierarquia é representado por:

```text
/
```

O diretório `/` é conhecido como **diretório raiz**.

O sistema foi navegado até o diretório raiz utilizando:

```bash
cd /
```

A localização atual foi então verificada com:

```bash
pwd
```

Resultado:

```text
/
```

O diretório raiz foi inspecionado com:

```bash
ls
```

Vários diretórios importantes foram observados:

```text
bin
boot
dev
etc
home
lib
media
mnt
opt
proc
root
run
sbin
srv
tmp
usr
var
```

Alguns dos diretórios mais importantes para futuros trabalhos de administração incluem:

| Diretório | Finalidade |
| --- | --- |
| `/home` | Diretórios home dos usuários |
| `/etc` | Arquivos de configuração do sistema e dos serviços |
| `/var` | Dados que mudam frequentemente, incluindo logs |
| `/usr` | Programas e recursos do sistema |
| `/tmp` | Arquivos temporários |
| `/root` | Diretório home do usuário `root` |
| `/dev` | Interfaces de dispositivos |
| `/proc` | Informações do kernel e dos processos |

Essa exploração inicial introduziu a hierarquia do sistema de arquivos Linux antes de iniciar tarefas de administração mais avançadas.

## Navegação entre diretórios

O comando `cd` é utilizado para alterar o diretório atual.

Por exemplo:

```bash
cd /home/kayo
```

leva diretamente ao diretório home do usuário.

A entrada especial de diretório:

```text
..
```

representa o diretório pai.

Portanto:

```bash
cd ..
```

sobe um nível na hierarquia de diretórios.

Por exemplo:

```text
/home/kayo
     |
     | cd ..
     v
/home
```

Outro `cd ..` levaria de `/home` a `/`.

Isso introduziu a distinção entre **caminhos absolutos**, como:

```text
/home/kayo
```

e a navegação utilizando caminhos relativos, como:

```text
..
```

## Diagnóstico

### Comportamento do mouse e do teclado no VirtualBox

Durante a instalação, o ponteiro do mouse desapareceu ao interagir com o console do Ubuntu Server.

Isso foi causado pela forma como o VirtualBox captura o ponteiro do mouse e pelo fato de o instalador do Ubuntu Server utilizar uma interface baseada em texto.

A instalação ainda pôde ser concluída utilizando o teclado.

As seguintes teclas foram úteis para navegar pelo instalador:

| Tecla | Função |
| --- | --- |
| `Tab` | Mover entre elementos da interface |
| Teclas de seta | Navegar pelas opções |
| `Enter` | Selecionar ou confirmar |

A tecla Host padrão do VirtualBox também foi utilizada quando necessário para liberar o ponteiro capturado.

### Interface de servidor baseada em texto

Após a instalação, o Ubuntu Server apresentou um login no terminal em vez de um ambiente gráfico de desktop.

Esse é o comportamento esperado.

O Ubuntu Server pode ser administrado principalmente pela linha de comando, o que é especialmente importante para a administração remota por SSH.

## Lições aprendidas

O processo de instalação introduziu vários conceitos fundamentais:

* Uma máquina virtual pode executar um sistema operacional de servidor completo independentemente do sistema operacional hospedeiro.
* O Ubuntu Server não precisa de um ambiente gráfico de desktop para funcionar como servidor.
* O processo de instalação envolve várias decisões importantes sobre rede, armazenamento, usuários, hostname e serviços.
* O DHCP pode fornecer a configuração inicial de rede sem exigir um endereço estático durante a instalação.
* O OpenSSH Server pode ser instalado durante a implantação inicial para permitir administração remota futura.
* Instalar apenas os componentes necessários no momento mantém o ambiente inicial mais fácil de compreender.
* O Linux utiliza um sistema de arquivos hierárquico que começa em `/`.
* Os diretórios home dos usuários normalmente estão localizados em `/home`.
* O símbolo `~` representa o diretório home do usuário atual.
* `ls`, `pwd`, `whoami` e `cd` são comandos fundamentais para navegar e compreender um sistema Linux.

## Principais aprendizados

1. O Ubuntu Server pode ser instalado e operado inteiramente por um ambiente de linha de comando.

2. O processo de instalação inicial já faz parte da administração de servidores porque as decisões tomadas durante a implantação afetam como o sistema será utilizado posteriormente.

3. O sistema de arquivos Linux é hierárquico e começa em `/`, com diferentes diretórios atendendo a diferentes finalidades do sistema.

4. Comandos básicos como `pwd`, `ls`, `cd` e `whoami` fornecem informações essenciais sobre o ambiente atual.

5. O OpenSSH Server foi instalado durante a implantação para preparar o ambiente para futura administração remota.

6. Uma instalação inicial limpa fornece uma base útil para introduzir progressivamente redes, usuários, permissões, pacotes, serviços, segurança e infraestrutura com múltiplos servidores.

## Referência de comandos

[Guia rápido da CLI do Ubuntu (PDF)](../../../../resources/ubuntu_cli_cheat_sheet_2025.pdf)

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
