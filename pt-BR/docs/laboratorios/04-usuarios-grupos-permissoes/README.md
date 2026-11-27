# Lab 04 — Usuários, grupos e permissões

[English](../../../../docs/labs/04-users-groups-permissions/README.md) · [Índice dos laboratórios](../../README.md) · [Laboratório anterior](../03-administracao-de-sistemas/README.md) · [Próximo laboratório](../05-pacotes-e-atualizacoes/README.md)

## Objetivo

Aprender os fundamentos do gerenciamento de usuários, grupos, permissões de arquivos, propriedade, diretórios compartilhados, SGID e privilégios administrativos no Ubuntu Server.

O laboratório tem foco em compreender como o Linux controla o acesso aos recursos e como grupos podem fornecer acesso compartilhado sem conceder privilégios administrativos.

---

## 1. Usuário atual e privilégios

O usuário administrativo existente foi inspecionado com:

```bash
whoami
id
groups
```

O usuário `kayo` foi identificado como membro do grupo `sudo`.

Isso permite executar comandos administrativos por meio de `sudo`.

Exemplo:

```bash
sudo systemctl status ssh
```

A distinção importante é:

* `kayo` possui privilégios administrativos por meio de `sudo`.
* Um usuário comum não possui automaticamente privilégios administrativos.

---

## 2. Criação de um usuário

Um usuário dedicado ao laboratório foi criado:

```bash
sudo adduser labuser
```

O comando criou:

* Usuário: `labuser`
* UID: `1001`
* Grupo primário: `labuser`
* Diretório home: `/home/labuser`

O usuário foi inspecionado com:

```bash
id labuser
groups labuser
```

Exemplo de resultado:

```text
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),100(users)
```

As permissões do diretório home foram verificadas com:

```bash
ls -ld /home/labuser
```

Resultado:

```text
drwxr-x--- 2 labuser labuser ... /home/labuser
```

Isso significa:

| Entidade | Permissões |
| --- | --- |
| Proprietário | `rwx` |
| Grupo | `r-x` |
| Outros | `---` |

Portanto, outros usuários fora do grupo não podem acessar o diretório por meio das permissões normais.

---

## 3. Teste de acesso do usuário

Um shell foi iniciado como `labuser`:

```bash
sudo -u labuser -i
```

O usuário e o diretório atual foram verificados:

```bash
whoami
pwd
```

Inicialmente, a sessão permaneceu em `/home/kayo`, demonstrando que trocar de usuário não altera automaticamente o diretório de trabalho atual.

Após navegar até o home do usuário:

```bash
cd ~
```

o diretório atual tornou-se:

```text
/home/labuser
```

Um arquivo foi criado:

```bash
touch test.txt
```

O arquivo foi verificado:

```bash
ls -l
```

Resultado:

```text
-rw-rw-r-- 1 labuser labuser ... test.txt
```

---

## 4. Permissões de arquivos com chmod

As permissões do arquivo foram alteradas utilizando:

```bash
chmod 600 test.txt
```

O resultado foi:

```text
-rw------- 1 labuser labuser ... test.txt
```

O sistema numérico de permissões foi examinado.

| Permissão | Valor |
| --- | ---: |
| `r` — Leitura | 4 |
| `w` — Escrita | 2 |
| `x` — Execução | 1 |
| Sem permissão | 0 |

Portanto:

```text
rw- = 6
r-- = 4
r-x = 5
rwx = 7
```

A permissão:

```text
600
```

significa:

```text
Owner  → rw-
Group  → ---
Others → ---
```

Em seguida, foi inserido conteúdo no arquivo:

```bash
echo "Labuser's Private Archive" > test.txt
```

Como `labuser`, o arquivo pôde ser lido:

```bash
cat test.txt
```

Após retornar a `kayo`, uma tentativa de acesso normal falhou:

```bash
cat /home/labuser/test.txt
```

Resultado:

```text
Permission denied
```

Entretanto, o acesso administrativo foi bem-sucedido:

```bash
sudo cat /home/labuser/test.txt
```

Isso demonstrou a diferença entre permissões normais de arquivos e privilégios administrativos.

---

## 5. Criação de um grupo

Um grupo foi criado para acesso compartilhado ao projeto:

```bash
sudo groupadd developers
```

O grupo foi verificado:

```bash
getent group developers
```

Exemplo:

```text
developers:x:1002:
```

---

## 6. Adição de um usuário a um grupo

`labuser` foi adicionado ao grupo `developers`:

```bash
sudo usermod -aG developers labuser
```

A associação ao grupo foi verificada:

```bash
groups labuser
```

Resultado:

```text
labuser : labuser users developers
```

As opções `-aG` são importantes:

* `-a` — acrescentar aos grupos suplementares existentes
* `-G` — especificar grupos suplementares

Utilizar `-aG` evita substituir acidentalmente as associações existentes do usuário a grupos suplementares.

---

## 7. Criação de um diretório compartilhado de projeto

Um diretório compartilhado de projeto foi criado:

```bash
sudo mkdir /srv/project
```

A propriedade foi configurada:

```bash
sudo chown kayo:developers /srv/project
```

Em seguida, as permissões foram configuradas:

```bash
sudo chmod 770 /srv/project
```

O estado final foi verificado:

```bash
ls -ld /srv/project
```

Resultado:

```text
drwxrwx--- 2 kayo developers ... /srv/project
```

Isso significa:

| Entidade | Permissões |
| --- | --- |
| Proprietário (`kayo`) | `rwx` |
| Grupo (`developers`) | `rwx` |
| Outros | `---` |

Como `labuser` pertence a `developers`, o usuário pode acessar o diretório sem ser administrador.

---

## 8. Teste de acesso baseado em grupos

Uma nova sessão foi iniciada como `labuser`:

```bash
sudo -u labuser -i
```

A associação ao grupo foi confirmada:

```bash
id
```

O resultado incluía:

```text
groups=1001(labuser),100(users),1002(developers)
```

O usuário então conseguiu acessar o diretório compartilhado:

```bash
cd /srv/project
```

e criar um arquivo:

```bash
touch project.txt
```

Inicialmente, o arquivo herdou o grupo primário do usuário:

```text
-rw-rw-r-- 1 labuser labuser ... project.txt
```

Isso demonstrou que simplesmente ser membro de `developers` não faz automaticamente com que arquivos recém-criados pertençam a esse grupo.

---

## 9. Alteração do grupo proprietário com chgrp

O grupo de `project.txt` foi alterado manualmente:

```bash
sudo chgrp developers /srv/project/project.txt
```

O resultado foi verificado:

```bash
ls -l /srv/project/project.txt
```

Resultado:

```text
-rw-rw-r-- 1 labuser developers ... project.txt
```

`chgrp` altera o grupo proprietário de um arquivo ou diretório.

---

## 10. Alteração de propriedade com chown

A propriedade de `project.txt` foi então alterada:

```bash
sudo chown kayo:developers /srv/project/project.txt
```

O resultado:

```text
-rw-rw-r-- 1 kayo developers ... project.txt
```

O comando segue a estrutura:

```bash
chown USER:GROUP FILE
```

Neste caso:

```text
Owner → kayo
Group → developers
```

Os principais comandos de propriedade abordados neste laboratório são:

| Comando | Finalidade |
| --- | --- |
| `chmod` | Alterar permissões |
| `chown` | Alterar proprietário e/ou grupo |
| `chgrp` | Alterar grupo proprietário |

---

## 11. SGID em um diretório compartilhado

Para evitar alterar manualmente o grupo de cada novo arquivo, o diretório compartilhado foi configurado com SGID.

A permissão foi alterada para:

```bash
sudo chmod 2770 /srv/project
```

O `2` habilita o bit SGID (Set Group ID) no diretório.

O resultado foi:

```bash
ls -ld /srv/project
```

```text
drwxrws--- 2 kayo developers ... /srv/project
```

O `s` na permissão do grupo indica que o SGID está ativo.

Com SGID habilitado, novos arquivos criados dentro de `/srv/project` herdam o grupo do diretório.

---

## 12. Verificação do SGID

Um novo arquivo foi criado como `labuser`:

```bash
touch group-test.txt
```

O arquivo foi verificado:

```bash
ls -l
```

Resultado:

```text
-rw-rw-r-- 1 labuser developers ... group-test.txt
```

Isso demonstrou o efeito do SGID.

Antes do SGID:

```text
project.txt
Owner: labuser
Group: labuser
```

Depois do SGID:

```text
group-test.txt
Owner: labuser
Group: developers
```

O proprietário continua sendo o usuário que criou o arquivo, mas o grupo é herdado do diretório compartilhado.

Arquivos existentes não são automaticamente alterados pelo SGID. Por isso, arquivos antigos como `project.txt` exigiram uma operação separada de `chgrp` ou `chown`.

---

## 13. Sudo e privilégio mínimo

A diferença entre um usuário comum e um administrador foi testada.

Como `labuser`:

```bash
sudo id
```

Resultado:

```text
labuser is not in the sudoers file.
```

Isso confirma que `labuser` não possui privilégios administrativos no contexto testado.

Entretanto, `labuser` ainda pode trabalhar dentro de `/srv/project` porque o acesso foi concedido pelo grupo `developers`.

Isso demonstra o princípio do **privilégio mínimo**:

> Usuários devem receber apenas as permissões necessárias para realizar suas tarefas.

O modelo de acesso resultante é:

```text
kayo
├── Member of sudo
├── Administrative privileges
└── Owner of /srv/project

labuser
├── Regular user
├── Member of developers
├── No sudo privileges
└── Access to /srv/project
```

---

## 14. Modelo de acesso final

O laboratório criou um modelo básico de permissões para um projeto compartilhado:

```text
                    /srv/project
                         │
              ┌──────────┴──────────┐
              │                     │
          kayo                   developers
        Owner + Admin               Group
              │                     │
              └──────────┬──────────┘
                         │
                     labuser
                         │
                  Regular User
                  No sudo access
```

O diretório utiliza:

```text
Owner:       kayo
Group:       developers
Permissions: 770
SGID:        enabled
```

Isso permite que membros de `developers` colaborem dentro do diretório, impedindo o acesso de outros usuários pelas permissões normais.

---

## Comandos praticados

```bash
whoami
id
groups
adduser
groupadd
usermod -aG
mkdir
chmod
chown
chgrp
ls -l
ls -ld
getent group
sudo
sudo -u
```

---

## Principais aprendizados

* O Linux identifica usuários e grupos por meio de valores UID e GID.
* Cada arquivo possui um proprietário e um grupo.
* `chmod` controla permissões.
* `chown` altera propriedade.
* `chgrp` altera o grupo proprietário.
* Grupos são úteis para gerenciar acesso compartilhado.
* `sudo` fornece privilégios administrativos sem exigir que um usuário faça login como `root`.
* Diretórios com SGID permitem que novos arquivos herdem o grupo do diretório.
* Um usuário pode acessar um recurso compartilhado sem ser administrador.
* Privilégio mínimo é um princípio importante para a segurança de servidores.

Este laboratório estabelece a base para gerenciar usuários, grupos, permissões e controle de acesso no Ubuntu Server.

[Índice dos laboratórios](../../README.md) · [Visão geral do repositório](../../../README.md)
