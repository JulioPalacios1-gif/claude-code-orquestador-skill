---
name: orquestador
description: Ejecuta un plan aprobado repartiendo el trabajo entre el agente explore-haiku (Haiku, lee el proyecto) y el agente escritor (Sonnet, escribe el código), mientras la sesión principal solo decide, revisa y verifica. Úsala al ejecutar un plan, al salir de plan mode, o cuando pidan orquestar, ejecutar el plan, ahorrar tokens con subagentes o implementar con explore-haiku y escritor.
---

# Orquestador: explore-haiku lee, escritor escribe, tú decides

Objetivo: gastar menos tokens del modelo principal sin bajar la calidad y sin dejar redundancias en el proyecto. Tú (sesión principal) no lees a lo ancho ni escribes a granel: delegas eso y te quedas con lo que necesita criterio.

Agentes de este plugin (pásalos así en `subagent_type`):
- `orquestador:explore-haiku`: Haiku, solo lectura.
- `orquestador:escritor`: Sonnet, implementa un paso.

## 1. Mapear con explore-haiku (una vez por plan)

Lanza **un** agente `orquestador:explore-haiku` con todos los pasos del plan y pídele:
- archivos y `ruta:línea` que toca cada paso,
- código existente reutilizable por paso (helpers, componentes, servicios, estilos, tipos),
- otros llamadores de lo que se va a modificar,
- comando de verificación del proyecto (test/build/lint).

Si el proyecto tiene un README o CLAUDE.md con mapa de archivos, dile que empiece por ahí. Si el plan ya trae rutas exactas y tú ya leíste esos archivos en esta sesión, salta este paso. No lances uno por paso; uno solo con todo.

## 2. Decidir quién hace cada paso

| Paso | Quién |
|------|-------|
| 1-2 archivos y cambio corto (≈ menos de 30 líneas), o necesita contexto que solo tú tienes | **Tú, directo.** Delegar cuesta más que hacerlo. |
| Cambio sustancial, archivos claros, el brief cabe en ~20 líneas | **`orquestador:escritor`** |
| Varios pasos independientes que NO comparten archivos | Varios escritores en paralelo (un mensaje, varias llamadas) |
| Pasos que tocan los mismos archivos o dependen uno de otro | Escritores en secuencia, nunca en paralelo |
| Decisiones de diseño, migraciones de datos, seguridad, dinero | Tú; como mucho delega la parte mecánica |

**Si tú ya corres en Sonnet** (p. ej. modelo `opusplan` después de aprobar el plan): el escritor no abarata nada. Úsalo solo para paralelizar pasos independientes o para no llenar tu contexto con un paso grande; lo demás hazlo directo. explore-haiku sí sigue ahorrando siempre.

## 3. Brief para el escritor (autocontenido; arranca en frío)

```
Paso: <qué hacer, 1-3 frases>
Archivos: <rutas exactas>
Reutilizar (no duplicar): <funciones/componentes con ruta:línea que dio explore-haiku>
Convenciones: <las 2-3 que importen>
Listo cuando: <criterio verificable>
Verificar con: <comando>
```

No pegues archivos completos en el brief: rutas y líneas bastan, el escritor los lee.

## 4. Revisar (esto no se delega)

Después de cada escritor:
- `git diff --stat` y lee el diff de lo cambiado (no los archivos enteros).
- Busca redundancias: ¿creó algo que ya existía? ¿dos pasos crearon helpers parecidos? Si sí, unifica (tú o un escritor con brief corto).
- Corre la verificación una vez al final del conjunto, no después de cada paso trivial.
- Si falló, devuelve el error real al mismo tipo de agente con un brief de corrección; no reescribas tú todo.

## 5. Cerrar

Resumen corto: qué hizo cada agente, qué se reutilizó, resultado de la verificación y lo pendiente. Sin commits salvo que el usuario los pida.

## Antipatrones

- Lanzar explore-haiku para leer un archivo cuya ruta ya conoces → usa Read tú.
- Lanzar el escritor para un cambio de 3 líneas.
- Pasarle al escritor contexto que no necesita, o pedirle que "explore el proyecto".
- Aceptar el reporte del subagente sin mirar el diff.
