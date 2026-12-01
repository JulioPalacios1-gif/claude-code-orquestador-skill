# orquestador

Plugin de Claude Code para ejecutar planes gastando menos tokens sin bajar la calidad del código.

- **explore-haiku** (Haiku, solo lectura) recorre el proyecto y devuelve rutas, convenciones y el código que ya existe para reutilizar.
- **escritor** (Sonnet) implementa pasos concretos a partir de un brief corto.
- **La sesión principal** decide, revisa el diff, elimina duplicados y verifica.

Un hook carga la skill automáticamente cada vez que apruebas un plan en plan mode, así no tienes que pedirlo en cada conversación.

## Instalación

En Claude Code:

```
/plugin marketplace add USUARIO/orquestador-claude
/plugin install orquestador@orquestador-claude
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
