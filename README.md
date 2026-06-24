# income-paths

🌐 **Español** · [English](README.en.md)

Esta es una **skill portable** para encontrar vías de ingreso mediante un interrogatorio profundo. Es genérica: sirve para cualquier persona, no está personalizada.

Te interroga a fondo (15–20 preguntas, una a una, estilo entrevista exigente y honesta) sobre tus habilidades, recursos y gustos reales, y te devuelve **3 vías de ingreso realistas** —de bajo riesgo, sin fantasías— con su roadmap de 90 días y la acción para empezar hoy.

## Descarga

```bash
git clone https://github.com/nowisyes/income-paths.git
```

O usa el botón **Code → Download ZIP** en GitHub.

Ficheros:
- `SKILL.md` — la skill completa.
- `prompt-portable.md` — versión copy-paste para usar sin Claude Code.
- `README.md` — este archivo.

## Si usas Claude Code

Pídele a tu Claude Code algo como:

> "Instala esta skill: crea la carpeta `~/.claude/skills/income-paths/` y guarda dentro los ficheros `SKILL.md` y `prompt-portable.md` que te paso."

(O simplemente copia la carpeta `income-paths/` completa dentro de `~/.claude/skills/`.)

Luego invócala con `/income-paths` o diciendo "ayúdame a encontrar vías de ingreso".

La skill creará una carpeta `~/income-paths/{fecha}-{slug}/` en tu equipo y guardará ahí cada respuesta del interrogatorio (por eso necesita permiso de escritura de archivos; es normal que tu agente lo pida).

## Si usas Codex u otro agente CLI

Codex no tiene el sistema de skills de Claude Code, pero la skill funciona igual: pásale el contenido de `SKILL.md` y dile:

> "Sigue estas instrucciones al pie de la letra como si fueran tu rol. Crea los ficheros que indica en una carpeta local y haz checkpoint tras cada respuesta."

## Si usas ChatGPT / Claude web / Gemini (sin agente con acceso a ficheros)

Abre `prompt-portable.md`, copia todo el bloque y pégalo en el chat. No creará carpetas; al final te dará un resumen para que lo guardes tú.

## Licencia

MIT — ver [LICENSE](LICENSE).
