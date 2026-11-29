# Que es Nmap

**Nmap** es un mapeador de redes de código abierto diseñado para analizar redes de forma rápida y determinar qué equipos están activos, qué servicios y versiones corren en ellos y qué sistema operativo usan.

Su salida principal es una tabla de puertos con **número de puerto**, **protocolo**, **nombre de servicio** y **estado**. También puede mostrar nombres DNS, tipos de dispositivo y direcciones MAC.

---

## Estados de los puertos

* **`open` (abierto):** hay una aplicación escuchando y esperando conexiones o paquetes en ese puerto.
* **`filtered` (filtrado):** un firewall, router u otro filtro bloquea el acceso al puerto, por lo que no se puede confirmar si está abierto o cerrado.
* **`closed` (cerrado):** no hay una aplicación escuchando en este momento, pero el puerto podría abrirse en el futuro.
* **`unfiltered` (no filtrado):** el puerto responde a la sonda de Nmap, pero la técnica usada no permite determinar si está abierto o cerrado.

---

## Ejemplo de escaneo completo a a la pagina de nmap (`nmap -A -T4 scanme.nmap.org`) pon esto en tu terminal y te deberia regresar algo similar a esto ⬇️


```bash
nmap -A -T4 scanme.nmap.org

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
