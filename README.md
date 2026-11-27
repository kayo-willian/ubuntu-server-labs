# Ubuntu Server Labs

<div align="center">

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)
[![Technical documentation](https://img.shields.io/badge/TECHNICAL%20DOCS-1E293B?style=for-the-badge)](docs/README.md)

![Ubuntu Server 24.04 LTS](https://img.shields.io/badge/Ubuntu%20Server%2024.04%20LTS-E95420?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square) ![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square) ![SSH](https://img.shields.io/badge/SSH-475569?style=flat-square) ![systemd](https://img.shields.io/badge/systemd-64748B?style=flat-square) ![APT](https://img.shields.io/badge/APT-A80030?style=flat-square) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square)
[![MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](LICENSE)

</div>

Six lab records follow an Ubuntu Server 24.04 LTS installation in VirtualBox from first boot to an Nginx page reached through NAT port forwarding. The guest used two virtual CPUs, 2 GB of RAM and a 25 GB virtual disk.

## Labs

| Lab | Topic | What the lab covers | PT-BR |
| --- | --- | --- | --- |
| 01 | [Installation](docs/labs/01-installation/README.md) | Installation and initial configuration of Ubuntu Server 24.04 LTS | [PT-BR](pt-BR/docs/laboratorios/01-instalacao/README.md) |
| 02 | [Networking](docs/labs/02-ubuntu-server-networking/README.md) | Interfaces, IP addressing, routing, DNS, connectivity and troubleshooting | [PT-BR](pt-BR/docs/laboratorios/02-redes-no-ubuntu-server/README.md) |
| 03 | [Server System Administration](docs/labs/03-system-administration/README.md) | System identification, CPU, memory, storage, systemd, SSH and inventory | [PT-BR](pt-BR/docs/laboratorios/03-administracao-de-sistemas/README.md) |
| 04 | [Users, Groups & Permissions](docs/labs/04-users-groups-permissions/README.md) | Users, groups, ownership, file permissions, SGID, sudo and least privilege | [PT-BR](pt-BR/docs/laboratorios/04-usuarios-grupos-permissoes/README.md) |
| 05 | [Packages & Updates](docs/labs/05-packages-and-updates/README.md) | APT, DPKG, installation, removal, updates and repositories | [PT-BR](pt-BR/docs/laboratorios/05-pacotes-e-atualizacoes/README.md) |
| 06 | [Web Server](docs/labs/06-web-server/README.md) | Nginx, HTTP, TCP ports, systemctl, curl, web root and VirtualBox port forwarding | [PT-BR](pt-BR/docs/laboratorios/06-servidor-web/README.md) |

## Documentation and resources

[Environment and methodology](docs/README.md) · [Learning roadmap](docs/learning-roadmap.md) · [Command reference](docs/command-reference.md) · [Ubuntu CLI cheat sheet (PDF)](resources/ubuntu_cli_cheat_sheet_2025.pdf)

Historical records, not new tests. [MIT](LICENSE).
