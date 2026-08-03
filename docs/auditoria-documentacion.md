# Auditoría de documentación — FlowSync starter kit
> Fecha: 2026-08-02 · Auditora: Bianca Menacho · Repo: `biancamenacho94/full-stack-adonisjs-s5-base-202607-seniors`

---

## Tabla de auditoría

| # | Tipo de documentación | Estado | Observación | Ubicación |
|---|---|---|---|---|
| 1 | README de proyecto | **Parcial** | Cubre el flujo de arranque básico (install → .env → generate:key → migrations → dev) para ambas apps. Hay un typo (`nrm run dev` en lugar de `npm run dev`) y no menciona que hay que crear `backend/tmp/` manualmente para SQLite — algo que bloquea el primer arranque sin contexto previo. | `README.md` (raíz) |
| 2 | Descripción de la arquitectura general | **Parcial** | `CLAUDE.md` tiene tabla de stack y estructura del monorepo. `docs/README.md` avisa de que "ADRs y diagramas se añaden en sesiones posteriores". No hay diagrama C4 ni documento que explique cómo se relacionan backend, frontend y DB. | `CLAUDE.md`, `docs/README.md` |
| 3 | Documentación de API / endpoints | **Parcial** | Los specs de OpenSpec (`openspec/specs/authentication/spec.md` y `openspec/specs/users/spec.md`) documentan bien los endpoints con escenarios WHEN/THEN y códigos de respuesta exactos. El README tiene tabla de endpoints como referencia rápida. Lo que falta: no hay documento OpenAPI/Swagger estándar — alguien que quiera integrar desde fuera necesita leer los specs en formato propietario o el código. | `openspec/specs/*/spec.md`, `README.md` |
| 4 | Docstrings y comentarios en código (TSDoc/JSDoc) | **Parcial** | Los controllers tienen comentarios JSDoc mínimos (una línea con la ruta y el verbo). No hay tipado de parámetros ni de respuesta documentado inline. El `users_controller.ts` tiene un bloque de "NOTA PARA EL FORMADOR" que mezcla metadatos pedagógicos con código de producción — útil para el máster, raro en un repo real. | `backend/app/controllers/*.ts` |
| 5 | Decisiones técnicas registradas (ADRs) | **Inexistente** | No hay ningún ADR. `docs/README.md` dice explícitamente "ADRs se añaden en sesiones posteriores". No está documentado por qué SQLite sobre PostgreSQL, por qué access tokens sobre JWT/sesiones, por qué VineJS, ni por qué Lucid sobre Prisma. | — |
| 6 | Guía operacional (deploy, runbooks, troubleshooting) | **Inexistente** | No hay nada. El README cubre solo el entorno de desarrollo. Sin instrucciones de producción, variables de entorno necesarias para prod, proceso de migraciones en CI/CD, ni troubleshooting de los problemas más frecuentes (el de `tmp/` es el primero que aparece). | — |
| 7 | Convenciones de código del proyecto | **Completa** | `CLAUDE.md` documenta de forma concisa y accionable las convenciones del backend: lógica en controllers, VineJS para validación, UserTransformer para serialización, subpath imports, prefijo `/api/v1`, middleware.auth() para rutas protegidas. `openspec/config.yaml` añade contexto de convenciones para el copiloto. | `CLAUDE.md`, `openspec/config.yaml` |
| 8 | OpenSpec y trazabilidad con el código | **Parcial** | Hay una divergencia activa e intencional: `openspec/specs/users/spec.md` define `GET /api/v1/users/active` como Requirement con escenarios completos, pero el endpoint **no existe en `routes.ts` ni en `users_controller.ts`** (hay una nota de que se implementa en vivo en S3). La spec está adelantada al código — lo cual es el patrón SDD correcto, pero crea una divergencia observable que alguien nuevo al repo interpretaría como un bug o una regresión. | `openspec/specs/users/spec.md` vs `backend/start/routes.ts` + `backend/app/controllers/users_controller.ts` |

---

## Top 3 carencias que más duelen

1. **Sin ADRs: las decisiones técnicas son conocimiento tribal.** No hay registro de por qué se eligió SQLite, access tokens, VineJS ni ninguna otra decisión de stack. Si alguien nuevo llega al proyecto —o si la IA copiloto necesita razonar sobre por qué no cambiar a JWT— no hay artefacto consultable. Las decisiones solo viven en la cabeza de quien las tomó.

2. **Sin guía operacional: el proyecto no es desplegable desde cero sin ayuda.** El README permite arrancar en desarrollo, pero no hay nada sobre cómo desplegar, qué variables de entorno adicionales son necesarias en producción, ni cómo se ejecutan las migraciones en CI/CD. El typo `nrm run dev` y la ausencia del paso `mkdir tmp/` ya bloquean el primer arranque desde cero — señal de que el README no se ha probado "fresh".

3. **Sin OpenAPI: la API no tiene contrato estándar consumible por herramientas.** Los specs de OpenSpec son buenos como documentación legible, pero no son machine-readable. Un equipo frontend, un cliente externo o una herramienta de testing automatizado no puede generar un cliente a partir de ellos. La brecha entre "spec en Markdown" y "contrato validable" es el hueco más crítico para escalar el proyecto.

---

## Top 3 cosas que ya están bien

1. **CLAUDE.md como memoria de proyecto: funciona.** Las convenciones del backend están escritas de forma accionable y específica (no "usa buenas prácticas" sino "usa `UserTransformer`, nunca el modelo crudo"). Es el tipo de documento que ahorra horas de onboarding y reduce las preguntas al copiloto de IA al mínimo.

2. **Los specs de OpenSpec son concretos y verificables.** Los escenarios en `openspec/specs/authentication/spec.md` incluyen códigos de respuesta exactos (`422`, `400`, `401`), los campos afectados y el comportamiento esperado. No son ACs vagos — son la base real para tests de integración. El patrón está bien establecido y solo hace falta replicarlo hacia las features de tareas y calendario.

3. **La divergencia spec-código en `/users/active` es intencional y visible.** El endpoint está especificado pero no implementado, y hay una nota en el controller que explica por qué. Es el patrón SDD correcto: spec primero, código después. El hecho de que la divergencia sea trazable (la nota en el controller apunta a la causa) la hace manejable, no peligrosa.

---

## Paso 7 — Exploración rápida de tres formatos

**C4 model**: muestra a quién le importa el sistema y cómo sus componentes se relacionan en capas de zoom progresivo (contexto → contenedores → componentes → código). Lo que aporta que unas notas en Markdown no aportan: **obliga a nombrar los límites** — quién llama a quién, dónde está la frontera entre el frontend y la API, y qué depende de qué externo (Google Calendar). Una nota suelta puede omitir esas fronteras; un C4 las hace imposibles de ignorar.

**ADR**: captura el contexto, las alternativas consideradas, la decisión tomada y sus consecuencias, en un formato fijo con fecha y autor. Lo que aporta: **hace la decisión reversible en el tiempo** — no solo "usamos SQLite" sino "elegimos SQLite sobre PostgreSQL porque el MVP no necesita concurrencia de escritura y queríamos zero-config; revisar si llega a 100k usuarios". Una nota suelta pierde el "por qué" y las condiciones de salida.

**OpenAPI (Stripe, GitHub)**: es un contrato en YAML/JSON que describe cada endpoint, sus parámetros, esquemas de request/response y códigos de error. Lo que aporta que Markdown no aporta: **es ejecutable** — permite generar SDKs de cliente, documentación interactiva (Swagger UI, Scalar), y validación automática de requests. Una tabla de endpoints en Markdown explica; una spec OpenAPI **valida**.
