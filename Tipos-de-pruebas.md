# Tipos de Pruebas de Rendimiento

### Baseline
Se lanzan 20 usuarios virtuales durante 5 minutos y se 
observa cómo responde el sistema sin presión. Sirve como referencia para comparar 
todos los demás escenarios.

| Parámetro | Valor |
|---|---|
| VUs | 20 |
| Duración | 5 min |
| Propósito | Referencia de comportamiento normal |

### Load
Lo que hicimos fue simular un uso diario como cualquier dia, así que 
subimos a 200 usuarios para realizar esta prueba.

| Parámetro | Valor |
|---|---|
| VUs máximos | 200 |
| Duración total | 14 min |

### Stress 
Se lleva el sistema más allá de su capacidad esperada para encontrar 
dónde empieza a fallar.

| Parámetro | Valor |
|---|---|
| VUs máximos | 600 |
| Duración total | 10 min |

