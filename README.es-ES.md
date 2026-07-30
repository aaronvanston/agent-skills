

# Habilidades del Agente

Una colección de habilidades para agentes en flujos de trabajo asistidos por IA.

## Inicio Rápido

```bash
npx skills add aaronvanston/agent-skills
```

Compatible con Claude Code, OpenCode, Codex y Cursor.

## Habilidades

| Habilidad | Qué hace |
|-------|-------------|
| [code-ambition](skills/code-ambition) | Construye hacia el modelo que debería tener el código. Cubre refactorizaciones de código-judo, eliminación de rutas obsoletas, la forma actual como evidencia y no como autoridad, y sin profundidad no ganada/sin abstracción. |
| [creating-presentations](skills/creating-presentations) | Diapositivas y presentaciones de ventas audaces, minimalistas y con prioridad en modo oscuro. Cubre estructura narrativa, redacción de diapositivas, diseño visual, notas para el orador y presentaciones para inversores asíncronas. |
| [convex](skills/convex) | Desarrollo backend con Convex: consultas, mutaciones, acciones, esquemas, tiempo real, almacenamiento de archivos, puntos finales HTTP, trabajos cron, migraciones, agentes de IA, seguridad y patrones convex-helpers. 18 referencias, 11 reglas. |
| [fix-ci](skills/fix-ci) | Diagnostica y repara fallos de CI en su responsable causal. Mantiene en su lugar los fallos propios de la PR, aisla regresiones en la rama objetivo, distingue incidentes del proveedor y fallos intermitentes, y establece el orden de fusión y la confianza. |
| [tanstack-table](skills/tanstack-table) | TanStack Table v8: definiciones de columnas, modelos de filas, ordenación, filtrado, paginación, agrupación, expansión, selección de filas, virtualización, gestión de estado y renderizado. 15 referencias. |
| [testing-end-to-end](skills/testing-end-to-end) | Valida el comportamiento en tiempo de ejecución con evidencia real. Cubre interacción con el navegador, uso de API/CLI, capturas de pantalla o clips, comprobaciones sin errores, estado representativo y recuperación de bloqueos. |
| [wiki-setup](skills/wiki-setup) | Inicializa una base de conocimientos wiki basada en Markdown en cualquier repositorio. Crea la estructura de directorios, guía de redacción, configuración del agente y plantillas iniciales. |
| [wiki-meeting-ingest](skills/wiki-meeting-ingest) | Ingresa la transcripción de una reunión en un wiki de Markdown. Crea transcripciones limpias, notas estructuradas, perfiles de personas, esquemas de términos y evidencia de características. |
| [wiki-term-research](skills/wiki-term-research) | Crea entradas de términos wiki profundamente investigadas con investigación en la web, ejemplos prácticos, citas externas y referencias cruzadas. |
| [writing-tests](skills/writing-tests) | Escribe pruebas automatizadas de alta señal y evita el "teatro de pruebas". Cubre afirmaciones primero por comportamiento, pruebas en la capa correcta, pruebas de integración simuladas, snapshots, goldens y disciplina del ejecutor. |

## Contribución

Edita los archivos en `skills/`. Mantén `SKILL.md` conciso y utiliza documentación complementaria para los detalles.

## Licencia

MIT
