El sistema demostró ser más robusto de lo esperado bajo carga. La latencia p95 nunca superó los 41ms incluso con 600 VUs concurrentes, manteniéndose muy por debajo del SLO de 300ms en todos los escenarios. Los errores HTTP se mantuvieron por debajo del 1% en baseline, load y stress.
Los principales hallazgos no fueron de rendimiento puro sino de lógica de negocio y concurrencia:

- El campo id declarado como int en PersonDTO no soporta cédulas colombianas de 10 dígitos, ya que se salen del rango y esto causa errores 400 cuando se usan datos reales (PERF-01).
- Bajo alta concurrencia (200-600 VUs), dos hilos pueden pasar simultáneamente e intentar insertar el mismo ID, causando una excepción de clave primaria en lugar de retornar DUPLICATED (PERF-02).
- La base de datos en memoria persiste entre ejecuciones del mismo proceso, agotando los IDs disponibles y haciendo que register_failed llegue al 100% en corridas largas (PERF-03).

El throughput sostenido de aprox 15.000 req/s bajo stress indica que el cuello de botella no está en la capacidad de procesamiento sino en la lógica de validación de duplicados.