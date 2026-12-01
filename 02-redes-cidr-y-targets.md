# Máscaras de red, CIDR y objetivos (targets)

## Qué son las máscaras de red y CIDR

Una máscara de red es un valor de 32 bits utilizado para dividir direcciones IP en dos partes: la parte de la red y la parte del host. Seguramente has visto direcciones IP como `173.35.53.129`; la máscara especifica cuántos bits de la dirección IP pertenecen a la red y cuáles al dispositivo. Cada bloque (octeto) equivale a 8 bits.

Por ejemplo, la máscara `255.255.255.0` equivale en binario a `11111111.11111111.11111111.00000000`. Aquí, los 24 unos iniciales indican los bits de red y los 8 ceros restantes los bits de host. Otro ejemplo es `192.168.123.132`, que en notación binaria es el número de 32 bits `11000000101010000111101110000100`. Como este número puede ser difícil de leer, se divide en cuatro bloques de 8 bits.

### Cálculo de hosts en una máscara de red

Para calcular cuántos hosts puede tener una red con una máscara dada —por ejemplo, `255.255.255.0` (`/24`), que deja 8 bits para hosts— se usa la fórmula:

2^(número de bits de host) - 2 = cantidad de hosts utilizables

En este caso: `2^8 - 2 = 254` hosts utilizables (se restan 2 direcciones reservadas: la de red y la de broadcast).

### Qué es CIDR

**CIDR** (*Classless Inter-Domain Routing*, o enrutamiento interdominio sin clases) es un método de asignación de direcciones IP y representación de máscaras que simplifica la notación usando una barra diagonal (`/`) seguida de la cantidad de bits de red. Por ejemplo, `192.168.1.0/24` equivale a la máscara `255.255.255.0`.

Históricamente, existían clases de red con tamaños fijos:

- **Clase A:** 8 bits de prefijo de red (ejemplo: `44.0.0.1`, donde `44` es la red y `0.0.1` es el host). Admitía `16,777,214` hosts.
- **Clase B:** 16 bits de prefijo de red (ejemplo: `128.16.0.2`, donde `128.16` es la red y `0.2` es el host). Admitía `65,534` hosts.
- **Clase C:** 24 bits de prefijo de red (ejemplo: `192.168.1.100`, donde `192.168.1` es la red y `100` es el host). Admitía `254` hosts.

| CIDR | Máscara de subred | Hosts utilizables |
| :--- | :--- | :--- |
| `/8` | `255.0.0.0` | 16,777,214 |
| `/16` | `255.255.0.0` | 65,534 |
| `/18` | `255.255.192.0` | 16,382 |
| `/24` | `255.255.255.0` | 254 |
| `/26` | `255.255.255.192` | 62 |
| `/28` | `255.255.255.240` | 14 |
| `/30` | `255.255.255.252` | 2 |
| `/31` | `255.255.255.254` | 2 (en enlaces punto a punto) |
| `/32` | `255.255.255.255` | 1 dirección |

## Objetivos específicos (targets) en Nmap

Puedes definir objetivos usando notación CIDR. Por ejemplo, `192.168.10.0/24` analizará las 256 direcciones desde `192.168.10.0` hasta `192.168.10.255`; incluso si escribes `192.168.10.49/24`, el rango escaneado será el mismo.

Si pasas `205.217.153.62/16`, Nmap analizará las direcciones entre `205.217.0.0` y `205.217.255.255`. En Nmap, el prefijo más amplio permitido es `/1` (prácticamente todo el espacio IPv4) y el más específico es `/32` (una sola IP).

También puedes especificar listas separadas por comas, números o rangos por octeto:

- `192.168.0-255.1-254`: omite las direcciones que terminan en `.0` o `.255` dentro del rango indicado.
- `0-255.0-255.13.37`: realiza un sondeo amplio de direcciones IP que terminan en `.13.37` (útil para muestreos o investigación).
- `nmap 192.101-255.123.23`: escanea desde `192.101.123.23` hasta `192.255.123.23`, omitiendo los primeros valores del segundo octeto (`0-100`).
