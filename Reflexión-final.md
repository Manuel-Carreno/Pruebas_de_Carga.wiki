¿Qué métrica fue más sensible y por qué?
- La latencia p95 fue la metrica más cambiante ya que paso de 3.1ms en baseline a 33.2ms en load y 40.8ms en stress, un incremento bastante alto, al pasar de 20 a 600 VUs.

¿Cuál fue el principal cuello de botella y cómo lo mitigaste?
- El principal cuello de botella que encontramos fue como se almacenaban los datos (base de datos en memoria), ya que bajo carga de 200 VUs el throughput cayó de 11.048 a 8.175 req/s, ademas de que al aumentar a 600 VUs aparecieron algunos errores HTTP. Esto no fue mitigado, ya que para el contexto de este taller se queria ver como reaccionaba el sistema bajo presión, aunque una mejora que se podria realizar es cambiarlo por una base de datos estble

¿Qué cambiarías del diseño para mejorar el rendimiento?
1. Reemplazar la base de datos en memoria por una estable como postgres
2. Ampliar el dataset, para que las metricas y resultados sean mejores
3. Tener un endpoint que limpie la base de datos para cada prueba sin tener que bajar el servicio y volver a iniciarlo.
