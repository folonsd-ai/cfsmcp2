# cfsmcp2

Версия **0.2.42**

> **Если ты ИИ-агент** и тебе нужно установить или обновить cfsmcp2, перейди к [AGENT-INSTALL.md](AGENT-INSTALL.md) и следуй инструкциям оттуда. Текущий файл — обзор для человека.

**Один MCP-сервер — на любое число конфигураций и расширений 1С.**  
В клиенте (Cursor, Claude Code, VS Code и др.) один endpoint; контексты добавляются в веб-UI, без нового MCP-сервера на каждую базу.

Индекс из Hierarchical-выгрузки (`dump`) или «Отчёта по конфигурации» (`report`): FTS, semantic-поиск, BSL, связи, СКД. Эмбеддинги — LM Studio + zvec. UI и Streamable HTTP MCP на одном порту **8559**.

Репозиторий: https://github.com/folonsd-ai/cfsmcp2 · архитектура: [ARCHITECTURE.md](ARCHITECTURE.md)

## Skill для агента (использование MCP)

Канон в репозитории: `.cursor/skills/cfsmcp2/` (`SKILL.md`, `reference.md`).

Skill учит агента **как вызывать** MCP tools (scoping, маршруты, anti-patterns).
**Skill ≠ MCP-сервер** — для tools нужен ещё поднятый cfsmcp2 по [AGENT-INSTALL.md](AGENT-INSTALL.md).
Если сервер уже стоит, достаточно поставить или обновить skill.

Агент по команде ниже скачивает только `SKILL.md` и `reference.md` с GitHub
(весь репозиторий клонировать не нужно), определяет клиент (Cursor, DSH,
Claude Code, Codex) и **спросит**, класть skill в проект или глобально.

### Через агента (проще всего)

Откройте **целевой** проект:

> Установи skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Если сервер уже стоит — только skill:

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Skill + сервер одной командой:

> Установи skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2` и подними MCP по `AGENT-INSTALL.md`

Если открыт клон cfsmcp2 в Cursor — skill уже на месте. Для DSH, Claude Code и
Codex агент копирует те же файлы в каталог этого клиента.

### Куда агент кладёт skill

| Клиент | Проект | Глобально |
|--------|--------|-----------|
| Cursor | `<проект>/.cursor/skills/cfsmcp2/` | `~/.cursor/skills/cfsmcp2/` |
| DSH | `<проект>/.dsh/skills/cfsmcp2/` | `~/.dsh/skills/cfsmcp2/` |
| Claude Code | `<проект>/.claude/skills/cfsmcp2/` | `~/.claude/skills/cfsmcp2/` |
| Codex | `<проект>/.agents/skills/cfsmcp2/` | `~/.agents/skills/cfsmcp2/` |

Не использовать `~/.cursor/skills-cursor/` — служебный каталог Cursor.

Подробности: [.cursor/skills/cfsmcp2/SKILL.md](.cursor/skills/cfsmcp2/SKILL.md).

## Как попросить агента поставить cfsmcp2

Установка — протокол, который выполняет сам ИИ-агент. Откройте проект и отправьте:

> Установи cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2` по `AGENT-INSTALL.md`.

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Если репозиторий уже открыт:

> Установи / обнови cfsmcp2 по `AGENT-INSTALL.md`.

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Если сервер уже стоит, достаточно второй фразы. Агент спросит, куда положить skill.

Агент сам клонирует (если нужно), проверяет Docker и LM Studio. Если Docker нет — предложит [Docker Desktop](https://docs.docker.com/get-docker/) (на Linux — Engine + Compose), на Windows — **portable exe** (§4.5) или native (venv). Если на `127.0.0.1:1234` нет ответа — предложит [LM Studio](https://lmstudio.ai/) (Local Server, порт 1234). Дальше: для Docker — точки подключения (`MOUNT_POINTS` + volumes); для portable — ZIP с Releases в **каталог, который вы укажете** (агент спросит, если путь не в команде), health, MCP. Выгрузку 1С указывают в UI («Точка подключения» в Docker, «Локальный путь» в portable/native) — без zip на сервер.

Если нужен именно локальный venv без контейнера:

> Установи cfsmcp2 по `AGENT-INSTALL.md`, способ native.

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

На **Windows** без Docker и без Python — portable-сборка (exe + launcher):

> Установи cfsmcp2 portable для Windows из `https://github.com/folonsd-ai/cfsmcp2` по `AGENT-INSTALL.md` §4.5.

С указанием каталога (агент не переспрашивает):

> Установи cfsmcp2 portable для Windows из `https://github.com/folonsd-ai/cfsmcp2` в `D:\tools\cfsmcp2` по `AGENT-INSTALL.md` §4.5.

После установки сервера (или если он уже стоит):

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

### Windows Portable (exe)

Готовая сборка для Windows: один `cfsmcp2.exe`, окно launcher (Старт/Стоп, трей), встроенный сервер. Docker и Python **не нужны**.

1. Скачайте `cfsmcp2-win-portable-v*.zip` с [GitHub Releases](https://github.com/folonsd-ai/cfsmcp2/releases/latest).
2. Распакуйте в любую папку (например `D:\tools\cfsmcp2\`).
3. Запустите `cfsmcp2.exe` → **Старт** → когда статус **«Запущен»**, **Открыть UI** (по умолчанию http://127.0.0.1:8561/ ).
4. MCP для Cursor: URL из поля MCP в окне (по умолчанию `http://127.0.0.1:8561/mcp/`).

Данные — в каталоге `data/` рядом с exe; настройки порта и доступа — в `cfsmcp2.ini`. Обновление: щелчок по версии (`v…`) в окне launcher. Подробнее: [README-portable.txt](README-portable.txt), протокол для агента: [AGENT-INSTALL.md](AGENT-INSTALL.md) §4.5.

Сборка ZIP из исходников (разработчик):

```powershell
powershell -ExecutionPolicy Bypass -File packaging\package-portable.ps1
```

### Fallback без агента (рекомендуется: Docker)

```bash
git clone --depth 1 https://github.com/folonsd-ai/cfsmcp2.git
cd cfsmcp2
```

1. В `docker-compose.yml` задайте volumes выгрузок и `MOUNT_POINTS` (пути **хоста** → `/mnt/…` в контейнере). Монтируйте **родителя** выгрузки (или каталог выше), не сам каталог с `Configuration.xml` — Обзор в UI не поднимается выше точки:
   ```yaml
   environment:
     MOUNT_POINTS: erp=/mnt/erp
   volumes:
     - ./data:/data
     - W:/1c/projects:/mnt/erp   # родитель; внутри — папки выгрузок
     # Linux/macOS: /home/user/1c:/mnt/erp
   ```
2. Таймзона контейнера (`TZ`, POSIX). Без неё логи и UI идут по UTC. По умолчанию — смещение **хоста** (`UTC-3` = UTC+3); другое — явно:
   ```bash
   # .env в корне (не коммитится):  TZ=UTC-3
   TZ=UTC-5 docker compose up -d --build   # Linux/macOS, UTC+5
   ```
   Windows PowerShell: `$env:TZ = "UTC-3"; docker compose up -d --build`
3. Запуск:
   ```bash
   docker compose up -d --build
   ```

Дальше: UI http://127.0.0.1:8559/ → LM Studio на хосте (`host.docker.internal:1234` из контейнера) → MCP `http://127.0.0.1:8559/mcp/` → в UI **«Точка подключения»** → Обзор внутри `/mnt/…`.

## Почему Docker (рекомендуемый способ)

| | Docker + точки | Native (venv) | Windows Portable |
|---|---|---|---|
| Платформа | Win / macOS / Linux | Win / macOS / Linux | **Windows** |
| Hierarchical-выгрузка | Volume + `MOUNT_POINTS` — без zip | Абсолютный путь / «Обзор…» | «Локальный путь» / «Обзор…» |
| Изоляция | Контейнер, данные в `./data` | Python на хосте | Exe + `data/` рядом |
| Порт UI + MCP | `8559` | `8559` | `8561` (по умолчанию) |
| LM Studio | `http://host.docker.internal:1234` | `http://127.0.0.1:1234` | `http://127.0.0.1:1234` |
| Установка | Docker + compose | Python 3.13+ + venv | ZIP с Releases, без Docker/Python |

Native — запасной вариант (нет Docker или нужна отладка на хосте). **Portable** — для Windows без Docker и Python. Без `MOUNT_POINTS` в Docker большая выгрузка зайдёт только upload zip/txt.

## Требования

- **Docker** (рекомендуется), **Windows Portable (exe)** или Python 3.13+ — Windows, macOS, Linux
- [LM Studio](https://lmstudio.ai/) Local Server с embedding-моделью (по умолчанию `text-embedding-multilingual-e5-small`)

## Провайдер эмбеддингов

По умолчанию — LM Studio, первичная установка ничего не меняет. В UI кнопка **«Эмбеддинги»** в шапке → вкладка «Подключение» → «Провайдер эмбеддингов», либо через API:

| Провайдер | `embedding_provider` | Base URL | Ключ | Модель по умолчанию |
|---|---|---|---|---|
| LM Studio (default) | `lmstudio` | из `LM_STUDIO_URL` (`http://host.docker.internal:1234`) | не нужен | `text-embedding-multilingual-e5-small` |
| RouterAI (РФ, ₽) | `routerai` | `https://routerai.ru/api/v1` | нужен | `openai/text-embedding-3-small` |

```bash
curl -X PATCH http://127.0.0.1:8559/api/settings -H 'Content-Type: application/json' \
  -d '{"embedding_provider":"routerai","embedding_api_key":"<ключ>","default_embedding_model":"openai/text-embedding-3-small"}'
```

Base URL можно указывать с `/v1` или без — `/v1/embeddings` дописывается сам. Env-переменные: `EMBEDDINGS_PROVIDER`, `EMBEDDINGS_BASE_URL`, `EMBEDDINGS_API_KEY` (ключ из UI хранится в локальной SQLite `app_settings` и в логи не пишется; для `lmstudio` заголовок `Authorization` не отправляется вообще).

При выборе RouterAI в шапке появляется баланс счёта (`GET /api/settings/balance`, кэш 60 с): жёлтый при остатке ниже 100 ₽, красный с пульсацией — ниже 20 ₽ (`BALANCE_LOW_RUB` / `BALANCE_CRITICAL_RUB`), клик открывает страницу пополнения RouterAI.

**Смена провайдера или модели меняет размерность векторов.** Индексы zvec, построенные прежней моделью, с новыми векторами несравнимы — после переключения нужен Reindex контекста. Облачный провайдер получает текст выгрузки: для конфигураций с ограничениями по данным выбирайте LM Studio или российского провайдера.

## Точки подключения (`MOUNT_POINTS`)

Именованные корни, видимые процессу в контейнере. Формат: `id=/mnt/path` или `id=/mnt/path|Label`, разделители `,` / `;`.

- В compose: **volume** `хост:контейнер` и та же запись в `MOUNT_POINTS`.
- **Корень точки — не выгрузка.** Bind-mount — верхняя граница дерева: UI «Обзор» ходит только вниз от `/mnt/…`. В volume указывают родителя (или каталог выше); каталог с `Configuration.xml` выбирают уже в UI. Если смонтировать саму выгрузку, соседние деревья и смена источника без правки compose недоступны.
- UI (runtime=docker): выбор точки + browse (каталоги и `.txt`); путь в сущности — **контейнерный** (`/mnt/erp/...`), не путь хоста.
- `import-path` разрешает только пути **внутри** доступных точек.
- `RUNTIME_MODE=auto|docker|native` — автодетект Docker; override при необходимости.
- Если старый host-путь пропал после переезда — в «Источник» подсказки по имени папки.

Подробнее: [AGENT-INSTALL.md](AGENT-INSTALL.md), [ARCHITECTURE.md](ARCHITECTURE.md).

## Источники

| `source_mode` | Что это | Как лучше загрузить |
|---|---|---|
| `dump` | Hierarchical-выгрузка (`Configuration.xml` в корне) | **Точка подключения** (Docker) или локальный путь (native) — без zip |
| `report` | «Отчёт по конфигурации» (`.txt`) | Точка / путь к файлу или upload `.txt` |

Детект: в корне есть `Configuration.xml` → `dump`; явный `.txt` → `report`.

| `source_location` | Поведение |
|---|---|
| `path` | Абсолютный путь на машине **процесса**; **не копируется**; удаление сущности источник не трогает |
| `upload` | Копия в `./data` |

Профиль ingest задаётся при создании. По умолчанию **полная загрузка** (BSL full+chunks, справка, формы, СКД, макеты). Пресеты UI: «Модули» (meta+BSL signatures с calls), «Только метаданные». Глубина BSL: `signatures_only` / `signatures` / `full`. Смена профиля = новая сущность.

## MCP

Канон: `http://127.0.0.1:8559/mcp/` (со слэшем). Cursor — `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "cfsmcp2": {
      "url": "http://127.0.0.1:8559/mcp/"
    }
  }
}
```

Другие клиенты и переподключение — [AGENT-INSTALL.md](AGENT-INSTALL.md).

Если пользователь назвал конфигурацию — искать **только в ней**, без обхода всех `list_contexts`.

| Группа | Tools |
|---|---|
| Контексты | `list_contexts`, `list_context_groups` |
| Поиск | `search_metadata` (`literal` = substring), `search_under`, `semantic_search`, `helpsearch` (справка), `get_required_fields`, `find_by_guid` (UUID → path) |
| Объект | `get_object` (L2 default), `get_links`, `find_usages` (summary), `get_object_dossier` (L2), `trace_impact` (summary), `trace_call_chain` (BSL calls), `get_query_path` (JOIN-путь), `compare_objects` |
| BSL (`dump` + `bsl`) | `list_code_modules` (**`q` обязателен**, ≥2 символа), `list_methods`, `find_methods` (`literal`), `get_method` (`index_stale`), `get_module_structure`, `find_code_references` (`literal` → disk), `queue_method_reembed` |
| Формы | `search_forms`, `queue_managed_form_reembed` |
| СКД (`dump` + `dcs`) | `get_skd` |
| Статус | `get_indexing_status` (`index_stale` для dump) |

`get_*` — имя **одной** сущности, не `tag:…`. Группа тегов — `context=tag:Имя` только в search-tools.

## UI (кратко)

Точка подключения (Docker) / локальный путь (native) или upload; бейджи Отчёт/Выгрузка и CF/CFE; один выключатель строки (`enabled`); копия ready-сущности; теги; статистика; ru/en. Настройки: вкладки **Tools** (список MCP tools с параметрами) и **Skill** (команда установки или обновления skill); в «Источнике» — «Сохранить» путь без перезагрузки; при создании — имя и комментарий.

## License

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0-or-later).

Copyright (C) 2026 folonsd-ai.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

If you modify cfsmcp2 and let others use it over a network (UI or MCP), AGPL requires that they can get the corresponding source. The canonical source is https://github.com/folonsd-ai/cfsmcp2 .

---

> ![Infostart](media/infostart.svg)
>
> Статья на Инфостарте: [Лёгкое управление несколькими контекстами CF и CFE на одном MCP-сервере](https://infostart.ru/1c/articles/2767150/)
