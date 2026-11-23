# barriodigital-contracts

Repositorio de contratos REST para los componentes que permanecen activos en
BarrioDigital. Las rutas de la versión inicial usan el prefijo `/api/v1`.

## OpenAPI

| Archivo | Servicio |
|---|---|
| `openapi/request.openapi.yaml` | `ms-barriodigital-requests` |
| `openapi/catalog.openapi.yaml` | `ms-barriodigital-catalog` |
| `openapi/crews.openapi.yaml` | `ms-barriodigital-crews` |
| `openapi/report.openapi.yaml` | `ms-barriodigital-report` |
| `openapi/bff.openapi.yaml` | `ms-barriodigital-bff` |

El BFF valida JWT y roles; las APIs de dominio son internas y deben estar
protegidas por la red de despliegue. Los cambios de contrato se revisan junto
con la implementación y sus pruebas.

## Integraciones no activas

RabbitMQ, Kafka, Audit y Notify no forman parte de la arquitectura local activa.
No se publican contratos AsyncAPI operativos para ellos. La futura integración
de notificaciones con AWS SQS/Lambda está propuesta, pero todavía no tiene
contrato ni implementación en este repositorio.

## Estado

Contratos OpenAPI para Requests, Catalog, Crews, Report y BFF. Deben mantenerse
alineados con las rutas, roles, payloads y respuestas del código.
