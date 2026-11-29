# Tribunal de 12

El **Council** propone ideas. El **Tribunal** las juzga.

Son 12 agentes jurados de Claude Code, cada uno con una profesión distinta. **Son totalmente independientes del Council**: no ven su conversación, no conocen los votos de los otros jurados y la carga de la prueba la tiene la idea. Así se evita el problema de "Claude dice que sí a todo".

## Cómo se usa

En Claude Code, dentro de este repo:

```
/tribunal Lanzar una membresía mensual de $15 para el curso, con clases en vivo cada semana
```

o pasándole el archivo con la salida del Council:

```
/tribunal ruta/a/propuesta-del-council.md
```

## Qué pasa en el juicio

1. **Expediente.** El secretario (la sesión principal) redacta la idea en lenguaje neutral y separa los hechos de los argumentos del Council, que quedan como "Alegato del Council", el argumento de una de las partes.
2. **Jurado a ciegas.** Los 12 jurados se lanzan en paralelo, cada uno con contexto limpio y el mismo prompt. Ninguno ve lo que votan los demás.
3. **Veredictos.** Cada jurado vota APROBAR, APROBAR CON CONDICIONES o RECHAZAR, con su confianza, las consecuencias a 0–3 meses, 3–12 meses y 1–3 años, lo que el Council no vio y las pruebas que pediría.
4. **Sentencia.** El juez presidente aplica las reglas de votación y redacta el fallo.

## Los 12 jurados

| N.º | Agente | Juzga |
|---|---|---|
| 1 | `jurado-economista` | Costos, retorno, costo de oportunidad |
| 2 | `jurado-abogado` | Legalidad, contratos, responsabilidad |
| 3 | `jurado-ingeniero` | Factibilidad técnica, mantenimiento, escala |
| 4 | `jurado-riesgos` | Qué puede salir mal, reversibilidad, plan B |
| 5 | `jurado-usuario` | Si el cliente realmente lo quiere |
| 6 | `jurado-operaciones` | Quién lo ejecuta, plazos reales, procesos |
| 7 | `jurado-etica` | A quién perjudica, transparencia |
| 8 | `jurado-mercado` | Competencia, diferenciación, timing |
| 9 | `jurado-seguridad` | Datos, privacidad, fraude, abuso |
| 10 | `jurado-personas` | Carga y foco del equipo, cultura |
| 11 | `jurado-impacto` | Reputación, comunidad, efectos a largo plazo |
| 12 | `jurado-historiador` | Precedentes, tasa base de éxito |

## Reglas de votación

Se aplican en orden; la primera que se cumple define el fallo.

| Resultado | Fallo |
|---|---|
| 6 o más jurados dicen que falta información crítica | **JUICIO NULO** |
| 7 o más en contra | **RECHAZADA** |
| 6 a 6 | **DEVUELTA AL COUNCIL** |
| 7 u 8 a favor | **APROBADA CON CONDICIONES** |
| 9 o más a favor | **APROBADA** (con condiciones si 4 o más las piden) |

**Objeción grave:** si 2 jurados la marcan, o 1 con confianza máxima, la idea no puede salir APROBADA a secas.

## Dónde queda cada juicio

```
tribunal/casos/AAAA-MM-DD-<caso>/
├── expediente.md   ← lo que vieron los jurados
├── veredictos.md   ← los 12 votos completos
└── sentencia.md    ← el fallo del juez
```

## Usarlo en otros proyectos

Los archivos están en `.claude/agents/` (13 agentes) y `.claude/skills/tribunal/`. Para tenerlo en todos tus proyectos, copialos a tu carpeta personal:

```bash
cp .claude/agents/jurado-*.md .claude/agents/juez-presidente.md ~/.claude/agents/
cp -r .claude/skills/tribunal ~/.claude/skills/
```

Claude Code carga agentes y skills al iniciar la sesión: después de copiarlos, abrí una sesión nueva.

## Costo

Cada juicio lanza 13 agentes (12 jurados y el juez). Es más caro que una sola respuesta, así que conviene usarlo para decisiones que valen la pena.
