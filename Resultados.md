## Comparación de los 3 escenarios

Resultados para el register_person_k6
| Métrica               | Baseline (20 VUs) | Load (200 VUs) | Stress (600 VUs) | SLO        |
|-----------------------|------------------|----------------|------------------|------------|
| p95 latencia          | 3.1 ms           | 33.2 ms        | 40.8 ms          | ≤ 300 ms   |
| p90 latencia          | 2.4 ms           | 19.4 ms        | 32.2 ms          | —          |
| Latencia máxima       | 406 ms           | 8.936 ms       | 4.857 ms         | —          |
| Throughput            | 11.048 req/s     | 8.175 req/s    | 11.324 req/s     | ≥ 100 req/s|
| http_req_failed       | 0%               | 0.026%         | 0.10%            | < 1%       |
| register_failed       | 2.7%             | 4.5%           | 2.0%             | < 1%       |
| Errores HTTP reales   | 0                | 1.839          | 7.190            | —          |
| Iteraciones totales   | 3.3M             | 6.9M           | 6.8M             | —          |

## Análisis por escenario

### Baseline
El sistema respondió de forma excelente. p95 de 3.1ms con 0 errores HTTP 
indica que bajo carga normal la app no tiene ningún problema. 
El threshold de register_failed falló por los DUPLICATED del dataset, 
no por una falla real.

### Load
Al subir a 200 VUs la latencia p95 se multiplicó por 10 (de 3ms a 33ms), 
lo cual es esperable. Aparecieron 1.839 errores HTTP, tasa de 0.026% — 
dentro del SLO. El throughput bajó a 8.175 req/s porque los VUs pasaban 
más tiempo esperando respuesta (closed model).

### Stress
Sorprendentemente el sistema aguantó 600 VUs mejor de lo esperado. 
La latencia p95 subió apenas 7ms respecto al load (de 33ms a 40ms). 
Los errores HTTP subieron a 7.190 (0.10%), aún dentro del SLO de 1%.


## Métricas de rendimiento
Resultados para el register_voter_k6

| Métrica          | Baseline (50 VUs) | Load (200 VUs) | Stress (600 VUs) |
|------------------|------------------|----------------|------------------|
| p95 latencia     | 7.06 ms          | ~27 ms         | 27.08 ms         |
| http_req_failed  | 0%               | 0%             | 0%               |
| register_failed  | 100%             | 100%           | 100%             |
| Throughput       | ~15.8k req/s     | ~11k req/s     | ~16.3k req/s     |

Aunque no hay errores HTTP, el `register_failed` muestra que hay fallos del 100%, lo que se puede deber a la base de datos que persiste entre 
ejecuciones y los IDs se repiten, por eso en vez de traer un VALID nos da un DUPLICATED


## Algunas evidencias
**baseline register_voter_k6**
<img width="882" height="907" alt="image" src="https://github.com/user-attachments/assets/c65dedbe-1b46-46d9-bf75-c1e6830138d1" />

**stress register_voter_k6**
<img width="1020" height="930" alt="image" src="https://github.com/user-attachments/assets/5d1511a4-3648-49b0-b6d6-2ec14f420fa9" />

Las demas evidencias de rendimiento podran ser encontradas en los .json de cada una de las pruebas.

## Nota sobre el dataset original
Los resultados de `results-csv-base` (5 personas) muestran latencias 
irrealmente bajas porque la app retornaba DUPLICATED muy rápido sin 
ejecutar lógica completa. Por eso se creó `persons1.csv` con 200 personas 
para obtener resultados más representativos.