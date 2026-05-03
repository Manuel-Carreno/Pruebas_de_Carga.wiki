# Plan de Pruebas

## SLA vs SLO
Los SLOs son los objetivos internos que el equipo se propone cumplir. 
Los SLAs son los compromisos formales con el cliente. En este taller 
se trabajó con SLOs ya que es un ambiente de desarrollo sin contrato formal.

| Métrica | SLO |
|---|---|
| p95 latencia | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Tasa de error HTTP | < 1% |
| Throughput | ≥ 100 req/s |

## Escenarios 
| Escenario | VUs | Duración | Objetivo |
|---|---|---|---|
| Baseline | 20 | 5 min | Comportamiento de referencia |
| Load | 200 | 14 min | Carga sostenida |
| Stress | 600 | 10 min | Punto de quiebre |

## Ambiente
- Java: 17.0.13
- Spring Boot: 2.7.18
- Herramienta: k6 v1.7.1
- Base de datos: En memoria (lo que quiere decir que al iniciar el servicio se crea y al terminarlo finaliza)
- Ejecución: local

## Dataset
Se usaron dos versiones del dataset durante el taller:
- **persons.csv** (5 personas): dataset original — generó alta tasa de DUPLICATED
- **persons1.csv** (200 personas): dataset ampliado — resultados más representativos

## Riesgos
- H2 en memoria no representa un ambiente productivo real
- Dataset pequeño distorsiona la métrica register_failed
- Ejecución local comparte recursos con el SO y otras apps
- Sin reinicio de app entre corridas, los datos persisten y aumentan los DUPLICATED