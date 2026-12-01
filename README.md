# 📡 Guía Práctica de Nmap en Español

Apuntes para usar **Nmap** desde cero. Todo lo que uso para descubrir equipos, auditar puertos y detectar servicios en una red, explicado de forma sencilla.

---

## 📚 Contenido de la guía

1. [Estados de los puertos](./01-estados-de-puertos.md) — Qué es Nmap y qué significa cada estado (`open`, `closed`, `filtered`, etc.).
2. [Máscaras de red, CIDR y objetivos](./02-redes-cidr-y-targets.md) — Cálculo de hosts, notación CIDR y rangos por octetos.
3. [Comandos y escaneos](./03-comandos-y-escaneos.md) — Descubrimiento de hosts, tipos de escaneo, evasión básica y ejecución interactiva.
4. [Ejemplos prácticos](./04-ejemplos-practicos.md) — Comandos reales y cómo leer sus salidas en consola.
5. [Puertos comunes](./05-puertos-comunes.md) — Tabla de referencia rápida de puertos y servicios frecuentes.
6. [Conclusión y alcance](./06-conclusion-y-alcance.md) — Notas finales y enfoque en IPv4.

---

## 🚀 Instalación rápida

- **Linux (Ubuntu/Debian/Parrot/Kali):** `sudo apt update && sudo apt install nmap`
- **Windows / macOS:** Descarga el instalador oficial desde [nmap.org](https://nmap.org/download.html).

---

## Referencias oficiales

Estas son mis notas personales y lo que suelo usar la mayoría de las veces. Si quieres profundizar, consulta la documentación oficial:

- **[Documentación en español](https://nmap.org/man/es/index.html)** (versiones pasadas).
- **[Documentación en inglés](https://nmap.org/book/man.html)** (versión más reciente).
