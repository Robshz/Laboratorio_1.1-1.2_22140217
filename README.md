# Laboratorios de Alta Disponibilidad y Resiliencia

Este repositorio contiene la resolucion de los laboratorios practicos correspondientes a la arquitectura de alta disponibilidad. Se enfocan en la implementacion de patrones de tolerancia a fallos sobre un servicio base construido con Quarkus.

## Tecnologias Utilizadas

- Java OpenJDK 25 (Temurin)
- Apache Maven 3.9.9
- Quarkus 3.38.0
- MicroProfile Fault Tolerance (SmallRye)
- PowerShell (para scripts de automatizacion y pruebas de estres)

## Estructura del Repositorio

- `catalog-service/`: Directorio principal del codigo fuente de la aplicacion.
- `test-availability.ps1`: Script para realizar 200 solicitudes concurrentes y medir la disponibilidad.
- `analyze-resilience.ps1`: Script que compara los resultados de las pruebas antes y despues de aplicar resiliencia.
- `availability-baseline.txt`: Archivo con los resultados crudos del Laboratorio 1.1 (linea base).
- `resilience-sample.txt`: Archivo con los resultados crudos del Laboratorio 1.2 (con patrones aplicados).

## Laboratorio 1.1: Linea Base de Disponibilidad

**Objetivo:** Medir el comportamiento del servicio `catalog-service` sin patrones de resiliencia ante fallas simuladas de base de datos y latencia alta.

**Resultados Obtenidos:**
- Total de solicitudes: 200
- Respuestas exitosas (HTTP 200): 143 (~71.5%)
- Errores de servidor (HTTP 500): 57 (~28.5%)
- Disponibilidad observada: 71.5%

**Conclusion:** El servicio carece de mecanismos de proteccion. Las fallas de la base de datos se propagan directamente al cliente como errores HTTP 500, y las latencias de 3000ms bloquean las solicitudes, afectando la experiencia del usuario.

## Laboratorio 1.2: Implementacion de Resiliencia

**Objetivo:** Aplicar patrones de tolerancia a fallos para garantizar la disponibilidad del servicio.

**Patrones Implementados:**
- `@Timeout(800)`: Cancela solicitudes que excedan los 800ms.
- `@Retry(maxRetries = 2, delay = 150)`: Reintenta la operacion en caso de fallos transitorios.
- `@CircuitBreaker(...)`: Abre el circuito ante un 70% de fallas para proteger el backend.
- `@Fallback(...)`: Devuelve datos en cache (`DEGRADED_CACHE`) si todos los intentos fallan.

**Resultados Obtenidos:**
- Total de solicitudes: 200
- Respuestas exitosas con datos frescos (SUCCESS): 40 (~20%)
- Respuestas degradadas desde cache (DEGRADED_CACHE): 160 (~80%)
- Errores de servidor (HTTP 500): 0
- Disponibilidad observada: 100%

**Conclusion:** La implementacion de patrones de resiliencia elevo la disponibilidad del sistema al 100%. Los errores HTTP 500 fueron eliminados por completo y la latencia maxima se redujo gracias al timeout. El servicio ahora prioriza la disponibilidad sobre la consistencia, entregando respuestas utiles a los clientes incluso cuando el backend principal falla.
