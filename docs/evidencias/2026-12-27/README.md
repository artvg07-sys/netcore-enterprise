# Evidencias de salida por FW01 · 27 de diciembre de 2026

[Informe de pruebas](../../pruebas/2026-12-27-nat.md) · [Reglas v2](../../../infrastructure/firewall/netcore-nat-v2.nft) · [Registro de trabajo](../../../README.md)

Los siete extractos son transcripciones parciales de terminal agrupadas por prueba. Se han abreviado rutas personales, campos de las capturas, cabeceras HTTP, espacios y líneas sin relación con cada prueba. Los corchetes indican el equipo y la fase. Las capturas de tráfico de los extractos 02 y 03 corresponden a los ensayos temporales anteriores a la v2.

| Extracto | Qué permite comprobar |
|---|---|
| [01 · Estado inicial](01-inicio.txt) | Tabla v1, rutas directas y fuentes de hora observadas antes de migrar |
| [02 · NAT de SRV01](02-nat-srv01.txt) | Cambio de IP de origen entre SERVIDORES y la WAN con el mismo número de secuencia TCP |
| [03 · NAT de SRV02](03-nat-srv02.txt) | Traducción a la salida y entrega de la respuesta en la DMZ |
| [04 · Validación de la v2](04-reglas-v2.txt) | Retirada de reglas temporales, corrección de sintaxis y ensayos con las dos rutas de host |
| [05 · Contadores de FW01](05-contadores.txt) | Dos lecturas de la misma tabla antes de la recarga |
| [06 · Migración de SRV01](06-migracion-srv01.txt) | Cambio de métrica, selección de ruta, DNS, HTTP y pings de control |
| [07 · Recarga y perfil](07-recarga-y-perfil.txt) | Copia de la v1, instalación de la v2, comparación y comprobación del perfil guardado de SRV01 |

Los originales se guardan en las máquinas virtuales. En FW01 se usaron `~/netcore-evidencias/nat/` y `~/netcore-evidencias/firewall/`. En SRV01 se usó `~/netcore-evidencias/migracion/`. Las pruebas son manuales. Las líneas de tcpdump se conservan como texto.

## Referencias horarias

| Hora local del 27/12 | Evidencia |
|---|---|
| 16:33:29 | Inicio registrado por FW01 |
| 17:03:10 y 17:14:51 | Capturas de SRV01 y SRV02 en FW01 |
| 18:26:48 | Marca de seguimiento durante la revisión de la v2 |
| 18:47 | Hora de modificación visible en la copia previa a la instalación |

La última referencia corresponde a una operación de la sesión. La hora exacta de cierre y la duración de cada pausa quedan sin medir. El README registra un intervalo de dedicación efectiva.
