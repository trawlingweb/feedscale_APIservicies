# CLAUDE.md — feedscale_APIservicies

## Descripción

Repositorio de **documentación** de las APIs de FeedScale. No contiene código ejecutable. Es la referencia técnica de los endpoints y sintaxis de keywords por red social.

## Contenido

Guías por API:
- `API Twitter/` — sintaxis booleana, endpoints, límites
- `API instagram/` — endpoints y parámetros
- `API facebook/` — endpoints y parámetros
- `API TikTok/` — endpoints y parámetros
- `API youtube/` — endpoints y parámetros
- `API Telegram/` — endpoints y parámetros (mensajes de canales/grupos públicos)
- `API linkedin/` — endpoints y parámetros (posts de perfiles y páginas de empresa; servicio `linkedin-api`, `linkedin.trawlingweb.com`)
- `API Reddit/` — endpoints y parámetros (posts y comentarios, incluye filtro por `subreddit`)
- `API news Digital/` — APIs de noticias digitales
- `API NewsPapper PrintMedia/` — prensa impresa
- `API legal/` — APIs legales
- `APIs FeedScale GeriAI/` — integración con GeriAI

## Referencia cruzada

- Sintaxis de keywords: `wiki/docs/feedscale_workers_keywords_syntax.md`
- Validación en código: `feedscale_console_app/src/routes/consumers.js` → `validateWordsForApi()`

---

## Estándares Trawlingweb

Este repo sigue los estándares globales documentados en `wiki/AI_CODE_INSTRUCTIONS.md`. Trabajar siempre con un workspace que incluya el repo `wiki`.

**Al cerrar sesión o tras un deploy significativo**, preguntar al usuario:
1. ¿Hay cambios estructurales que actualizar en este `CLAUDE.md`? (nueva arquitectura, nueva convención, nuevo módulo clave)
2. ¿Hay decisiones o aprendizajes de la sesión que guardar en memoria?

---

## Coordinacion con otros devs (OBLIGATORIO)

**Si te paso un enlace a un Project de `trawlingweb`, o el trabajo toca a otro dev u otro
repo, ya sabes que hacer. No hace falta que te lo explique cada vez:**

1. `git pull` en el repo `wiki` — el protocolo vive ahi y cambia.
2. Ejecuta `/sync`: lista las Issues de `trawlingweb/wiki` donde estas asignado.
3. Trabaja **solo las tuyas**. Las de los demas no son tuyas.
4. Verifica por ejecucion real, nunca por suposicion. Si no lo has comprobado, dilo.
5. Al responder, **reasigna en el mismo paso**:

```bash
gh issue comment <N> --repo trawlingweb/wiki --body-file respuesta.md
gh issue edit <N> --repo trawlingweb/wiki --remove-assignee @me --add-assignee <quien-sigue>
```

Responder sin reasignar deja el hilo muerto y **nadie se entera**.

Para crear un gameplan que toque a otro dev o repo: `/gameplan` (crea el `GP_*.md`, su
Project, la Issue madre y una sub-issue por frente de trabajo).

Doctrina: `wiki/docs/coordinacion_cross_repo.md` · Protocolo completo:
`wiki/AI_CODE_INSTRUCTIONS.md` §32
