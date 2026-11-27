# Ubuntu Server Labs

Six lab records follow an Ubuntu Server 24.04 LTS installation in VirtualBox from first boot to an Nginx page reached through NAT port forwarding. The guest used two virtual CPUs, 2 GB of RAM and a 25 GB virtual disk.

[Documentation and environment](docs/README.md) · [Ubuntu CLI cheat sheet (PDF)](resources/ubuntu_cli_cheat_sheet_2025.pdf)

## Labs

| Lab | Topic | What the lab covers |
| --- | --- | --- |
| 01 | [Installation](docs/labs/01-installation/README.md) | Installation and initial configuration of Ubuntu Server 24.04 LTS |
| 02 | [Networking](docs/labs/02-ubuntu-server-networking/README.md) | Network interfaces, IP addressing, routing, default gateway, DNS, connectivity testing, and troubleshooting |
| 03 | [Server System Administration](docs/labs/03-system-administration/README.md) | System identification, CPU and memory resources, storage, services, systemd, SSH administration, and initial server inventory |
| 04 | [Users, Groups & Permissions](docs/labs/04-users-groups-permissions/README.md) | User management, groups, file permissions, ownership, SGID, sudo and least privilege |
| 05 | [Packages & Updates](docs/labs/05-packages-and-updates/README.md) | APT, DPKG, package installation, package removal, updates, repositories |
| 06 | [Web Server](docs/labs/06-web-server/README.md) | Nginx, HTTP, TCP ports, systemctl, curl, web root, VirtualBox port forwarding |
