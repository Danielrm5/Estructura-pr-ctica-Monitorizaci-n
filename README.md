# Estructura de Práctica y Monitorización en Proxmox (Prometheus + Grafana + Discord)

Documentación completa del despliegue de la infraestructura virtualizada en **Proxmox VE** (`172.26.0.3:8006`, nodo `pve2`, pool `Proyecto.2asird04`), su monitorización integral mediante **Prometheus**, **Grafana** y **Exporters**, las pruebas reales de estrés y tráfico de red, y el sistema de **alertas en Discord**.

---

## Arquitectura desplegada

| Máquina | Tipo | VMID | SO / Plantilla | Red (`vmbr0`) | Servicios principales |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`sevilla`** | Contenedor LXC | `204005` | Debian 13 (`debian-13-standard_13.6-1`) | `172.26.24.188/16` (estática) | Prometheus (`:9090`), Grafana 13.4.0 (`:3000`), Node Exporter (`:9100`), SNMP Exporter (`:9116`) |
| **`Hanoi`** | Contenedor LXC | `204006` | Debian 13 (`debian-13-standard_13.6-1`) | `172.26.2.54/16` (estática) | Apache HTTP Server 2.4 (`:80`), Node Exporter (`:9100`), Apache Exporter (`:9117`) |
| **`Roma`** | Máquina Virtual QEMU | `204011` | pfSense CE `2.6.0-RELEASE` (FreeBSD) | `172.26.2.204/16` (estática) | Firewall pfSense (`:443` webConfigurator), `snmpd` (UDP `161`) |

```mermaid
flowchart LR
    subgraph Proxmox ["Proxmox VE (pve2 - vmbr0: 172.26.0.0/16)"]
        Sevilla["LXC 204005: sevilla (172.26.24.188)\nPrometheus :9090 | Grafana :3000\nNode Exporter :9100 | SNMP Exporter :9116"]
        Hanoi["LXC 204006: Hanoi (172.26.2.54)\nApache2 :80\nNode Exporter :9100 | Apache Exporter :9117"]
        Roma["QEMU 204011: Roma (172.26.2.204)\npfSense 2.6.0\nSNMPd UDP :161 | HTTPS :443"]
    end

    Discord["Discord\n(Webhook Contact Point)"]

    Sevilla -- "Scrape HTTP :9100 y :9117" --> Hanoi
    Sevilla -- "SNMP v2c UDP :161 (vía :9116)" --> Roma
    Sevilla -- "Alertmanager Webhook" --> Discord
```

---

## Índice de documentación

1. [1.- Despliegue de contenedores y pfSense en Proxmox](./1.-%20Despliegue%20de%20contenedores%20y%20pfSense%20en%20Proxmox.md)
2. [2.- Instalación y configuración de Prometheus, Exporters y Grafana](./2.-%20Instalación%20y%20configuración%20de%20Prometheus,%20Exporters%20y%20Grafana.md)
3. [3.- Dashboards en Grafana](./3.-%20Dashboards%20en%20Grafana.md)
4. [4.- Pruebas de estrés, tráfico de red y alertas en Discord](./4.-%20Pruebas%20de%20estrés,%20tráfico%20de%20red%20y%20alertas%20en%20Discord.md)

## Ficheros de configuración

- [`configs/prometheus.yml`](./configs/prometheus.yml) — Configuración de *jobs* y *targets* de Prometheus (`sevilla`, `Hanoi`, `Roma`).
- [`configs/snmp.yml`](./configs/snmp.yml) — Configuración `if_mib` y comunidad `public` para `prometheus-snmp-exporter`.
- [`configs/grafana-datasource-prometheus.yml`](./configs/grafana-datasource-prometheus.yml) — Provisión del Data Source `Prometheus` en Grafana.

## Scripts de pruebas de estrés

- [`scripts/estres_sevilla.sh`](./scripts/estres_sevilla.sh) — Pruebas de CPU, RAM, disco `/` y red en `sevilla`.
- [`scripts/estres_hanoi.sh`](./scripts/estres_hanoi.sh) — Pruebas de Apache (`ab`), CPU, RAM, disco `/` y caída controlada de Apache en `Hanoi`.
- [`scripts/estres_roma.sh`](./scripts/estres_roma.sh) — Pruebas de tráfico HTTPS (`B/s`) y paquetes por segundo (`pps`) sobre `Roma`.
