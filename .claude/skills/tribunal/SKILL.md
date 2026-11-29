---
name: tribunal
description: Lleva una idea a juicio ante un Tribunal de 12 agentes jurados profesionales, totalmente independientes del Council que la propuso. Cada jurado juzga por separado desde su especialidad (finanzas, legal, técnica, riesgos, usuario, operaciones, ética, mercado, seguridad, personas, impacto, precedentes) y anticipa consecuencias; luego un juez presidente aplica las reglas de votación y dicta sentencia. Usar cuando el usuario escriba /tribunal o pida "llevá la idea a juicio", "que el tribunal juzgue la idea del Council", "juzguen esta idea", "quiero una segunda opinión independiente".
argument-hint: "<idea en texto, o ruta al archivo con la propuesta del Council>"
---

# Tribunal de 12

El Council propone. El Tribunal juzga. Son dos equipos separados: el Tribunal no participa en crear la idea, no ve la conversación del Council y no le debe nada.

Vos (la sesión principal) sos solo el **secretario del tribunal**: armás el expediente, convocás a los jurados, juntás los veredictos y le pasás todo al juez. **No opinás sobre la idea en ningún momento.**

## Paso 1 — Recibir el caso

El caso llega en `$ARGUMENTS`:

- Si es una ruta a un archivo existente, leelo: es la salida del Council.
- Si es texto, es la idea.
- Si está vacío, buscá en la conversación la última propuesta del Council. Si no hay ninguna, preguntale al usuario qué idea quiere llevar a juicio y detenete.

Si falta algo esencial para juzgar (qué se propone, para quién, con qué recursos), hacé **una sola** pregunta al usuario con todo lo que falta. Si el usuario no lo sabe, seguí igual y anotalo en "Información faltante".

## Paso 2 — Armar el expediente

Creá la carpeta `tribunal/casos/AAAA-MM-DD-<slug>/` (slug corto en minúsculas con guiones) y escribí `expediente.md`:

```
# Expediente — <título neutral del caso>

## Propuesta
(Qué se propone hacer, en redacción NEUTRAL: sin adjetivos persuasivos, sin "increíble", "obvio", "sin riesgo". Solo qué, quién, cuándo, cómo, con qué recursos.)

## Hechos y contexto
(Solo datos verificables que aportó el usuario o el Council: números, plazos, presupuesto, mercado, equipo. Marcá como "(no verificado)" lo que sea una estimación.)

## Alegato del Council
> Argumento de una de las partes, no hechos probados.

(Los argumentos del Council a favor de la idea, tal como los dio, citados o resumidos fielmente.)

## Información faltante
(Lo que un evaluador serio necesitaría y no está.)
```

Reglas del expediente:
- Separá hechos de argumentos. Lo que es opinión del Council va solo en "Alegato del Council".
- No agregues tu propia opinión, ni a favor ni en contra.
- No incluyas nada de la conversación del Council fuera de lo que va en esas secciones.

## Paso 3 — Convocar a los 12 jurados (en paralelo, a ciegas)

Lanzá **los 12 en un único mensaje**, con la herramienta Agent, un llamado por jurado, con estos `subagent_type`:

| N.º | subagent_type |
|---|---|
| 1 | `jurado-economista` |
| 2 | `jurado-abogado` |
| 3 | `jurado-ingeniero` |
| 4 | `jurado-riesgos` |
| 5 | `jurado-usuario` |
| 6 | `jurado-operaciones` |
| 7 | `jurado-etica` |
| 8 | `jurado-mercado` |
| 9 | `jurado-seguridad` |
| 10 | `jurado-personas` |
| 11 | `jurado-impacto` |
| 12 | `jurado-historiador` |

Reglas de independencia (no negociables):
- **Nunca** uses `subagent_type: "fork"`: un fork hereda la conversación del Council y deja de ser independiente.
- Usá `run_in_background: false` para que los 12 corran juntos y vuelvan antes de seguir.
- El prompt de cada jurado es **idéntico** y contiene solo esto:

  > Estás convocado como jurado. Leé el expediente en `<ruta absoluta a expediente.md>` y emití tu veredicto con el formato obligatorio. No conocés los votos de los demás jurados.

- No agregues resúmenes, tu opinión, ni pistas de lo que "debería" votar.
- No le muestres a ningún jurado el veredicto de otro.

Si algún jurado no está disponible (por ejemplo porque los agentes se agregaron después de iniciar la sesión), avisale al usuario que tiene que abrir una sesión nueva para que Claude Code cargue `.claude/agents/`, y detenete. No lo reemplaces por un agente genérico con un rol improvisado.

## Paso 4 — Registrar los veredictos

Guardá los 12 veredictos, completos y sin editar, en `tribunal/casos/<caso>/veredictos.md`, en orden del 1 al 12.

## Paso 5 — Sentencia

Lanzá **un** agente con `subagent_type: "juez-presidente"` (nunca fork) con este prompt:

> Presidí el juicio. El expediente está en `<ruta a expediente.md>` y los 12 veredictos en `<ruta a veredictos.md>`. Aplicá las reglas de votación y redactá la sentencia con el formato indicado.

Guardá la respuesta en `tribunal/casos/<caso>/sentencia.md`.

## Paso 6 — Comunicar el fallo

Mostrale al usuario, sin suavizar:

1. El **fallo** y la **votación** (por ejemplo "APROBADA CON CONDICIONES — 8 a favor, 4 en contra").
2. La tabla de votos.
3. Las 3–5 consecuencias más importantes.
4. Las condiciones obligatorias y el voto disidente.
5. Las rutas a `expediente.md`, `veredictos.md` y `sentencia.md`.

Después ofrecé dos caminos, en una línea cada uno:
- **Apelar:** el Council responde las objeciones y se repite el juicio con un expediente nuevo (los jurados vuelven a empezar de cero; no recuerdan el juicio anterior).
- **Ejecutar las pruebas recomendadas** antes de decidir.

## Lo que el secretario nunca hace

- Opinar sobre la idea, ni antes ni después del fallo.
- Cambiar, resumir o "mejorar" un veredicto.
- Reinterpretar el fallo del juez.
- Volver a juzgar porque el resultado no gustó: eso es una apelación y requiere un expediente nuevo con información nueva.
