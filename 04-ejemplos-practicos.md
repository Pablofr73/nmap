# Ejemplos prácticos de escaneo

## Escaneo detallado con `-v`

`nmap -v scanme.nmap.org`

El parámetro `-v` (*verbose*) activa el modo detallado de Nmap. Su objetivo es mostrarnos información adicional mientras se realiza el escaneo, permitiéndonos observar el progreso y los resultados que se van descubriendo.

```shell
Initiating Connect Scan at 17:27
Scanning scanme.nmap.org (45.33.32.156) [1000 ports]
Discovered open port 80/tcp on 45.33.32.156
Discovered open port 53/tcp on 45.33.32.156
Discovered open port 22/tcp on 45.33.32.156
Discovered open port 9929/tcp on 45.33.32.156
Completed Connect Scan at 17:27, 2.03s elapsed (1000 total ports)
Nmap scan report for scanme.nmap.org (45.33.32.156)
Not shown: 995 closed tcp ports (conn-refused)
PORT     STATE    SERVICE
22/tcp   open     ssh
25/tcp   filtered smtp
53/tcp   open     domain
80/tcp   open     http
9929/tcp open     nping-echo
```

## Escaneo SYN y detección de sistema operativo en una subred

`nmap -sS -O scanme.nmap.org/24`

Lanza un sondeo de tipo SYN sigiloso contra cada una de las máquinas en el rango `/24` donde se encuentra el objetivo. También intenta determinar qué sistema operativo ejecuta cada equipo activo. Esto requiere permisos de `root` tanto por el sondeo SYN como por la detección de sistema operativo.

```shell
# Equipos activos
Stats: 0:02:04 elapsed; 172 hosts completed (64 up)

# Puertos encontrados
PORT    STATE  SERVICE
22/tcp  open   ssh
53/tcp  open   domain
80/tcp  open   http
443/tcp closed https

# Sistema operativo
Device type: general purpose|firewall|router

Running (JUST GUESSING): Linux 4.X|5.X|6.X (97%)

OS details: Linux 4.19 - 5.15
```

## Escaneo agresivo y rápido con `-A` y `-T4`

`nmap -A -T4 scanme.nmap.org`

Combina detección de sistema operativo, detección de versiones de servicios, scripts NSE predeterminados y *traceroute*, utilizando una plantilla de tiempo más rápida (`-T4`).

```shell
Nmap scan report for scanme.nmap.org (74.207.244.221)
Host is up (0.029s latency).
rDNS record for 74.207.244.221: li86-221.members.linode.com
Not shown: 995 closed ports
PORT     STATE    SERVICE     VERSION
22/tcp   open     ssh         OpenSSH 5.3p1 Debian 3ubuntu7 (protocol 2.0)
| ssh-hostkey: 1024 8d:60:f1:7c:ca:b7:3d:0a:d6:67:54:9d:69:d9:b9:dd (DSA)
|_2048 79:f8:09:ac:d4:e2:32:42:10:49:d3:bd:20:82:85:ec (RSA)
80/tcp   open     http        Apache httpd 2.2.14 ((Ubuntu))
|_http-title: Go ahead and ScanMe!
646/tcp  filtered ldp
1720/tcp filtered H.323/Q.931
9929/tcp open     nping-echo  Nping echo
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6.39
OS details: Linux 2.6.39
Network Distance: 11 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:kernel

TRACEROUTE (using port 53/tcp)
HOP RTT      ADDRESS
[Cut first 10 hops for brevity]
11  17.65 ms li86-221.members.linode.com (74.207.244.221)

Nmap done: 1 IP address (1 host up) scanned in 14.40 seconds
```
