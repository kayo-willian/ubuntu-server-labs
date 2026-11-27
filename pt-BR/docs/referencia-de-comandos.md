# Referência de comandos

[Índice](README.md) · [English](../../docs/command-reference.md)

Índice seletivo dos comandos abordados nos laboratórios. Consulte o registro individual para obter a sintaxe completa, o contexto e os resultados; os comandos listados aqui não formam um script de execução.

| Lab | Comandos | Finalidade |
| --- | --- | --- |
| [01](laboratorios/01-instalacao/README.md) | `whoami`, `pwd`, `ls -la`, `cd` | Identidade e navegação entre diretórios |
| [02](laboratorios/02-redes-no-ubuntu-server/README.md) | `ip addr`, `ip route`, `resolvectl status`, `networkctl status enp0s3` | Inspeção de rede |
| [02](laboratorios/02-redes-no-ubuntu-server/README.md) | `systemctl status ssh`, `ss`, `nc -vz 127.0.0.1 2222`, `ssh -p 2222 kayo@127.0.0.1` | Serviço SSH, encaminhamento e acesso remoto |
| [03](laboratorios/03-administracao-de-sistemas/README.md) | `hostnamectl`, `lscpu`, `free -h`, `df -h`, `systemctl --type=service --state=running` | Inventário do sistema e serviços em execução |
| [04](laboratorios/04-usuarios-grupos-permissoes/README.md) | `chmod`, `chown`, `chgrp`, `id`, `sudo` | Permissões, propriedade e privilégios |
| [05](laboratorios/05-pacotes-e-atualizacoes/README.md) | `sudo apt update`, `apt list --upgradable`, `sudo apt upgrade`, `apt search <package>`, `apt show <package>` | Índices de pacotes, atualizações e inspeção |
| [05](laboratorios/05-pacotes-e-atualizacoes/README.md) | `sudo apt install <package>`, `sudo apt remove <package>`, `sudo apt autoremove` | Instalação e remoção de pacotes |
| [06](laboratorios/06-servidor-web/README.md) | `sudo apt install nginx`, `sudo systemctl status nginx`, `curl http://localhost`, `sudo ss -tlnp`, `ls -l /var/www/html` | Instalação e verificação do Nginx |

Comandos administrativos, instalação e remoção de pacotes e alterações de permissões podem modificar o sistema. Revise o ambiente e as operações antes de repeti-las; os exemplos pertencem a uma VM de laboratório, não a um servidor de produção.

[Guia rápido original da CLI do Ubuntu (PDF)](../../resources/ubuntu_cli_cheat_sheet_2025.pdf) · [Trilha de aprendizado](trilha-de-aprendizado.md)
