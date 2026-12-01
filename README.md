# orquestador

Plugin de Claude Code para ejecutar planes gastando menos tokens sin bajar la calidad del código.

- **explore-haiku** (Haiku, solo lectura) recorre el proyecto y devuelve rutas, convenciones y el código que ya existe para reutilizar.
- **escritor** (Sonnet) implementa pasos concretos a partir de un brief corto.
- **La sesión principal** decide, revisa el diff, elimina duplicados y verifica.

Un hook carga la skill automáticamente cada vez que apruebas un plan en plan mode, así no tienes que pedirlo en cada conversación.

## Beneficios

- **Menos gasto en el modelo caro.** Leer el proyecto es lo que más tokens consume. Aquí lo hace Haiku, el modelo más barato, y el modelo principal recibe solo un resumen con rutas y líneas.
- **Contexto principal más limpio.** Las lecturas quedan en el contexto del subagente, no en tu conversación. La sesión tarda más en llenarse y compactarse, y el modelo principal conserva mejor el hilo.
- **Sin código duplicado.** explore-haiku busca primero lo que ya existe (helpers, componentes, tipos, estilos), el escritor busca antes de crear algo nuevo, y la sesión principal revisa el diff buscando redundancias.
- **La calidad no se delega.** El modelo fuerte planifica, decide qué hace cada quien, revisa el diff y verifica con los tests del proyecto. Los subagentes hacen el trabajo mecánico.
- **No orquesta de más.** Los cambios cortos de 1-2 archivos se hacen directo, porque delegarlos costaría más que hacerlos. Los subagentes se usan solo cuando ahorran.
- **Trabajo en paralelo.** Pasos independientes que no comparten archivos pueden ir a varios escritores a la vez.
- **Automático.** Se activa sola al aprobar un plan; no hay que repetir la instrucción en cada conversación.
- **Multiplataforma.** El hook funciona en bash (macOS, Linux, Git Bash) y en PowerShell.

**Cuándo no aporta mucho:** tareas muy pequeñas, o proyectos de pocos archivos que el modelo principal puede leer de una vez. Ahí la skill simplemente hace el trabajo directo.

## Instalación

En Claude Code:

```
/plugin marketplace add JulioPalacios1-gif/claude-code-orquestador-skill
/plugin install orquestador@claude-code-orquestador-skill
```

Abre una sesión nueva para que cargue el hook y los agentes.

### Recomendado: modelo `opusplan`

Opus planifica y Sonnet ejecuta. En `~/.claude/settings.json`:

```json
"model": "opusplan"
```

Con `opusplan`, el mayor ahorro lo da explore-haiku; el escritor se usa solo para pasos en paralelo o muy grandes (la skill ya lo tiene en cuenta).

## Uso

- **Automático:** entra en plan mode, describe la tarea y aprueba el plan. El hook hace el resto.
- **Manual:** `/orquestador:orquestador <tarea>`.

Consejo: si tu proyecto tiene un README o CLAUDE.md con mapa de archivos, explore-haiku empieza por ahí y lee mucho menos.

## Cómo reparte el trabajo

| Paso | Quién |
|------|-------|
| Cambio corto en 1-2 archivos | La sesión principal, directo |
| Cambio sustancial con archivos claros | escritor |
| Pasos independientes sin archivos en común | Varios escritores en paralelo |
| Diseño, migraciones de datos, seguridad | La sesión principal |

## Notas

- El hook usa `echo`, así que funciona en bash (macOS, Linux, Git Bash) y en PowerShell.
- No interfiere con otros orquestadores, pero no lo combines en la misma tarea con skills que lanzan sus propios subagentes (por ejemplo `/claude-mem:do`).

## Licencia

MIT
