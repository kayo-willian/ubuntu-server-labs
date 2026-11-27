# Lab 05 — Pacotes e atualizações

[English](../../../../docs/labs/05-packages-and-updates/README.md) · [Índice dos laboratórios](../../README.md) · [Laboratório anterior](../04-usuarios-grupos-permissoes/README.md) · [Próximo laboratório](../06-servidor-web/README.md)

## Objetivo

Aprender os fundamentos do gerenciamento de pacotes no Ubuntu Server utilizando APT e DPKG.

Neste laboratório, a instalação, remoção, atualização, busca e consulta de informações de pacotes, além dos repositórios Ubuntu, foram exploradas por meio de comandos práticos.

---

## Ambiente

| Item | Configuração |
| --- | --- |
| Sistema operacional | Ubuntu Server 24.04.4 LTS |
| Virtualização | VirtualBox |
| Arquitetura | x86_64 |
| Gerenciador de pacotes | APT |
| Ferramenta de pacotes de baixo nível | DPKG |
| Formato de pacote | `.deb` |

---

## 1. Atualização das informações de pacotes

A primeira etapa foi atualizar os índices locais de pacotes:

```bash
sudo apt update
```

O comando contatou os repositórios Ubuntu configurados e baixou as informações mais recentes sobre os pacotes.

O sistema informou que **68 pacotes poderiam ser atualizados**.

### Distinção importante

`apt update` **não** atualiza o software instalado.

Ele atualiza as informações que o APT utiliza para determinar quais pacotes e versões estão disponíveis.

---

## 2. Verificação das atualizações disponíveis

As atualizações disponíveis foram inspecionadas com:

```bash
apt list --upgradable
```

O comando exibiu pacotes com versões mais recentes disponíveis.

Entre os exemplos estavam:

* `openssh-server`
* `linux-generic`
* `linux-image-generic`
* `netplan.io`
* `nftables`
* `systemd`
* Pacotes Python
* `snapd`

Isso demonstrou que atualizações podem afetar componentes importantes do sistema, não apenas aplicativos de usuário.

---

## 3. Atualização dos pacotes instalados

As atualizações disponíveis foram instaladas com:

```bash
sudo apt upgrade
```

Após a confirmação, o APT baixou e instalou as versões mais recentes dos pacotes.

O fluxo geral é:

```text
apt update
    ↓
Refresh package indexes
    ↓
apt list --upgradable
    ↓
Check available upgrades
    ↓
apt upgrade
    ↓
Upgrade installed packages
```

---

## 4. Busca de pacotes

O APT pode ser utilizado para buscar pacotes disponíveis:

```bash
apt search tree
```

Isso pesquisa nos índices de pacotes aqueles que correspondem ao termo especificado.

---

## 5. Consulta de informações de pacotes

Antes de instalar um pacote, suas informações podem ser exibidas com:

```bash
apt show tree
```

Isso fornece informações como:

* Nome do pacote
* Versão
* Arquitetura
* Dependências
* Descrição

Isso é útil para inspecionar um pacote antes da instalação.

---

## 6. Instalação de um pacote

O pacote `tree` foi utilizado como exemplo prático:

```bash
sudo apt install tree
```

Após a instalação, o comando foi testado:

```bash
tree ~
```

Isso demonstrou o fluxo básico de instalação de pacotes.

---

## 7. Remoção de um pacote

O pacote foi posteriormente removido:

```bash
sudo apt remove tree
```

O comando confirmou que o pacote foi removido e que espaço em disco foi liberado.

Testar o comando posteriormente:

```bash
tree
```

retornou:

```text
-bash: /usr/bin/tree: No such file or directory
```

Isso confirmou que o pacote havia sido removido com sucesso.

---

## 8. Dependências automáticas

Durante a remoção do pacote, o APT informou:

```text
The following packages were automatically installed and are no longer required:
```

Isso introduz o conceito de dependências instaladas automaticamente.

O APT pode identificar pacotes que não são mais necessários com:

```bash
sudo apt autoremove
```

`apt remove` remove o pacote solicitado.

`apt autoremove` remove pacotes que o APT considera não mais necessários como dependências.

---

## 9. Repositórios Ubuntu

As fontes de pacotes Ubuntu configuradas foram inspecionadas com:

```bash
grep -v '^#' /etc/apt/sources.list.d/ubuntu.sources
```

O servidor utiliza os seguintes repositórios:

```text
http://archive.ubuntu.com/ubuntu/
```

com:

```text
noble
noble-updates
noble-backports
```

e:

```text
http://security.ubuntu.com/ubuntu/
```

com:

```text
noble-security
```

Os componentes configurados são:

```text
main
restricted
universe
multiverse
```

### Componentes dos repositórios

| Componente | Finalidade |
| --- | --- |
| `main` | Software oficialmente suportado pelo Ubuntu |
| `restricted` | Software suportado com restrições de licenciamento ou distribuição |
| `universe` | Software mantido pela comunidade |
| `multiverse` | Software com restrições de licenciamento ou outras restrições |

### Suítes dos repositórios

| Suíte | Finalidade |
| --- | --- |
| `noble` | Repositório base do Ubuntu 24.04 |
| `noble-updates` | Atualizações disponibilizadas para o Ubuntu 24.04 |
| `noble-security` | Atualizações de segurança |
| `noble-backports` | Software mais recente selecionado e adaptado para a versão |

---

## 10. APT e DPKG

O Ubuntu utiliza o formato de pacote `.deb`.

`dpkg` é o sistema de gerenciamento de pacotes de baixo nível, enquanto o APT fornece uma interface de nível mais alto para gerenciar pacotes e dependências.

Uma relação simplificada é:

```text
Ubuntu Repositories
        ↓
      APT
        ↓
     DPKG
        ↓
    .deb packages
```

Para a administração normal de pacotes, o APT geralmente é a ferramenta preferida.

---

## Comandos praticados

| Comando | Finalidade |
| --- | --- |
| `sudo apt update` | Atualizar índices de pacotes |
| `apt list --upgradable` | Listar atualizações de pacotes disponíveis |
| `sudo apt upgrade` | Atualizar pacotes instalados |
| `apt search <package>` | Buscar pacotes |
| `apt show <package>` | Exibir informações de pacotes |
| `sudo apt install <package>` | Instalar um pacote |
| `sudo apt remove <package>` | Remover um pacote |
| `sudo apt autoremove` | Remover dependências não utilizadas |

---

## Principais aprendizados

* `apt update` atualiza os índices de pacotes; não instala atualizações.
* `apt upgrade` instala as atualizações disponíveis.
* `apt search` pode ser utilizado para encontrar pacotes.
* `apt show` fornece informações de pacotes antes da instalação.
* `apt install` instala pacotes e dependências necessárias.
* `apt remove` remove pacotes instalados.
* `apt autoremove` pode remover dependências que não são mais necessárias.
* O Ubuntu obtém pacotes dos repositórios configurados.
* O APT opera em um nível mais alto, enquanto o DPKG lida com pacotes `.deb` em um nível mais baixo.
* Componentes dos repositórios como `main`, `restricted`, `universe` e `multiverse` definem diferentes categorias de software disponível.

---

## Estado do laboratório

**Concluído**

O laboratório estabeleceu o fluxo básico de gerenciamento de pacotes necessário para administrar o Ubuntu Server.

**Próximo:** [Lab 06](../06-servidor-web/README.md) — Servidor web

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
