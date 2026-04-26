# Registro de prompts MJTR — U8 BD

Los prompts detallados de partida están en `prompts-iniciales.md`. Aquí se resume la sesión de trabajo con la IA:

1. Análisis del ERD y del `schema.prisma` existente (candidatos y tablas satélite).
2. Diseño de entidades nuevas, cardinalidades (N:1 InterviewFlow → Position: varias posiciones comparten un flujo), reglas de negocio (una candidatura por par posición–candidato).
3. Implementación en `backend/prisma/schema.prisma` y generación/validación del SQL con `prisma migrate diff` / migración versionada en `backend/prisma/migrations/`.
