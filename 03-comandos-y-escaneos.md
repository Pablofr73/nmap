# Comandos y escaneos en Nmap

## Guía rápida desde la consola

Cuando escribes `nmap` en tu consola, te muestra una lista de opciones. Aunque sirve como guía de las más habituales, muchas opciones que usarás más adelante no aparecen ahí. Al probarlo, verás una salida similar a esta:

```shell
Nmap 7.99SVN ( [https://nmap.org](https://nmap.org) )
Usage: nmap [Scan Type(s)] [Options] {target specification}
TARGET SPECIFICATION:
Can pass hostnames, IP addresses, networks, etc.
Ex: scanme.nmap.org, [microsoft.com/24](https://microsoft.com/24), 192.168.0.1; 10.0.0-255.1-254
-iL <inputfilename>: Input from list of hosts/networks
-iR <num hosts>: Choose random targets
--exclude <host1[,host2][,host3],...>: Exclude hosts/networks
--excludefile <exclude_file>: Exclude list from file
HOST DISCOVERY:
-sL: List Scan - simply list targets to scan
-sn: Ping Scan - disable port scan
-Pn: Treat all hosts as online -- skip host discovery
-PS/PA/PU/PY[portlist]: TCP SYN, TCP ACK, UDP or SCTP discovery to given ports
-PE/PP/PM: ICMP echo, timestamp, and netmask request discovery probes
-PO[protocol list]: IP Protocol Ping
-n/-R: Never do DNS resolution/Always resolve [default: sometimes]
--dns-servers <serv1[,serv2],...>: Specify custom DNS servers
--system-dns: Use OS's DNS resolver
--traceroute: Trace hop path to each host
SCAN TECHNIQUES:
-sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
-sU: UDP Scan
-sN/sF/sX: TCP Null, FIN, and Xmas scans
--scanflags <flags>: Customize TCP scan flags
-sI <zombie host[:probeport]>: Idle scan
-sY/sZ: SCTP INIT/COOKIE-ECHO scans
-sO: IP protocol scan
-b <FTP host relay>: FTP bounce scan
PORT SPECIFICATION AND SCAN ORDER:
-p <port ranges>: Only scan specified ports
Ex: -p22; -p1-65535; -p U:53,111,137,T:21-25,80,139,8080,S:9
--exclude-ports <port ranges>: Exclude the specified ports from scanning
-F: Fast mode - Scan fewer ports than the default scan
-r: Scan ports sequentially - don't randomize
--top-ports <number>: Scan <number> most common ports
--port-ratio <ratio>: Scan ports more common than <ratio>
SERVICE/VERSION DETECTION:
-sV: Probe open ports to determine service/version info
--version-intensity <level>: Set from 0 (light) to 9 (try all probes)
--version-light: Limit to most likely probes (intensity 2)
--version-all: Try every single probe (intensity 9)
--version-trace: Show detailed version scan activity (for debugging)
SCRIPT SCAN:
-sC: equivalent to --script=default
--script=<Lua scripts>: <Lua scripts> is a comma separated list of
directories, script-files or script-categories
--script-args=<n1=v1,[n2=v2,...]>: provide arguments to scripts
--script-args-file=filename: provide NSE script args in a file
--script-trace: Show all data sent and received
--script-updatedb: Update the script database.
--script-help=<Lua scripts>: Show help about scripts.
<Lua scripts> is a comma-separated list of script-files or
script-categories.
OS DETECTION:
-O: Enable OS detection
--osscan-limit: Limit OS detection to promising targets
--osscan-guess: Guess OS more aggressively
TIMING AND PERFORMANCE:
Options which take <time> are in seconds, or append 'ms' (milliseconds),
's' (seconds), 'm' (minutes), or 'h' (hours) to the value (e.g. 30m).
-T<0-5>: Set timing template (higher is faster)
--min-hostgroup/max-hostgroup <size>: Parallel host scan group sizes
--min-parallelism/max-parallelism <numprobes>: Probe parallelization
--min-rtt-timeout/max-rtt-timeout/initial-rtt-timeout <time>: Specifies
probe round trip time.
--max-retries <tries>: Caps number of port scan probe retransmissions.
--host-timeout <time>: Give up on target after this long
--scan-delay/--max-scan-delay <time>: Adjust delay between probes
--min-rate <number>: Send packets no slower than <number> per second
--max-rate <number>: Send packets no faster than <number> per second
FIREWALL/IDS EVASION AND SPOOFING:
-f; --mtu <val>: fragment packets (optionally w/given MTU)
-D <decoy1,decoy2[,ME],...>: Cloak a scan with decoys
-S <IP_Address>: Spoof source address
-e <iface>: Use specified interface
-g/--source-port <portnum>: Use given port number
--proxies <url1,[url2],...>: Relay connections through HTTP/SOCKS4 proxies
--data <hex string>: Append a custom payload to sent packets
--data-string <string>: Append a custom ASCII string to sent packets
--data-length <num>: Append random data to sent packets
--ip-options <options>: Send packets with specified ip options
--ttl <val>: Set IP time-to-live field
--spoof-mac <mac address/prefix/vendor name>: Spoof your MAC address
--badsum: Send packets with a bogus TCP/UDP/SCTP checksum
OUTPUT:
-oN/-oX/-oS/-oG <file>: Output scan in normal, XML, s|<rIpt kIddi3,
and Grepable format, respectively, to the given filename.
-oA <basename>: Output in the three major formats at once
-v: Increase verbosity level (use -vv or more for greater effect)
-d: Increase debugging level (use -dd or more for greater effect)
--reason: Display the reason a port is in a particular state
--open: Only show open (or possibly open) ports
--packet-trace: Show all packets sent and received
--iflist: Print host interfaces and routes (for debugging)
--append-output: Append to rather than clobber specified output files
--resume <filename>: Resume an aborted scan
--noninteractive: Disable runtime interactions via keyboard
--stylesheet <path/URL>: XSL stylesheet to transform XML output to HTML
--webxml: Reference stylesheet from Nmap.Org for more portable XML
--no-stylesheet: Prevent associating of XSL stylesheet w/XML output
MISC:
-6: Enable IPv6 scanning
-A: Enable OS detection, version detection, script scanning, and traceroute
--datadir <dirname>: Specify custom Nmap data file location
--send-eth/--send-ip: Send using raw ethernet frames or IP packets
--privileged: Assume that the user is fully privileged
--unprivileged: Assume the user lacks raw socket privileges
-V: Print version number
-h: Print this help summary page.
EXAMPLES:
nmap -v -A scanme.nmap.org
nmap -v -sn 192.168.0.0/16 10.0.0.0/8
nmap -v -iR 10000 -Pn -p 80
SEE THE MAN PAGE ([https://nmap.org/book/man.html](https://nmap.org/book/man.html)) FOR MORE OPTIONS AND EXAMPLES
```

## Descubrimiento de hosts y escaneo inicial

El primer paso que harás siempre que uses Nmap es definir qué buscas: escanear una lista de IP o equipos, saber en qué equipo se ejecuta algún servicio o detectar si hay alguna restricción como un firewall.

- `nmap -sL 192.168.1.0/24`: realiza un escaneo de lista (*List Scan*) que enumera todas las direcciones IP de un rango o red especificada sin enviar ningún paquete a los objetivos.
- `nmap -Pn <IP>`: hace un escaneo de puertos evitando hacer ping a cada objetivo, asumiendo que todos están activos para tratar de evitar un bloqueo.

### Mi escaneo de entrada

```bash
sudo nmap -Pn -sS -sV -O -A -T4 \
-p 1-1000 \
-oA name <IP>
```

- `nmap -sS <IP>`: conocido como *TCP SYN Scan* o *Half-Open Scan* (escaneo semiabierto). Permite obtener información sobre el estado de los puertos TCP sin completar conexiones. Es de los más rápidos siempre y cuando no haya un firewall bloqueándolo.
- `nmap -sV <IP>`: intenta detectar qué servicios están corriendo en los puertos y sus versiones.
- `nmap -O --osscan-guess <IP>`: activa la detección de sistemas operativos, mientras que `--osscan-guess` le indica a Nmap que sea más agresivo al presentar posibles coincidencias cuando no consigue una identificación suficientemente precisa.
- `nmap -T4 <IP>`: define la velocidad/agresividad del escaneo (de `-T0` a `-T5`). `-T0` es más lento y reduce la probabilidad de ser detectado por un filtro o firewall; `-T5` es mucho más rápido pero aumenta la probabilidad de ser bloqueado. Ninguno garantiza ser indetectable o detectable por sí solo.
- `nmap -p 80,443,8080 <IP>`: escanea puertos específicos. Puedes indicar puertos concretos o un rango, como `-p 1-1000`.
- `nmap -oN resultado.txt <IP>`: guarda la salida **normal** (legible) en un archivo `.txt`, similar a lo que ves en consola al terminar.
- `nmap -oA name <IP>`: guarda la salida en tiempo real en tres formatos:
- `name.nmap`: texto legible.
- `name.xml`: formato XML.
- `name.gnmap`: formato *grepable*.

## Otros comandos útiles

- `nmap -iL objetivos.txt`: lee una lista de direcciones IP, dominios o redes desde un archivo de texto y escanea los objetivos indicados.
- `nmap -sT <IP>`: realiza un escaneo de conexión TCP (*TCP Connect Scan*) para descubrir qué puertos TCP están abiertos en un equipo o red.
- `nmap -sn <IP>`: sin escaneo de puertos (*Ping Scan*); muestra únicamente los hosts que respondieron a las sondas (como ping o *traceroute*).
- `nmap --top-ports 50 <IP>`: escanea una cantidad específica de puertos más comunes (por ejemplo, los 50 principales).
- `nmap -F <IP>`: modo rápido (*Fast*); escanea los 100 puertos más frecuentes.
- `nmap -sA <IP>`: escaneo ACK; ayuda a estudiar reglas de filtrado de firewalls, pero no identifica puertos abiertos.
- `nmap --open <IP>`: muestra únicamente los puertos abiertos o posiblemente abiertos, omitiendo los demás estados.
- `nmap -r <IP>`: escanea los puertos de forma secuencial (en orden numérico) en lugar de usar el orden aleatorio predeterminado.
- `nmap -A <IP>`: activa varias funciones de detección avanzada: detección de sistema operativo, detección de versiones, scripts predeterminados y *traceroute*.
- `nmap -sC <IP>`: ejecuta los scripts predeterminados del *Nmap Scripting Engine* (NSE) para recopilar información adicional sobre servicios y configuraciones.

## Evasión de firewall e IDS

Ninguna herramienta garantiza evitar firewalls o IDS por completo, pero estas opciones ayudan a probar o intentar sortear ciertos filtros:

- `nmap -S <IP>`: falsifica tu IP de origen para usar una dirección distinta a tu IP real.
- `--source-port <número_de_puerto>` o `-g <número_de_puerto>`: falsifica el puerto de origen (puedes usar cualquiera de las dos opciones).
- `sudo nmap --spoof-mac <MAC address, prefix o nombre> <IP>`: sirve para evadir filtros basados en direcciones MAC (como listas blancas) o para ocultar el fabricante de tu dispositivo en redes locales. Solo funciona en red local, ya que la dirección MAC no viaja a través de routers hacia internet.

## Otras opciones e interacción en vivo

- `--privileged`: le indica a Nmap que asuma que el usuario tiene suficientes privilegios para trabajar con sockets crudos, capturar paquetes y realizar operaciones que en sistemas UNIX suelen requerir `root`.

### Ejecución interactiva

Durante la ejecución de Nmap puedes usar teclas para ajustar ciertos parámetros al vuelo:

- `v` / `V`: incrementa o reduce el detalle (*verbose*).
- `d` / `D`: incrementa o reduce el nivel de depuración (*debug*).
- `p` / `P`: activa o desactiva la traza de paquetes.
- `?`: muestra en pantalla esta ayuda interactiva.
- Cualquier otra tecla: imprime un mensaje de estado, como por ejemplo:

```shell
Stats: 0:00:07 elapsed; 20 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 33.33% done; ETC: 20:57 (0:00:12 remaining)
```
