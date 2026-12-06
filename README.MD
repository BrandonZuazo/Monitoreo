Stack de Monitoreo en Docker Compose con Grafana, Prometheus y Blackbox

Proyecto de observabilidad e infraestructura para monitorear los recursos básicos de un servidor Linux y la latencia de servicios web externos.

Arquitectura y Componentes

Servicios desplegados de forma declarativa mediante `docker-compose.yml` que se comunican a través de una red interna dedicada (`monitoring`):

**Prometheus (`:9090`): Motor de recolección y almacenamiento de métricas de series temporales.
**Grafana (`:3000`): Visualizador de datos y paneles.
**Blackbox Exporter (`:9115`): Sondeo activo externo (HTTP/HTTPS) para medir tiempos de respuesta y disponibilidad.

Estructura del Proyecto

monitoreo/
├── blackbox/
│   └── blackbox.yml                 
├── grafana/
│   └── monitoring-dashboard.json    
├── prometheus/
│   └── prometheus.yml              
├── docker-compose.yml               
├── .gitignore
└── README.md

## Vista Previa del Dashboard

![Dashboard de Monitoreo en Grafana](Dashboard.png)
