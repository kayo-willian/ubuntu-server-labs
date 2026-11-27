# Command reference

[Index](README.md) · [Português (Brasil)](../pt-BR/docs/referencia-de-comandos.md)

Selective index of commands covered in the labs. Consult each individual record for full syntax, context and outcomes; commands listed here do not form an execution script.

| Lab | Commands | Purpose |
| --- | --- | --- |
| [01](labs/01-installation/README.md) | `whoami`, `pwd`, `ls -la`, `cd` | Identity and directory navigation |
| [02](labs/02-ubuntu-server-networking/README.md) | `ip addr`, `ip route`, `resolvectl status`, `networkctl status enp0s3` | Network inspection |
| [02](labs/02-ubuntu-server-networking/README.md) | `systemctl status ssh`, `ss`, `nc -vz 127.0.0.1 2222`, `ssh -p 2222 kayo@127.0.0.1` | SSH service, forwarding and remote access |
| [03](labs/03-system-administration/README.md) | `hostnamectl`, `lscpu`, `free -h`, `df -h`, `systemctl --type=service --state=running` | System inventory and running services |
| [04](labs/04-users-groups-permissions/README.md) | `chmod`, `chown`, `chgrp`, `id`, `sudo` | Permissions, ownership and privileges |
| [05](labs/05-packages-and-updates/README.md) | `sudo apt update`, `apt list --upgradable`, `sudo apt upgrade`, `apt search <package>`, `apt show <package>` | Package indexes, upgrades and inspection |
| [05](labs/05-packages-and-updates/README.md) | `sudo apt install <package>`, `sudo apt remove <package>`, `sudo apt autoremove` | Package installation and removal |
| [06](labs/06-web-server/README.md) | `sudo apt install nginx`, `sudo systemctl status nginx`, `curl http://localhost`, `sudo ss -tlnp`, `ls -l /var/www/html` | Nginx installation and verification |

Administrative commands, package installation and removal, and permission changes can modify the system. Review the environment and operations before repeating them; these examples belong to a lab VM, not a production server.

[Original Ubuntu CLI cheat sheet (PDF)](../resources/ubuntu_cli_cheat_sheet_2025.pdf) · [Learning roadmap](learning-roadmap.md)
