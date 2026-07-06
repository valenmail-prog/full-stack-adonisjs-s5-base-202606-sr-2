# Parte A — Revisión de mi backlog de historias de usuario

> Revisión del backlog de FlowSync generado en el ejercicio pre-S4, leído con la
> perspectiva de hoy (tras el directo de S4 y el contenido de S5).
> Entregable de referencia: `Modulo4/…/entregables/sesion-04/` (prompt + output + poke-holes).

## Paso 2 — Contraste con lo que sé ahora

### 1. ¿Siguen teniendo sentido? ¿Alcance ceñido al MVP?

Sí. El backlog fue disciplinado con el alcance: respeta explícitamente los non-goals
(equipos, calendarios no-Google, push/email, app nativa, etiquetas/subtareas) y deja
fuera la sincronización inversa Google→FlowSync por no estar comprometida en el PRD.
**No se coló ninguna feature inventada fuera de scope.**

Único desliz: en **US-5.4**, el criterio *"queda registrada en logs"* es un requisito
**no funcional (observabilidad) disfrazado de criterio de aceptación** — y mi propio
prompt prohibía meter RNF como historias.

### 2. ¿Criterios de aceptación incompletos o poco verificables?

Tras ver en S5 specs reales con códigos de error concretos, varios AC se quedaron vagos:

- **US-1.1 / US-1.2**: "mensaje de error comprensible" → no verificable. La spec de S5
  lo concretó a `422` / `400`.
- **US-3.2**: "las más relevantes para hoy aparecen primero" `(asumido)` → sigue siendo
  no testeable tal cual.
- Lo que ya cazó poke-holes: **hashing de contraseña** y **normalización de email** no
  están como AC, pese a ser críticos.

### 3. ¿Historias que cambiaron de naturaleza?

**US-1.2 (login) ganó un efecto colateral** que no estaba en el backlog. La spec/código
de S5 hacen que el login **actualice `last_seen_at`**, y ese campo es la **dependencia**
que alimentaría una futura feature de "usuarios activos". La historia pasó de "entro y
accedo" a "entro, accedo **y dejo huella de actividad**".

### 4. ¿Historias nuevas que ahora deberían estar?

El backend de S5 implementa un **directorio de usuarios** (`GET /users`, `GET /users/:id`)
y la spec promete `GET /users/active` — **nada de eso estaba en mi backlog**. Y no es
inocuo: **choca con el PRD**, que exige uso individual y que "los datos de un usuario
nunca sean visibles para otro". Conclusión: o falta una épica de administración/directorio
que lo justifique, o esas capabilities son *scope creep* que contradice el PRD.

También deberían aparecer explícitos: hashing seguro y normalización de email como AC.

### 5. Contraste con el backlog del mentor en Linear

> *(Pendiente de completar por mí: comparar con el tablero de Linear del directo de S4.)*

Punto de comparación: ¿ordené por **épicas naturales del PRD** o por **valor/riesgo**?
El PRD marca la sincronización con Google Calendar como el **mayor riesgo técnico** del
MVP. Si el mentor la priorizó arriba por riesgo y yo la dejé al final por seguir el orden
del PRD, ahí está la diferencia de criterio (y el "quién acertó y por qué").

## Paso 3 — Ajustes que haría hoy

```
Ajuste: Añadir hashing seguro (scrypt/bcrypt) y normalización de email como AC
        explícitos y verificables en US-1.1 y US-1.2.
Motivo: Poke-holes y la spec real de S5 (password 8-180, normalizeEmail, 422)
        demostraron que dejarlos implícitos hace que la IA no los implemente.

Ajuste: Reescribir los AC vagos ("mensaje comprensible", "relevantes para hoy")
        como resultados concretos y testeables (código de error / criterio de orden).
Motivo: En S5 vi que un AC no verificable no puede convertirse en spec ni en test;
        la spec de authentication era rigurosa justo porque sus AC eran concretos.

Ajuste: Decidir el estatus del "directorio de usuarios" (list / by-id / active) que
        aparece en el backend de S5 pero no en mi backlog, y reflejar el efecto
        colateral "login actualiza last_seen_at".
Motivo: Es una capability implementada que no planifiqué y que además choca con el
        PRD (uso individual, datos no visibles entre usuarios); un plan vivo debe
        capturar esa divergencia, no ignorarla.

Ajuste: Sacar la observabilidad/logs (AC de logs en US-5.4) de las historias de usuario
        y tratarla como RNF o tarea técnica aparte.
Motivo: Mi propio prompt prohibía meter RNF como historias; se me coló uno.
```

> Estos ajustes quedan **identificados, no aplicados**: evidencia de que un plan es un
> documento vivo, no un compromiso rígido.
