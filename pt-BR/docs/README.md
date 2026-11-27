# Documentação dos laboratórios Ubuntu Server

[Visão geral do repositório](../README.md) · [English](../../docs/README.md)

A numeração dos laboratórios segue a ordem dos experimentos originais.

- [Lab 01 — Instalação](laboratorios/01-instalacao/README.md)
- [Lab 02 — Redes](laboratorios/02-redes-no-ubuntu-server/README.md)
- [Lab 03 — Administração de sistemas](laboratorios/03-administracao-de-sistemas/README.md)
- [Lab 04 — Usuários, grupos e permissões](laboratorios/04-usuarios-grupos-permissoes/README.md)
- [Lab 05 — Pacotes e atualizações](laboratorios/05-pacotes-e-atualizacoes/README.md)
- [Lab 06 — Servidor web](laboratorios/06-servidor-web/README.md)

[Guia rápido da CLI do Ubuntu (PDF)](../../resources/ubuntu_cli_cheat_sheet_2025.pdf) · [Trilha de aprendizado](trilha-de-aprendizado.md) · [Referência de comandos](referencia-de-comandos.md)

## Sobre estes registros

Laboratórios práticos de Ubuntu Server com foco em administração Linux, redes, serviços, segurança e infraestrutura.

Este repositório documenta experimentos práticos e atividades de aprendizado realizados durante os estudos de Linux e administração de redes.

O propósito deste repositório é duplo: demonstrar experiência prática e construir uma referência técnica pessoal que possa ser consultada em futuras aulas, laboratórios, diagnósticos e tarefas de administração de sistemas.

O foco não é simplesmente executar comandos, mas compreender por que uma configuração é necessária, como funciona, como verificar o resultado e como diagnosticar problemas.

## Abordagem de aprendizado

Cada laboratório segue um ciclo de aprendizado prático:

```text
Conceito
   ↓
Por que existe?
   ↓
Comando / Configuração
   ↓
Observar o resultado
   ↓
Implementação
   ↓
Testes
   ↓
Diagnóstico
   ↓
Documentação
```

A documentação enfatiza a compreensão em vez da memorização.

Os comandos são documentados junto com sua finalidade, comportamento esperado, resultados observados e contexto prático.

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
| CPU | 2 vCPU |
| RAM | 2048 MB |
| Disco | 25 GB |
| Tipo de disco | VDI |
| Alocação de armazenamento | Alocado dinamicamente |
| Rede | NAT |

## Filosofia da documentação

Cada laboratório deve documentar as partes relevantes do processo de aprendizado, incluindo:

* Objetivo
* Cenário ou problema
* Ambiente
* Conceitos aprendidos
* Implementação
* Comandos importantes
* Resultados esperados
* Resultados reais
* Testes e verificação
* Diagnóstico
* Lições aprendidas
* Principais aprendizados

O objetivo não é criar uma transcrição de cada comando executado.

Em vez disso, a documentação deve explicar o que foi feito, por que foi feito, o que aconteceu e o que foi aprendido durante o processo.

## Linux e redes

Uma parte importante deste projeto é conectar a administração Linux aos conceitos de redes.

Os mesmos conceitos fundamentais de redes estudados com Cisco IOS também podem ser observados e gerenciados no Linux, embora os comandos e os métodos de implementação sejam diferentes.

Por exemplo:

| Conceito | Cisco IOS | Linux |
| --- | --- | --- |
| Visualizar interfaces | `show ip interface brief` | `ip addr` |
| Visualizar tabela de roteamento | `show ip route` | `ip route` |
| Testar conectividade | `ping` | `ping` |

Essas comparações destinam-se a reforçar conceitos em diferentes plataformas, e não a afirmar que os comandos são equivalentes.

## Documentação do Ubuntu Server

A principal referência técnica deste projeto é a documentação oficial do Ubuntu Server:

https://documentation.ubuntu.com/server/

A documentação está organizada em quatro categorias úteis:

* **Tutoriais (Tutorials)** para aprender por atividades práticas guiadas
* **Guias práticos (How-to guides)** para realizar tarefas específicas
* **Explicações (Explanation)** para compreender conceitos e arquitetura
* **Referência (Reference)** para informações técnicas detalhadas e opções de configuração

Aprender a localizar e utilizar a documentação oficial é, por si só, parte da habilidade de administração desenvolvida neste projeto.

## Propósito

Este repositório pretende tornar-se uma base prática de conhecimento em administração Linux, construída por meio de configuração real, experimentação, verificação e diagnóstico.

O objetivo é ter documentação que continue útil após concluir os laboratórios individuais e que possa ser consultada quando conceitos semelhantes aparecerem em estudos futuros ou em cenários reais de administração.
