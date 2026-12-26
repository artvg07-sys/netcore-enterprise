# Evidencias de red y filtrado · 26 de diciembre de 2026

[Informe de pruebas](../../pruebas/2026-12-26-firewall.md) · [Configuraciones](../../../infrastructure/firewall/README.md)

Estos archivos son **transcripciones parciales de las salidas de terminal de la sesión**. Se agruparon por prueba y se normalizaron los espacios. Se omiten identificadores de contenedores, direcciones físicas, nombres de usuario, líneas de otras prácticas y datos de sesión. Los títulos entre corchetes identifican la máquina o el momento de la captura.

| Extracto | Qué se puede comprobar |
|---|---|
| [01 · Red y Docker](01-red-y-docker.txt) | Direcciones, rutas, conectividad y estado de FW01 antes y después de desactivar Docker |
| [02 · Firewall base](02-base-y-reinicio.txt) | Validación, acceso local, contadores y dos comprobaciones de reinicio distintas |
| [03 · Tráfico entre redes](03-aislamiento-icmp.txt) | Bloqueo, excepción ICMP provisional y retirada |
| [04 · TCP 9100](04-tcp-9100.txt) | Escucha en SRV02, solicitudes desde ambos extremos y contadores de FW01 |
| [05 · Configuración guardada](05-recarga.txt) | Instalación, recarga y comparación sin contadores |

## Límites de la evidencia

Los ficheros originales quedaron en las máquinas virtuales. Esta carpeta conserva los valores observados en el material compartido. El primer intento a TCP 9100 consta en SRV01. No se dispone de una captura independiente del contador de FW01 para ese intento concreto. La lectura a cero corresponde al momento posterior a cargar la nueva tabla.

El registro de pruebas es manual. Los extractos no proceden de una ejecución de NetCore System Check.
