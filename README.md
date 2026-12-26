# NetCore Enterprise

**Proyecto final de 2.º de ASIR · Curso 2026/2027**

## 1. Descripción

NetCore Enterprise reproduce en VirtualBox la infraestructura de NetCore Solutions, una empresa ficticia. El laboratorio separa los equipos de usuarios, los servicios internos y las aplicaciones web en tres redes. El cortafuegos FW01 controla el tráfico entre ellas.

El diseño incluye tres herramientas propias.

- **NetCore Control** permitirá al equipo técnico consultar el inventario, las métricas y las incidencias.
- **NetCore Intranet** permitirá a los empleados abrir solicitudes de soporte y consultar su estado. Una API interna conectará ambos portales.
- **NetCore System Check** comprobará los servicios y generará informes JSON con los resultados de cada prueba.

## 2. Objetivos principales

- Segmentar la red y verificar qué comunicaciones se permiten y cuáles se bloquean.
- Administrar servidores Linux y centralizar la identidad de los usuarios.
- Desplegar las aplicaciones con Docker Compose y proteger el acceso web.
- Automatizar tareas repetibles con Ansible.
- Monitorizar los sistemas, detectar fallos y enviar alertas.
- Realizar copias de seguridad y comprobar que se pueden restaurar.
- Documentar el trabajo y conservar pruebas reproducibles de cada bloque.

## 3. Tecnologías del proyecto

El laboratorio utiliza **Oracle VirtualBox**, Ubuntu 26.04.1 LTS y NetworkManager. El control de versiones se realiza con Git y GitHub. La tabla recoge las tecnologías previstas para los siguientes bloques.

| Área | Tecnologías previstas |
|---|---|
| Red y servicios básicos | nftables, BIND 9, Kea DHCP y Chrony |
| Identidad | OpenLDAP y MIT Kerberos |
| Seguridad | WireGuard, Suricata, OpenSSL, ModSecurity y OWASP CRS |
| Despliegue web | Docker Compose, Nginx, Apache HTTP Server y PHP-FPM |
| NetCore Control | Python, FastAPI y PostgreSQL |
| NetCore Intranet | PHP y MariaDB |
| Automatización y monitorización | Ansible, Prometheus, Grafana y Alertmanager |
| Copias de seguridad | Restic |

## 4. Estructura prevista del repositorio

```text
.
├── docs/           # Documentación, análisis, arquitectura, pruebas y memoria
├── infrastructure/ # Virtualización, redes y automatización
├── services/       # Configuración de los servicios de infraestructura
├── platform/       # Desarrollo de NetCore Control
├── compose/        # Despliegues mediante Docker Compose
├── scripts/        # Scripts auxiliares
├── tests/          # Pruebas del proyecto
└── backups/        # Documentación y ejemplos no sensibles relacionados con las copias de seguridad
```

## 5. Estado del proyecto

**Última actualización · 26 de diciembre de 2026**

FW01 ya filtra el tráfico entre SERVIDORES y la DMZ. SRV01 puede iniciar una conexión TCP al puerto 9100 de SRV02. La salida a Internet de los servidores sigue pasando por sus adaptadores NAT individuales de VirtualBox. [Ver las pruebas del 26 de diciembre](docs/pruebas/2026-12-26-firewall.md).

| Fase | Estado |
|---|---|
| Análisis de requisitos, viabilidad y diseño | Completada |
| Anteproyecto v4.0 | Completada |
| Preparación de FW01, SRV01 y SRV02 | Completada |
| Segmentación de red | SERVIDORES y DMZ probadas con rutas temporales. LAN pendiente de CLIENT01 |
| Creación de CLIENT01 | Pendiente |
| Filtrado con nftables en FW01 | Firewall base verificado y primera excepción TCP validada. Matriz en curso |
| Salida centralizada y NAT en FW01 | Pendiente |
| DNS, DHCP y NTP | Pendiente |
| OpenLDAP y Kerberos | Pendiente |
| NetCore Control | Pendiente |
| Automatización con Ansible | Pendiente |
| NetCore System Check | Pendiente |
| VPN, detección de intrusiones y protección web | Pendiente |
| Monitorización y alertas | Pendiente |
| NetCore Intranet e integración de los portales | Pendiente |
| Copias de seguridad y restauración | Pendiente |

## 6. Arquitectura del laboratorio

El diagrama muestra la topología prevista una vez que los servidores utilicen FW01 como puerta de enlace. Durante la migración se mantiene el NAT temporal de VirtualBox.

```mermaid
flowchart TD
    WAN["WAN · NAT de VirtualBox"] --> FW["FW01"]
    FW --> LAN["LAN · 192.168.10.0/24"]
    FW --> SERV["SERVIDORES · 192.168.20.0/24"]
    FW --> DMZ["DMZ · 192.168.30.0/24"]
    LAN --> CLIENT["CLIENT01 · pendiente"]
    SERV --> SRV1["SRV01 · servicios internos"]
    DMZ --> SRV2["SRV02 · aplicaciones web"]
```

| Equipo | Interfaz o red | Dirección IPv4 | Estado |
|---|---|---|---|
| FW01 | `enp0s3` · WAN | `10.0.2.15/24` | Activa mediante NAT de VirtualBox |
| FW01 | `enp0s9` · LAN | `192.168.10.1/24` | Configurada |
| FW01 | `enp0s8` · SERVIDORES | `192.168.20.1/24` | Configurada |
| FW01 | `enp0s10` · DMZ | `192.168.30.1/24` | Configurada |
| SRV01 | `enp0s8` · SERVIDORES | `192.168.20.10/24` | Comunicación con FW01 verificada |
| SRV02 | `enp0s8` · DMZ | `192.168.30.10/24` | Comunicación con FW01 verificada |
| CLIENT01 | LAN | DHCP | Máquina pendiente de crear |

## 7. Registro de trabajo

Las duraciones hasta el 26 de diciembre de 2026 son **estimaciones retrospectivas** basadas en las sesiones de trabajo, el historial de Git y la revisión del autor. Las fechas indican cuándo se realizó cada tarea. Los intervalos reflejan la incertidumbre de la estimación.

| Fecha | Actividad | Trabajo realizado | Dedicación estimada |
|---|---|---|---:|
| 15/10/2026 | Investigación del TFG | Comparé ideas de redes, servidores Linux y virtualización. Elegí combinar un laboratorio empresarial con una plataforma de administración propia. | 1 h – 1 h 30 min |
| 22/10/2026 | Análisis de requisitos y viabilidad | Definí los objetivos, revisé los recursos del equipo anfitrión y valoré qué servicios podía desplegar en el tiempo disponible. | 1 h 30 min |
| 26/10/2026 | Planificación de Git y GitHub | Preparé la organización del repositorio y decidí cómo separar la documentación, las configuraciones y las pruebas. | Sin determinar |
| 28/10/2026 | Repositorio y preparación de VirtualBox | Creé el repositorio, añadí el README, el archivo `.gitignore` y el registro de decisiones técnicas. Preparé la clonación de las máquinas Ubuntu en VirtualBox. | 1 h 10 min |
| 30/10/2026 | Configuración inicial de las máquinas | Revisé los nombres de equipo y comprobé que FW01, SRV01 y SRV02 tenían identificadores `machine-id` distintos. Revisé NetworkManager y los adaptadores de red. | 1 h 20 min |
| 06/12/2026 | Primer anteproyecto | Preparé la primera versión del documento a partir de los requisitos y el diseño del laboratorio. | 5 min |
| 07/12/2026 | Revisión del anteproyecto | Revisé el direccionamiento, los servicios de identidad, la integración entre aplicaciones y las pruebas de aceptación. Cerré la versión 4.0 del anteproyecto. | 1 h 15 min |
| 24/12/2026 | Recuperación y preparación del laboratorio | Resolví incidencias de acceso gráfico, cursor y portapapeles. Documenté el problema de SRV02, comprobé la red inicial y preparé las instantáneas y los adaptadores para la segmentación. | 2 h |
| 25/12/2026 | Configuración definitiva de las interfaces de FW01 y SRV01 | Asigné las direcciones internas de FW01, comprobé las rutas y el reenvío IPv4, y configuré el perfil `NETCORE-SERVERS` en SRV01. Verifiqué la comunicación con FW01. | 45 min |
| 26/12/2026 | Firewall y segmentación | Comprobé SRV02 en la DMZ y deshabilité Docker en FW01. Configuré nftables y el reenvío IPv4, probé el aislamiento y una excepción ICMP temporal y validé el acceso de SRV01 a SRV02 por TCP 9100. Guardé la configuración y comparé las reglas tras recargar. | 1 h 45 min – 2 h |

## 8. Control de dedicación

| Periodo | Tiempo estimado |
|---|---:|
| Octubre de 2026 | 5 h – 5 h 30 min |
| Diciembre de 2026 | 5 h 50 min – 6 h 5 min |
| **Total acumulado al 26/12/2026** | **10 h 50 min – 11 h 35 min** |

La sesión del 26 de octubre queda fuera del total porque su duración está sin determinar. El anteproyecto prevé **390 h** para el conjunto del proyecto, incluidas **40 h de contingencia**.

Para las próximas sesiones se registrarán la hora de inicio, la hora de fin, las pausas y el tiempo efectivo, junto con las pruebas realizadas y el commit correspondiente. Las horas medidas se distinguirán de las estimadas.

## 9. Pruebas de red del 25/12/2026

El objetivo de la sesión fue comprobar la configuración de FW01 y verificar que SRV01 alcanza su puerta de enlace interna por la interfaz correcta.

### FW01

| Comprobación | Resultado observado |
|---|---|
| `ip -br address` | Las cuatro interfaces de la sección 6 estaban activas con las direcciones indicadas. |
| `ip route` | Aparecían las tres redes internas y la ruta predeterminada vía `10.0.2.2` por `enp0s3`. |
| `sysctl net.ipv4.ip_forward` | El valor `1` confirmó que el reenvío IPv4 estaba activo. |

### SRV01

El perfil `NETCORE-SERVERS` asigna la dirección `192.168.20.10/24` a `enp0s8`. Durante la migración, la opción `ipv4.never-default yes` mantiene la ruta predeterminada en el adaptador NAT temporal.

| Comprobación | Resultado observado |
|---|---|
| `ip -br address` | `enp0s8` activa con la dirección `192.168.20.10/24`. |
| `ip route get 192.168.20.1` | El tráfico hacia FW01 sale por `enp0s8` con origen `192.168.20.10`. |
| `ping -c 4 192.168.20.1` | 4 respuestas de 4, sin pérdidas. |
| `ip route` | Ruta predeterminada vía `10.0.2.2` por `enp0s3`. |
| `ping -c 4 1.1.1.1` | 4 respuestas de 4 por la salida temporal de VirtualBox. |

**Resultado.** SRV01 alcanza FW01 dentro del segmento SERVIDORES. Queda por comprobar el tráfico entre segmentos, el filtrado con nftables y la salida a Internet a través de FW01.

**Paso previsto al cierre del 25/12.** Configurar SRV02 con `192.168.30.10/24` y comprobar que alcanza la interfaz de la DMZ de FW01 en `192.168.30.1`.

## 10. Filtrado entre SERVIDORES y DMZ · 26/12/2026

Con el mismo proceso de Netcat escuchando en SRV02, la conexión desde SRV01 al puerto 9100/TCP agotó el tiempo de espera antes de aplicar la regla y se estableció después. SRV02 registró el origen `192.168.20.10`. En sentido inverso la conexión agotó el tiempo de espera. SSH y el ping entre servidores siguieron bloqueados en las pruebas.

| Comprobación en FW01 | Resultado |
|---|---|
| Aislamiento inicial | 8 paquetes descartados, 672 bytes |
| Prueba ICMP temporal | 4 solicitudes y 4 respuestas aceptadas. Después retiré la excepción. |
| Regla TCP 9100 | 1 paquete nuevo aceptado, 5 paquetes en la regla de seguimiento y 10 descartes en la regla final |
| Configuración guardada | `nftables` activo y habilitado, reenvío IPv4 a 1 y `diff` sin cambios tras recargar |

La prueba valida el transporte TCP con un servicio simulado. Quedan pendientes el exportador de métricas y la comprobación de esta versión del firewall tras un reinicio. Las rutas entre los dos servidores son temporales y sus adaptadores NAT siguen activos.

- [Informe de las 21 comprobaciones](docs/pruebas/2026-12-26-firewall.md)
- [Extractos de terminal](docs/evidencias/2026-12-26/README.md)
- [Configuración de FW01 y recuperación](infrastructure/firewall/README.md)
- [Registro de decisiones técnicas](docs/decisiones-tecnicas/registro-decisiones.md)

**Próximo paso.** Probar la salida controlada a través de FW01 antes de retirar el NAT individual de los servidores. Después, comprobar las rutas definitivas, la LAN con CLIENT01 y las posibles salidas alternativas por Docker e IPv6.
