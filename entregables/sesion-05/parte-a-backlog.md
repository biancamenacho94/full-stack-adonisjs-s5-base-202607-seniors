# Parte A — Revisión del backlog de S4

> Autora: Bianca Menacho · Fecha: 2026-08-02

---

## Pasos 1 y 2 — Contraste con perspectiva post-S4/S5

### 1. ¿Siguen teniendo sentido las historias? ¿El alcance sigue ceñido al MVP?

En general sí. Las 5 épicas mapean exactamente a las 5 subsecciones del PRD (3.1–3.5), y las restricciones del prompt funcionaron: no hay stories de notificaciones, etiquetas, app móvil ni sincronización inversa.

Hay un caso que merece revisión: **Story E6 — Manejo de errores en la sincronización**. Sus tres criterios de aceptación son prácticamente idénticos a los últimos ACs de E2, E3 y E4, que ya cubren "la tarea se guarda aunque falle la sync, se reintenta más tarde". E6 es una story paraguas de resiliencia que la IA generó para agrupar lo transversal, pero en un backlog real duplica ACs ya escritos y añade ruido al board.

**Story A4 — Pantalla de bienvenida**: está en el PRD (sección 3.1), así que es válida en scope. Vista ahora, es la story de menor ROI de la épica de autenticación y debería estar al final del backlog priorizado, no dentro del bloque de auth.

### 2. ¿Hay ACs incompletos o poco verificables?

**Story C2 (ordenación por defecto)** — El AC dice "según el criterio que defina el equipo durante el refinamiento *(asumido)*". Honestamente marcado, pero no es testeable en el estado actual. Esta story no podría entrar a sprint sin un criterio concreto definido.

**Story E4 (completar/borrar → calendario)** — Mismo problema: "se elimina o se marca según la regla que defina el equipo". El PRD también lo delega, lo cual es un problema en el PRD. QA no puede cerrar la story sin esa decisión tomada.

**Story B2 (ver listado), AC de rendimiento** — "la lista carga en menos de 1 segundo para hasta 200 tareas" es verificable pero es un NFR metido como AC de story funcional. Con perspectiva de S5, este tipo de criterio vive mejor en un umbral de DoD o en una tarea de performance testing separada.

### 3. ¿Hay stories que han cambiado de naturaleza?

**Story B5 (cambiar estado) referencia a E4** — El AC dice "ver Story E4". Es una dependencia técnica escrita dentro de un AC: si E4 no está implementada, B5 no puede cerrarse. Esa dependencia debería ser explícita en el tracker (link entre stories), no solo una nota en un AC.

**Story E6** — Ha dejado de tener sentido como story independiente. Su contenido debería disolverse: los ACs de resiliencia van dentro de E2/E3/E4, y la métrica del 5% pertenece a los criterios de éxito del MVP o a una tarea de observabilidad técnica.

### 4. ¿Hay stories nuevas que deberían estar y no aparecieron?

**Spike técnico de Google Calendar** — El PRD lo recomienda explícitamente: *"se recomienda un spike técnico antes de comprometer su decomposición en tareas"*. No aparece en el backlog. El spike es un ítem del board (timeboxed, con salida definida: ADR sobre formato de evento, zona horaria, idempotencia) y debería bloquear E1–E5.

**Expiración/revocación externa del token de Google** — Ninguna story cubre qué ocurre cuando la conexión de Google expira o el usuario revoca permisos desde su cuenta de Google (fuera de FlowSync). En producción ocurre con frecuencia y la experiencia resultante no está definida.

### 5. ¿Qué priorizaste distinto tú vs. el mentor?

El backlog generado es plano — todas las stories tienen el mismo peso implícito dentro de su épica. Un backlog priorizado como el del mentor haría visible que:

- Las stories de **auth (A1–A3) y CRUD básico (B1–B4)** son el núcleo bloqueante.
- Las stories de **Google Calendar (E1–E5) son el mayor riesgo técnico**, no el mayor valor inmediato — deberían ir precedidas de un spike, no directamente a sprint.
- **A4 (onboarding), C3 (estado vacío) y D1 (exportación CSV)** son stories de pulido de bajo riesgo que irían al fondo de la cola del MVP.

Lo que el backlog acertó: scope limpio, `(asumido)` correctamente colocados, stories atómicas sin fusiones. Lo que el mentor probablemente añadió: el spike técnico, dependencias explícitas entre épicas en el board, y distinción visible entre "MVP core" y "MVP nice-to-have".

---

## Paso 3 — Ajustes concretos al backlog

**Ajuste 1: Eliminar Story E6 y distribuir su contenido**
Eliminaría la Story E6 como story independiente. Sus criterios de aceptación duplican los últimos ACs de E2, E3 y E4. La métrica del 5% de fallos pertenece a los criterios de éxito del MVP (sección 6 del PRD), no a un AC de story.
**Motivo:** un backlog limpio no repite compromisos ya escritos en otra story. E6 da apariencia de cobertura pero es ruido que dificulta la estimación.

---

**Ajuste 2: Añadir un spike técnico antes de las stories de Google Calendar**
Añadiría un ítem: *"Spike: Google Calendar API — definir formato de evento, zona horaria, idempotencia ante reconexión"*, timeboxed (máx. 1–2 días), con salida concreta: un ADR que responda los hallazgos del poke-holes (zona horaria, contenido del evento, duplicados al reconectar). Las stories E1–E5 quedarían bloqueadas por este spike.
**Motivo:** el PRD lo recomienda explícitamente. Sin el spike, las stories de sync entran a sprint con decisiones de implementación no tomadas, lo que generará bloqueos durante el desarrollo.

---

**Ajuste 3: Marcar los ACs diferidos como bloqueadores, no solo como `(asumido)`**
Los ACs de C2 ("criterio de ordenación: a definir") y E4 ("eliminar o marcar: a definir") los marcaría con `[DECISIÓN PENDIENTE]` en lugar de solo `(asumido)`, con un bloqueo visible en el board hasta que la decisión esté tomada.
**Motivo:** `(asumido)` indica incertidumbre pero no bloquea la story. Un AC no verificable hace que QA no pueda cerrar la story, y eso se descubre tarde si no está señalizado desde el principio.

---

**Ajuste 4: Mover Story A4 al final de la cola de priorización**
Movería Story A4 (pantalla de bienvenida post-registro) al final del backlog, después de auth, CRUD básico y el spike de Calendar.
**Motivo:** es la story de menor ROI de toda la épica de auth. En un MVP cuyo riesgo principal es la integración con Google Calendar, invertir tiempo en onboarding antes de validar que la sync funciona invierte la prioridad real del proyecto.
