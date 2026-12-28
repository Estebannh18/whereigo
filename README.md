<div align="center">

# WhereIgo?

**Movilidad urbana inteligente para Bucaramanga: rutas, tráfico y tiempo estimado en un solo mapa**

![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-087EA4?style=flat-square&logo=react&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-eventos-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

<img src="docs/capturas/mapa.png" alt="Planificador de rutas sobre el mapa de Bucaramanga" width="90%">

</div>

WhereIgo? compara opciones de bus y taxi entre dos puntos de la ciudad, muestra alertas de tráfico y estima el tiempo de viaje con una red neuronal. Está hecho con microservicios que se comunican por eventos.

**Contenido:** [Funciones](#funciones) · [Arquitectura](#arquitectura) · [Inicio rápido](#inicio-rápido) · [Calidad y operación](#calidad-y-operación) · [Alcance](#alcance-actual) · [Documentación](#documentación)

## Funciones

| Función | Descripción |
|---|---|
| **Planificador de rutas** | Origen y destino en el mapa, con prioridad por precio, rapidez o menos transbordos. |
| **Alertas de tráfico** | Se actualizan cada 5 segundos. La búsqueda evita rutas que pasan cerca de una alerta cuando hay alternativa. |
| **Tiempo estimado** | Una red neuronal en NumPy predice la duración según distancia, hora, lluvia y congestión. |
| **Rutas frecuentes** | Hasta 10 rutas guardadas en el navegador. |
| **Administración** | Gestión de rutas y paraderos, protegida por rol. |

<div align="center">
<img src="docs/capturas/login.png" alt="Pantalla de inicio de sesión" width="75%">
</div>

## Arquitectura

```mermaid
flowchart LR
    UI["Frontend<br/>React + MapLibre"] --> GW["Gateway<br/>:3000"]
    GW --> AUTH["auth-service<br/>:3001"]
    GW --> TRAF["traffic-service<br/>:3002"]
    GW --> ALERT["alert-service<br/>:3003"]
    GW --> ROUTE["route-service<br/>:3004"]
    GW --> AI["ai-service<br/>:8000"]
    SIM["traffic-simulator"] --> TRAF
    TRAF -- eventos --> MQ(["RabbitMQ"])
    MQ --> ALERT
    MQ --> AI
    ROUTE --> OSRM["OSRM"]
    AUTH & TRAF & ALERT & ROUTE --> DB[("PostgreSQL")]
```

| Servicio | Tecnología | Responsabilidad |
|---|---|---|
| `gateway` | NestJS | Única puerta de entrada del frontend |
| `auth-service` | NestJS + TypeORM | Registro, inicio de sesión, JWT y roles |
| `traffic-service` | NestJS + TypeORM | Lecturas de tráfico e incidentes; publica eventos |
| `alert-service` | NestJS + TypeORM | Convierte los incidentes en alertas |
| `route-service` | NestJS + TypeORM | Rutas, paraderos y búsqueda |
| `ai-service` | FastAPI + NumPy | Predicción de tiempo y tarifa |
| `traffic-simulator` | TypeScript | Genera tráfico sintético para la demo |

## Inicio rápido

Necesitas Docker y Node.js.

1. Crea los archivos de configuración (en Git Bash, macOS o Linux):

   ```bash
   git clone https://github.com/Estebannh18/whereigo.git
   cd whereigo
   for d in services/*/ frontend/; do cp "$d.env.example" "$d.env"; done
   ```

2. Pon **el mismo valor** de `JWT_ACCESS_SECRET` en `services/auth-service/.env` y `services/gateway/.env`.

3. Levanta el backend y, en otra terminal, el frontend:

   ```bash
   docker compose up --build
   ```

   ```bash
   cd frontend && npm install && npm run dev
   ```

4. Abre <http://localhost:5173>. La documentación de la API de autenticación queda en <http://localhost:3001/docs>.

Para publicarlo en Render y Vercel, sigue la [guía de despliegue](docs/despliegue.md).

## Calidad y operación

El ciclo de vida completo se aplica a `auth-service` y `ai-service`:

- **Pruebas:** Jest y pytest, con ESLint y Ruff.
- **Integración continua:** GitHub Actions, CodeQL, Trivy, gitleaks y Dependabot.
- **Operación:** Nagios con avisos por Telegram y un [runbook](docs/runbook.md) de incidentes.
- **Monitoreo:** Prometheus y Grafana, con seguimiento del error del modelo.

## Alcance actual

Es un prototipo académico, hecho en equipo:

- El tráfico es simulado y el modelo se entrena con datos sintéticos.
- El cálculo de buses es heurístico, con tres rutas de ejemplo. Metrolínea no publica un GTFS oficial.
- Los trazados viales salen de OSRM. Falta integrar una red multimodal real.

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/architecture.md) | Contratos de API, base de datos y eventos |
| [Decisiones (ADR)](docs/adr) | Por qué microservicios, NestJS, FastAPI y Nagios |
| [Ciclo de vida](docs/ciclo-de-vida.md) | Herramientas y evidencias por fase |
| [Ambientes](docs/environments.md) | Variables de cada servicio |
| [Despliegue](docs/despliegue.md) | Render y Vercel paso a paso |
| [Datos GTFS](gtfs-data/README.md) | Fuente y limitaciones |
