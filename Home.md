# Taller Pruebas de Carga
Integrantes: Carlos Andres Diaz Mendez - Maria Jose Palomino Carreño - Manuel David Carreño Buitrago 

## Descripción del Programa
Es una API REST en Spring Boot que simula el registro de personas en una Registraduría que tiene el endpoint `POST /register` que recibe datos de una persona (id, nombre, edad, genero etc...), valida que no este duplicada y responde con **VALID** o un **200 OK**. Esta diseñado para ver como funciona una API bajo presión.

## Objetivos de rendimiento
| Métrica | Objetivo |
|---|---|
| p95 latencia | ≤ 300 ms |
| p99 latencia | ≤ 800 ms |
| Tasa de error HTTP | < 1% |
| Throughput base| ≥ 100 req/s |