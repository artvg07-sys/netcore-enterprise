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
