# Morfeo Content Pipeline — OpenClaw Skill

Pipeline autónomo de generación de contenido UGC para marcas argentinas.

Convierte una marca en un video TikTok completo en ~10 minutos:

```
Brief → Personaje (Portrait AI) → Hero Image (Morpheus) → 10 variaciones (Multishot) 
→ Selección de shots → Guión desde shots → 5 clips lip-sync (VEED) → Video final (ffmpeg)
```

## Instalación

```bash
openclaw skill install morfeo-content-pipeline
```

O manualmente:

```bash
mkdir -p ~/.openclaw/skills/morfeo-content-pipeline
curl -o ~/.openclaw/skills/morfeo-content-pipeline/SKILL.md \
  https://raw.githubusercontent.com/PauldeLavallaz/morfeo-content-pipeline/main/SKILL.md
```

## Stack

- **ComfyDeploy** — Portrait Generator, Morpheus Fashion Design, Multishot UGC, VEED UGC
- **Gemini 2.5 Pro** — Brief creativo, análisis visual de shots, guión
- **ElevenLabs** — Voces argentinas (Mariana / Franco)
- **ffmpeg** — Concatenación y compresión final
- **Postiz** — Scheduling (siempre como DRAFT)

## Uso

Este skill acompaña el proyecto [morfeo-engine](https://github.com/PauldeLavallaz/morfeo-engine).

Más info: [morfeoacademy.com](https://morfeoacademy.com)
