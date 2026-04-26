# Prompts MJTR — U8 ejercicio bases de datos

## Objetivo

Extender el modelo Prisma del proyecto AI4Devs-db para cubrir el flujo LTI (empresa, empleados, posiciones, flujos y pasos de entrevista, candidaturas e entrevistas) a partir del ERD en Mermaid del enunciado, con índices, restricciones de integridad y migración SQL reproducible.

## Prompt 1 — Análisis y plan

```
Tengo este ERD en mermaid para un ATS/ LT: Company, Employee, Position, InterviewFlow, InterviewStep, InterviewType, Candidate, Application, Interview con las relaciones del enunciado U8.

El repo ya tiene modelos Candidate, Education, WorkExperience y Resume en schema.prisma.

1) Traduce el ERD a tablas PostgreSQL normalizadas.
2) Define claves foráneas, ON DELETE apropiado (CASCADE donde sea hijo fuerte, RESTRICT donde haya riesgo de borrado accidental de catálogos o pasos referenciados).
3) Propón índices para: búsqueda por empresa, listado de posiciones activas, candidaturas por posición y por candidato, email único de empleado, posiciones que comparten un mismo flujo de entrevista (N:1 InterviewFlow → Position), orden de pasos dentro de un flujo, y evitar duplicar candidatura misma persona + misma posición.

Responde en español y sin escribir aún el schema Prisma completo.
```

## Prompt 2 — Implementación Prisma

```
Implementa en Prisma 5 (PostgreSQL) el modelo acordado: añade Company, Employee, InterviewFlow, InterviewType, InterviewStep, Position, Application, Interview; enlaza Candidate con Application.

Convenciones: camelCase en Prisma, varchar/text/decimals según el ERD, fechas DATE donde el enunciado pide date.

Incluye:
- @@unique en Application para (positionId, candidateId)
- @@unique en InterviewStep para (interviewFlowId, orderIndex)
- interviewFlowId en Position sin @unique: varias posiciones pueden usar el mismo InterviewFlow (N:1), con índice en interviewFlowId
- índices compuestos y simples útiles para consultas típicas del ATS

Añade onDelete en todas las relaciones. Mantén Education, WorkExperience y Resume con índice en candidateId y CASCADE desde Candidate.

Devuelve solo el schema.prisma completo.
```

## Prompt 3 — Migración

```
Con el schema final, genera la migración SQL que Prisma emitiría para una base vacía (o indica el comando prisma migrate diff --from-empty --to-schema-datamodel) y comprueba que el orden de CREATE TABLE respeta las FKs.

Si ya existiera solo el esquema de candidatos en producción, ¿qué enfoque usarías (baseline + migración incremental) y por qué? Breve.
```
