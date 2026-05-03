### VUs vs RPS

Hay dos formas de expresar la carga en una prueba de rendimiento:

| Concepto | Descripción | Ejemplo |
|---|---|---|
| **VUs (Virtual Users)** | Usuarios concurrentes activos al mismo tiempo | 200 VUs enviando requests en paralelo |
| **RPS (Requests per Second)** | Requests por segundo que llegan al sistema | 1000 req/s sin importar cuántos usuarios los generan |

En este taller se usó el modelo de **VUs** porque k6 trabaja nativamente con usuarios virtuales.

### Open vs Closed model

| Modelo | Comportamiento | Cuándo usarlo |
|---|---|---|
| **Closed model** | VUs fijos. Cuando uno termina, inmediatamente empieza otra iteración | Sistemas con usuarios limitados (ej: app empresarial con 200 empleados) |
| **Open model** | Los usuarios llegan a una tasa constante sin importar cuántos estén activos | Sistemas públicos (ej: e-commerce, APIs abiertas) |
