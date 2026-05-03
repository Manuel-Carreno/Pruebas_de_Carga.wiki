# Resultados

## Comparación de los 3 escenarios

| Métrica | Baseline (20 VUs) | Load (200 VUs) | Stress (600 VUs) | SLO | ¿Cumple? |
|---|---|---|---|---|---|
| p95 latencia | 3.1 ms | 33.2 ms | 40.8 ms | ≤ 300 ms | ✅ |
| p90 latencia | 2.4 ms | 19.4 ms | 32.2 ms | — | ✅ |
| Latencia máxima | 406 ms | 8.936 ms | 4.857 ms | — | — |
| Throughput | 11.048 req/s | 8.175 req/s | 11.324 req/s | ≥ 100 req/s | ✅ |
| http_req_failed | 0% | 0.026% | 0.10% | < 1% | ✅ |
| register_failed | 2.7% | 4.5% | 2.0% | < 1% | ❌ |
| Errores HTTP reales | 0 | 1.839 | 7.190 | — | ⚠️ |
| Iteraciones totales | 3.3M | 6.9M | 6.8M | — | — |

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

## Nota sobre el dataset original
Los resultados de `results-csv-base` (5 personas) muestran latencias 
irrealmente bajas porque la app retornaba DUPLICATED muy rápido sin 
ejecutar lógica completa. Por eso se creó `persons1.csv` con 200 personas 
para obtener resultados más representativos.