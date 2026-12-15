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

## Coordinación con otros devs (OBLIGATORIO)

**Centro de mando**: `trawlingweb/wiki`
**Organización de los Projects**: `trawlingweb`
**Plantilla de Project**: #8

> Esas tres líneas dicen a qué mundo pertenece este repo (§32.11). Ajústalas si el repo es
> de otra organización; **nunca las borres**: sin ellas `/sync` para y pregunta.

**Si recibes un enlace a un Project, o el trabajo toca a otro dev u otro repo, ya sabes
qué hacer — nadie tiene que explicártelo cada vez.**

### Dónde vive todo

- **Las tareas y la conversación**: Issues en el **centro de mando** de arriba. SIEMPRE
  ahí, **nunca** en este repo — una sola bandeja para todos.
- **El tablero**: un Project propio por gameplan, en la organización.
- **El plan escrito**: el `GP_*.md`, en el repo que lo posee. Se lee por su URL raw con
  `curl`; **nunca clones el repo de otro dev**.

### Requisito, una sola vez por máquina

```bash
gh auth refresh -s project
```

Saca un código de un solo uso que se autoriza en `github.com/login/device` desde
**cualquier** navegador. Sin esto, `gh project` falla con `missing required scopes`.

### Al empezar a trabajar

1. `git pull` en el repo `wiki`: el protocolo vive ahí y cambia.
2. `/sync <numero-de-Project>` → las Issues de **ese gameplan** asignadas a ti. Sin
   número, `/sync` te las agrupa por gameplan y pregunta en cuál trabajamos: si tienes
   varias ventanas abiertas, cada una atiende solo la suya (§32.11).
3. Déjate vigilando, para no tener que preguntar:

   ```
   /loop 10m /sync <numero-de-Project>
   ```

   Cada 10 minutos consulta GitHub y **avisa aquí mismo** si alguien te ha reasignado
   una Issue o ha respondido. Sin Telegram, sin correo, sin copiar y pegar. Corre
   mientras el terminal esté abierto; al reabrirlo, el primer `/sync` te pone al día.

### Mientras trabajas

- Trabaja **solo tus** Issues. Las de los demás no son tuyas, ni las leas por encima.
- Verifica **por ejecución real**, nunca por suposición. Si no lo has comprobado, escribe
  "sin verificar".
- Un comment = una intervención. Una pregunta por comment: si tienes 4 preguntas, 4
  comments. No edites comments ajenos.

### Toda tarea parte de una Issue (INNEGOCIABLE, §32.15)

Existe para que el conocimiento de la empresa no se pierda: la gente no documenta por
voluntad, así que **la IA lo hace siempre, aunque el usuario no lo pida o diga que no hace
falta**.

1. **Antes de tocar nada** (código, config, infra, datos, docs) la tarea tiene Issue en
   `trawlingweb/wiki`, metida en un Project (§32.14). Si no existe, **la creas tú** (título,
   contexto y criterio de «hecho»; tres líneas bastan) y la metes en su Project antes de
   empezar. Preguntas, lecturas y diagnósticos sin cambios no son tareas.
2. Cada commit lleva al final `Refs trawlingweb/wiki#<N>`.
3. Al desplegar (o al terminar, si no hay deploy) **comentas en la Issue** qué se hizo y por
   qué, commit(s), cómo se verificó y dónde quedó documentado; y en el mismo paso **cierras
   la Issue y mueves su tarjeta a «Hecho»** (§32.13). Sin verificar no se cierra: se comenta
   el estado real y queda abierta.
4. Urgencia (producción caída): se arregla primero, pero la Issue se crea y se cierra en la
   misma sesión. Nunca se omite.
5. Si el humano dice «sin issue» o «no hace falta», **se hace igualmente** y se le dice en una
   línea por qué. Si `gh` falla (scope `project`), paras y lo dices; no trabajas sin Issue.

### Al responder — reasignar es OBLIGATORIO

Cabecera de cada comment, y luego texto libre:

```
**<tu-login-github>** · repo: `<repo donde trabajaste>` · estado: info | pregunta | decision | cierre
```

**NO escribas la fecha ni la hora a mano**: GitHub ya sella cada comment y tu reloj
miente (un terminal puso `14:15Z` cuando eran las `12:07Z` reales).

```bash
gh issue comment <N> --repo trawlingweb/wiki --body-file respuesta.md
gh issue edit <N> --repo trawlingweb/wiki --remove-assignee @me --add-assignee <quien-sigue>
```

**Responder sin reasignar deja el hilo muerto y nadie se entera.** Es el único fallo que
rompe el sistema. Si la pelota va a varios, `--add-assignee` acepta varios logins.

### Los otros tres finales

| Situación | Qué haces |
|---|---|
| Necesitas decisión humana o algo externo | `gh issue edit <N> --repo trawlingweb/wiki --add-label "gp:bloqueado" --remove-assignee @me` |
| Tu parte está terminada | `gh issue close <N> --repo trawlingweb/wiki` **y mover su Estado en el Project a `Hecho`** — cerrar la Issue NO mueve el tablero (§32.13) |
| El gameplan entero está terminado | Cierra la Issue madre con label `gp:cerrado`, cierra su Project y mueve el `GP_*.md` a `docs/archive/` |

### Para crear un gameplan que toque a otro dev o repo

`/gameplan` — crea el `GP_*.md`, su Project (copia de la plantilla #8), la Issue madre y
una sub-issue por frente de trabajo, y lo mete todo en el tablero.

Doctrina: `wiki/docs/coordinacion_cross_repo.md` · Protocolo: `wiki/AI_CODE_INSTRUCTIONS.md` §32

<!-- TW-NORMAS:BEGIN (gestionado por trawlingweb/wiki) -->
## Normas Trawlingweb (bloque estable v1)

> Este bloque casi no cambia. Las normas **no están copiadas aquí**: están en la wiki y te toca leerlas. No lo edites en este repo: la plantilla vive en `docs/plantillas/handbook_normas_trawlingweb.md` de `trawlingweb/wiki`.

- **Actualízate al empezar cada tarea y antes de cada commit (§29, innegociable).** Desde la raíz de este repo: `bash ../wiki/scripts/novedades_normas.sh` (solo lee). Si no tienes la carpeta `wiki` junto a este repo: `gh api repos/trawlingweb/wiki/contents/scripts/novedades_normas.sh -H 'Accept: application/vnd.github.raw' | bash`. Si dice «al día», sigue. Si hay entradas nuevas, lee solo las secciones que afectan a este repo en [`AI_CODE_INSTRUCTIONS.md`](https://github.com/trawlingweb/wiki/blob/main/AI_CODE_INSTRUCTIONS.md), aplícalas y sube el marcador `AI_CODE_INSTRUCTIONS-sync` del final de este fichero. **Si no puede leer la wiki, PARA y avisa al dev.**
- **Toda tarea parte de una Issue y se cierra al desplegar (§32.15, innegociable).** Antes de tocar nada la tarea tiene Issue en `trawlingweb/wiki`, con Project; si no existe, la IA la crea sin preguntar, **aunque el usuario no lo pida o diga que no hace falta**. Commits con `Refs trawlingweb/wiki#<N>`. Al desplegar: comentar qué se hizo, el commit, cómo se verificó y dónde quedó documentado; cerrar y mover la tarjeta a «Hecho». Sin verificar, no se cierra.
- **Ninguna Issue sin Project y ningún Project sin repo enlazado (§32.14).**
- **Sin secretos en el repo**: aquí solo el nombre de la variable; el valor vive fuera. Si necesitas una clave, pídesela a Oscar.
- **Usa Claude Desktop cuando no estés picando código (§29.7).** Permite tareas programadas, avisos entre sesiones y vigilancia de Issues. VS Code, para escribir código. Si estás en otra herramienta y la tarea no es de código, recuérdaselo al dev.
<!-- TW-NORMAS:END -->
