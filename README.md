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

**Última actualización · 25 de diciembre de 2026**

El anteproyecto está terminado. La implementación se encuentra en la fase de segmentación de red. Ya se ha comprobado la comunicación de SRV01 con la interfaz de FW01 de su segmento.

| Fase | Estado |
|---|---|
| Análisis de requisitos, viabilidad y diseño | Completada |
| Anteproyecto v4.0 | Completada |
| Preparación de FW01, SRV01 y SRV02 | Completada |
| Segmentación de red | En curso |
| Creación de CLIENT01 | Pendiente |
| Filtrado con nftables y NAT en FW01 | Pendiente |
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
| SRV02 | DMZ | `192.168.30.10/24` | Dirección prevista, pendiente de verificar |
| CLIENT01 | LAN | DHCP | Máquina pendiente de crear |
