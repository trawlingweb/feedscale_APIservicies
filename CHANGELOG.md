# Changelog — feedscale_APIservicies

Formato basado en [Keep a Changelog](https://keepachangelog.com/).

## [1.3.0] — 2026-12-09 — Documentación de la API de Twitter alineada con `twitter-api` 1.4.0

### Añadido

- Campos de respuesta `country`, `country_source` y `language_source` en `/posts` y `/posts_full` (es/en). Si el documento no los trae, el campo no aparece.
- Alcance de `q` en `/posts_full`: con un token de cliente se combina con AND con las palabras de los workers del consumidor (máx. 100 workers); la búsqueda libre requiere un consumidor con ese permiso.

### Cambiado

- Ventana de `ts`: **90 días** (antes «1 mes»); si es anterior o inválido se recorta sin error. El rango filtra por `crawled`.
- `size`: de 1 a 99, cualquier otro valor da 100 (antes «máximo 500»).
- `09_Mejores_Prácticas` / `09_Best_practices` reescritos: el orden es fijo `crawled` ascendente y se eliminan las secciones de `sort` y `order`, que la API no tiene.

### Corregido

- Errata `tSí` → `tsi` (parámetro de fin de rango), método `posts_full` en los ficheros de `/posts_full`, enlaces `next` y títulos de la versión en inglés.

### Pendiente

- `country_pref` (Twitter e Instagram): `twitter-api` lo ignora; confirmar con quien lleve el gateway/facturación si lo aplica otro servicio.
- Documentar que `user_name` no distingue mayúsculas, cuando se confirme el despliegue del fix del 22-oct.

Commits: `2d3e9ce`, `f3caef1`.

---

## [1.2.0] — 2026-11-06 — Documentación de la API de LinkedIn

### Añadido

- `API linkedin/` (es/en, ficheros 00–09, misma estructura que Telegram/Reddit): acceso, desarrolladores, creación/listado/borrado de workers, `GET /posts` (por worker y búsqueda booleana global), sintaxis de filtrado y mejores prácticas. Fuente: `feedscale_system/linkedin-api` (`lkApi.js`, `lib/`) y schema de `morgana_linkedin_noLogIn`.
- Enlaces a la nueva API en `README.md` y `CLAUDE.md`.

---

## [1.1.0] — 2026-08-18 — Restauración de `docs/` y sincronización del handbook

### Corregido

- Restaurada la carpeta `docs/` completa (`guides/DEVELOPER_HANDBOOK.md`, `project/ROADMAP.md`, `shell/SECURITY_PROTOCOL.md`, `archive/`), borrada por error en el commit `45875f6` del 2026-06-05 el mismo día en que se creó. El `CHANGELOG.md` la seguía anunciando como existente.

### Añadido

- **Prerequisitos de deploy — acceso a las VMs de Google** en el handbook: credencial = service account nominal `<nombre>-dev` (las cuentas `@trawlingweb.app` caducan a las ~16 h por política de la organización anpro21.com y mueren en no-interactivo con `Reauthentication failed`), `--tunnel-through-iap` obligatorio y explícito en todo `compute ssh`/`scp`, tabla de diagnóstico por mensaje de error y prohibiciones absolutas (no repartir keys de SA, no escribir secretos en `wiki/docs/`).
- Marcador de sincronización `<!-- AI_CODE_INSTRUCTIONS-sync: 2026-08-18 -->` (§29) — primera reconciliación del handbook con `AI_CODE_INSTRUCTIONS.md`.
- Sección de coordinación cross-repo (§32): un cambio de sintaxis toca este repo + `wiki` + `feedscale_console_app` → Issue de coordinación en `trawlingweb/wiki`, el assignee dice quién actúa.
- Sección de encadenamiento con la wiki tras commit/deploy (§9.3) y sección de Kanban (§23).
- Convención `user_name` / `user_screen_name` y nota sobre keywords inválidas no bloqueantes desde 2026-06-22.

### Mejorado

- Árbol de arquitectura del handbook: incluye `API Reddit/`, `API Telegram/` y `changelogs/`, que faltaban.
- `SECURITY_PROTOCOL.md`: regla explícita sobre ficheros `*.json` de service account y sobre secretos en `wiki/docs/`.

---

## [1.0.0] — 2026-06-05 — Estructura documental estándar

### Añadido

- Estructura `docs/` estándar Trawlingweb: `docs/guides/DEVELOPER_HANDBOOK.md`, `docs/project/ROADMAP.md`, `docs/shell/SECURITY_PROTOCOL.md`, `docs/archive/`, `changelogs/_template.md` y este `CHANGELOG.md`.

---

## Historial previo

Antes de 2026-06-05 el repo no llevaba `CHANGELOG.md`. El historial de cambios anteriores está en `git log`. Cambios significativos relevantes:

- **2026-05-19** — Añadido `CLAUDE.md` con contexto del proyecto y estándares Trawlingweb.
