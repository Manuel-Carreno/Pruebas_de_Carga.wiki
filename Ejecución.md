# Ejecución

## Prerequisitos
- Java 
- Maven 
- k6 (instalado con Chocolatey: `choco install k6`)

## Levantar la app
```bash
cd registraduria
mvn -DskipTests spring-boot:run
```
Esperar hasta ver: `Started RegistryApplication in n seconds`

Verificar que responde:
```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","id":99999,"age":25,"gender":"MALE","alive":true}'
```
Debe responder `VALID`.

## Comandos de ejecución

Siempre desde la raíz del repositorio. Reiniciar el Spring Boot entre cada corrida.

### Baseline (cabe aclarar que este comando es para **persons1.csv** usandolo para realizar las pruebas finales)
```bash
k6 run perf/scripts/register_person_k6.js \
  -o json=perf/results/baseline.json \
  --env SCENARIO=baseline \
  --env DATA_FILE="C:/Taller/TYVS-Taller_Pruebas_de_carga/perf/data/persons1.csv"
```

### Load
```bash
k6 run perf/scripts/register_person_k6.js \
  -o json=perf/results/load.json \
  --env SCENARIO=load \
  --env DATA_FILE="C:/Taller/TYVS-Taller_Pruebas_de_carga/perf/data/persons1.csv"
```

### Stress
```bash
k6 run perf/scripts/register_person_k6.js \
  -o json=perf/results/stress.json \
  --env SCENARIO=stress \
  --env DATA_FILE="C:/Taller/TYVS-Taller_Pruebas_de_carga/perf/data/persons1.csv"
```

## Artefactos generados
Cada corrida genera dos archivos en `perf/results/`:
- `baseline.json` / `load.json` / `stress.json` — datos crudos de k6 (pesados, no se suben a Git)
- `summary-baseline.json` / `summary-load.json` / `summary-stress.json` — resumen con métricas (estos sí se versionan)

## Pipeline CI
El pipeline está definido en `perf/ci/github-actions.yml` y se activa 
en pull requests a main/master. Instala k6 en Ubuntu y corre el escenario 
baseline contra la URL configurada en el secret `PERF_BASE_URL`