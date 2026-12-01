# Introducción a Nmap y estados de puertos

Nmap es un **mapeador de redes** de código abierto. Se diseñó para analizar de manera rápida grandes redes y determinar qué equipos están en una red (nombres, versiones de aplicaciones) y sus sistemas operativos (versiones). Su información principal es una tabla de puertos que lista el número de puerto, protocolo, nombre de servicio y estado. Además, puede mostrar nombres de DNS, tipos de dispositivos y direcciones MAC.

## Estados de los puertos

- `open` (abierto): se encuentra esperando conexiones, o una aplicación acepta conexiones TCP o paquetes UDP en este puerto.
- `closed` (cerrado): los puertos cerrados no tienen una aplicación escuchando en ellos, pero podrían abrirse en cualquier momento y son accesibles.
- `filtered` (filtrado): indica que un firewall, router, filtro u otro obstáculo de la red está bloqueando el acceso al puerto, por lo cual no se sabe si está abierto o cerrado.
- `unfiltered` (no filtrado): responden al sondeo de Nmap, pero no se puede determinar si están abiertos o cerrados. Pasan las reglas, pero el método no permite saber su estado.
- `open|filtered` (abierto/filtrado): Nmap marca los puertos en este estado cuando no puede determinar si están abiertos o filtrados.
- `closed|filtered` (cerrado/filtrado): este estado se utiliza cuando Nmap no puede determinar si un puerto está cerrado o filtrado, y puede aparecer solo durante un sondeo IPID pasivo.
