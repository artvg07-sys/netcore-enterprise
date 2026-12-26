# FW01 · Configuración de red y recuperación

[Informe de validación](../../docs/pruebas/2026-12-26-firewall.md) · [Evidencias](../../docs/evidencias/2026-12-26/README.md) · [Decisiones](../../docs/decisiones-tecnicas/registro-decisiones.md)

## Archivos

| Archivo | Función |
|---|---|
| [netcore-base.nft](netcore-base.nft) | Punto de partida con el reenvío bloqueado. Se comprobó tras reiniciar FW01. |
| [netcore-forward-v1.nft](netcore-forward-v1.nft) | Versión del 26/12/2026. Añade el seguimiento de conexiones y el inicio de TCP 9100 de SRV01 a SRV02. Se instaló y verificó mediante recarga. |
| [99-netcore-forwarding.conf](99-netcore-forwarding.conf) | Ajuste de reenvío IPv4 para `/etc/sysctl.d/`. Valor comprobado después de reiniciar. |

Las configuraciones se han transcrito a partir de las reglas y valores de la sesión, con comentarios y sangría normalizados. La base y la v1 son alternativas completas para la tabla `inet netcore`. Ambas reemplazan esa tabla, incluidos sus contadores. Ninguna instala NAT ni conserva una excepción ICMP entre servidores.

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

Ejecutar desde `infrastructure/firewall/` en la VM del laboratorio. El procedimiento parte de un `/etc/nftables.conf` existente. Conservar una copia identificable en cada intervención y anotar su ruta. Durante la sesión original la copia previa a la v1 fue `/etc/nftables.conf.pre-9100`.

```bash
respaldo=$(sudo mktemp /etc/nftables.conf.pre-netcore.XXXXXX) &&
sudo cp -p /etc/nftables.conf "$respaldo" &&
printf 'Copia guardada en %s\n' "$respaldo"
```

Tras verificar la copia, elegir una versión y validar el fichero antes de instalarlo. Para el ensayo de aislamiento se elige `netcore-base.nft`. Para reproducir el estado de cierre de la sesión se utiliza la v1.

```bash
version=netcore-forward-v1.nft
sudo install -o root -g root -m 0640 "$version" /etc/nftables.conf.nueva &&
sudo nft -c -f /etc/nftables.conf.nueva &&
sudo mv /etc/nftables.conf.nueva /etc/nftables.conf &&
sudo systemctl enable nftables.service &&
sudo systemctl reload-or-restart nftables.service
```

Comprobar el filtrado antes de habilitar el reenvío. Deben aparecer las políticas DROP en `input` y `forward`. Verificar que la regla de inicio de la v1 menciona ambas interfaces, las dos IP y el puerto 9100.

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

La prueba entre los dos servidores necesita rutas de ida y vuelta por FW01. Confirmarlas desde cada servidor con los destinos del [informe](../../docs/pruebas/2026-12-26-firewall.md). Las rutas de host empleadas en diciembre eran temporales. Una recarga de las reglas de FW01 no configura las rutas de SRV01 ni de SRV02.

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
- [Ubuntu · Manual de nc.openbsd](https://manpages.ubuntu.com/manpages/resolute/man1/nc.openbsd.1.html)
