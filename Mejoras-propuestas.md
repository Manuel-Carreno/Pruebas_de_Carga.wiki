Algunas de las mejoras propuestas que hemos pensado son:

1. **Reemplazar H2 por alguna base de datos estable** para representar mejor un ambiente productivo real.

2. **Ampliar el dataset** ya que con 200 personas y 
millones de iteraciones los duplicados distorsionan register_failed en todos los escenarios.

3. **Agregar endpoint de reset para la base de datos**, asi de esta manera podemos limpiar datos entre corridas sin necesidad 
de reiniciar el servidor, reduciendo los errores en la ejecucion

4. **Corregir el tipo de dato del campo id** de int a long en PersonDTO, para soportar 
cédulas de 10 dígitos sin errores de rango (PERF-01).

5. **Agregar manejo de transacciones** en el registro para evitar la condición de carrera 
bajo alta concurrencia que causa HTTP 500 (PERF-02)