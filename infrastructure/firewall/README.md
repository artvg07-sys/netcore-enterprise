# FW01 · Configuración de red y recuperación

[NAT y migración del 27/12](../../docs/pruebas/2026-12-27-nat.md) · [Filtrado del 26/12](../../docs/pruebas/2026-12-26-firewall.md) · [Evidencias](../../docs/evidencias/2026-12-26/README.md) · [Decisiones](../../docs/decisiones-tecnicas/registro-decisiones.md)

## Archivos

| Archivo | Función |
|---|---|
| [netcore-base.nft](netcore-base.nft) | Punto de partida con el reenvío bloqueado. Se comprobó tras reiniciar FW01. |
| [netcore-forward-v1.nft](netcore-forward-v1.nft) | Versión del 26/12/2026. Añade el seguimiento de conexiones y el inicio de TCP 9100 de SRV01 a SRV02. Se instaló y verificó mediante recarga. |
| [netcore-nat-v2.nft](netcore-nat-v2.nft) | Versión instalada el 27/12/2026. Añade la política de salida IPv4 y NAT para los dos servidores. Recarga verificada. Reinicio pendiente. |
| [99-netcore-forwarding.conf](99-netcore-forwarding.conf) | Ajuste de reenvío IPv4 para `/etc/sysctl.d/`. Valor comprobado después de reiniciar. |

Las configuraciones se han transcrito a partir de las reglas y valores de la sesión, con comentarios y sangría normalizados. Cada versión reemplaza la tabla `inet netcore` completa y reinicia sus contadores. La v2 conserva el permiso TCP 9100 de la v1. Volver a la base o a la v1 retira el NAT de FW01 y deja sin salida a los servidores que dependen de él.

## Política de la v2

| Tráfico que inicia el servidor | Tratamiento en FW01 |
|---|---|
| SRV01 → SRV02, TCP 9100 | Permitir entre SERVIDORES y DMZ. El tráfico entre segmentos conserva las IP de origen. |
| SRV01 o SRV02 → `192.168.1.1`, UDP/TCP 53 | Permitir DNS provisional antes del descarte de destinos privados. |
| Resto de destinos incluidos en el conjunto de bloqueo de `salida_wan` | Descartar antes de evaluar los permisos web y de hora. |
| Otros destinos por WAN, TCP 80/443, UDP 123 y TCP 4460 | Permitir para web y sincronización horaria. La regla comprueba los puertos, sin identificar la aplicación. |
| Resto de conexiones nuevas reenviadas | Descartar. El reenvío IPv6 se descarta antes de comprobar el estado de conexión. |

La cadena `forward` comprueba la interfaz de entrada y el origen de cada servidor antes del salto a `salida_wan`. El salto requiere que la interfaz de salida sea `enp0s3`. En `postrouting`, una regla de `masquerade` por servidor permite distinguir las traducciones hacia la WAN. El adaptador NAT de FW01 se mantiene en VirtualBox. Los adaptadores NAT de los servidores están pendientes de retirar.

## Entorno del laboratorio

| Interfaz de FW01 | Uso | IPv4 observada |
|---|---|---|
| `enp0s3` | WAN de VirtualBox por DHCP | `10.0.2.15/24` |
| `enp0s8` | SERVIDORES | `192.168.20.1/24` |
| `enp0s9` | LAN | `192.168.10.1/24` |
| `enp0s10` | DMZ | `192.168.30.1/24` |

La política de entrada bloquea las nuevas conexiones SSH al propio cortafuegos. Para reproducir la sesión se utiliza la consola local de VirtualBox en FW01, con Docker y su socket deshabilitados y sin otras reglas de filtrado. Verificar los nombres de las interfaces y el estado actual antes de realizar cambios. Guardar primero los contadores necesarios para documentar la prueba.

```bash
ip -br address
ip route
sudo nft list ruleset
sysctl net.ipv4.ip_forward
```

## Reproducir la instalación en FW01

Ejecutar desde `infrastructure/firewall/` en la VM del laboratorio. El procedimiento parte de un `/etc/nftables.conf` existente. Conservar una copia identificable en cada intervención y anotar su ruta. Las copias de la VM son `/etc/nftables.conf.pre-9100` antes de la v1 y `/etc/nftables.conf.pre-v2` antes de la v2.

```bash
respaldo=$(sudo mktemp /etc/nftables.conf.pre-netcore.XXXXXX) &&
sudo cp -p /etc/nftables.conf "$respaldo" &&
printf 'Copia guardada en %s\n' "$respaldo"
```

Tras verificar la copia, elegir una versión y validar el fichero antes de instalarlo. Para el ensayo de aislamiento se elige `netcore-base.nft`. Para reproducir el cierre del 27/12 se utiliza la v2.

```bash
version=netcore-nat-v2.nft
sudo install -o root -g root -m 0640 "$version" /etc/nftables.conf.nueva &&
sudo nft -c -f /etc/nftables.conf.nueva &&
sudo mv /etc/nftables.conf.nueva /etc/nftables.conf &&
sudo systemctl enable nftables.service &&
sudo systemctl reload-or-restart nftables.service
```

Comprobar el filtrado antes de habilitar el reenvío. Deben aparecer las políticas DROP en `input` y `forward`. Verificar la regla TCP 9100. En la v2 deben aparecer también los dos saltos a `salida_wan` y las dos reglas `masquerade` en `postrouting`.

```bash
sudo nft list table inet netcore
systemctl is-active nftables
systemctl is-enabled nftables
```

En una instalación inicial, si ya existe un ajuste local de reenvío, revisarlo y conservarlo antes de sustituirlo. Aplicar solo el fichero del laboratorio.

```bash
sudo install -o root -g root -m 0644 99-netcore-forwarding.conf /etc/sysctl.d/99-netcore-forwarding.conf &&
sudo sysctl -p /etc/sysctl.d/99-netcore-forwarding.conf
sysctl net.ipv4.ip_forward
```

## Validación y recuperación

La prueba entre los dos servidores necesita rutas de ida y vuelta por FW01. Confirmarlas desde cada servidor con los destinos del [informe](../../docs/pruebas/2026-12-26-firewall.md). El 27/12 se guardó la puerta de enlace de SRV01 en el perfil `NETCORE-SERVERS`. En SRV02 solo se probó la salida a `1.1.1.1` mediante una ruta temporal. Una recarga de las reglas de FW01 no configura las rutas de SRV01 ni de SRV02.

Para comparar la tabla activa y la configuración cargada por el servicio, excluir los contadores con `-s`. Se espera un código de salida 0 y ninguna diferencia.

```bash
prueba=$(mktemp -d) &&
sudo nft -s list table inet netcore > "$prueba/antes.txt" &&
sudo systemctl reload nftables.service &&
sudo nft -s list table inet netcore > "$prueba/despues.txt" &&
diff -u "$prueba/antes.txt" "$prueba/despues.txt"
```

Para recuperar las reglas previas desde la misma consola, utilizar la copia creada antes de la intervención. Si se ha cambiado de terminal, restablecer primero `respaldo` con la ruta anotada. Este procedimiento restaura el fichero de nftables. El estado del reenvío IPv4 se administra por separado.

```bash
sudo test -s "$respaldo" &&
sudo nft -c -f "$respaldo" &&
sudo install -o root -g root -m 0640 "$respaldo" /etc/nftables.conf &&
sudo systemctl reload nftables.service &&
sudo nft list ruleset
```

## Referencias

- [Ubuntu · Gestión y persistencia de nftables](https://documentation.ubuntu.com/security/security-features/network/firewall/nftables/)
- [Netfilter · Manual de nft](https://netfilter.org/projects/nftables/manpage.html)
- [NetworkManager · Perfiles y cambios temporales con nmcli](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli.html)
- [Ubuntu · Manual de nc.openbsd](https://manpages.ubuntu.com/manpages/resolute/man1/nc.openbsd.1.html)
