---
name: cfsmcp2
description: >-
  Install and use the cfsmcp2 MCP server for 1C configuration metadata, BSL code,
  links, SKD, and help search over hierarchical dumps or configuration reports.
  Use when the user mentions cfsmcp2, 1C metadata search, configuration dump
  index, MCP port 8559, or asks to explore 1C structure without live database
  access.
---

# cfsmcp2 — MCP по метаданным и коду 1С

## Что это

**cfsmcp2** — MCP-сервер и индекс локальной выгрузки или «Отчёта по конфигурации»
1С. Порт **8559**, endpoint `http://127.0.0.1:8559/mcp/`, имя **`cfsmcp2`**.

Один endpoint — много контекстов (CF/CFE); контексты добавляются в веб-UI
(http://127.0.0.1:8559/), не через новый MCP на каждую конфигурацию.

**Граница:** cfsmcp2 отвечает на **«как устроена система»** — метаданные, связи,
модули, СКД, справка. **Не** читает живую ИБ (записи, суммы, движения). Для
живых данных — MCP **livedata1c**, если доступен.

## Установить skill

Skill — правила поведения агента при вызове MCP tools. **Не поднимает** сервер
и **не** подключает MCP в клиенте (это — [AGENT-INSTALL.md](../../../AGENT-INSTALL.md)).

Сервер уже может быть установлен: тогда нужна **только** установка или обновление
skill. Не переустанавливай cfsmcp2, пока пользователь явно не попросил сервер.

Канон файлов в репозитории (для любого клиента): `.cursor/skills/cfsmcp2/`
(`SKILL.md`, `reference.md`). Для skill достаточно скачать эти два файла
с GitHub — клонировать весь репозиторий не нужно. Ветка по умолчанию: `master`.

Скачать:

- `https://raw.githubusercontent.com/folonsd-ai/cfsmcp2/master/.cursor/skills/cfsmcp2/SKILL.md`
- `https://raw.githubusercontent.com/folonsd-ai/cfsmcp2/master/.cursor/skills/cfsmcp2/reference.md`

Если в команде другой URL репозитория — те же пути на ветке по умолчанию этого репо.

### Команды агенту

Откройте **целевой** проект и отправьте одну фразу. Агент сам скачивает два файла
skill и ставит их в каталог **своего** клиента.

Только skill (сервер уже стоит или не нужен сейчас; skill мог ещё не стоять):

> Установи или обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Короткие варианты с тем же смыслом:

> Установи skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

> Обнови skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2`

Skill и сервер вместе:

> Установи skill cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2` и подними
> MCP-сервер по `AGENT-INSTALL.md`.

Фразы «установи», «обнови» и «установи или обнови» — один протокол: скачать
актуальные `SKILL.md` и `reference.md`, затем положить их в каталог клиента.

### Протокол агента

1. Скачай два файла skill с raw GitHub (ссылки выше) или из URL репозитория
   в команде. Клон всего репозитория для skill **не** делай. Клон допустим
   только если скачивание не удалось.
2. Прочитай скачанный `SKILL.md`.
3. Определи **текущий** клиент: Cursor, DSH, Claude Code или Codex. Если неясно —
   спроси один раз.
4. Спроси, куда класть: **проект** (текущий workspace) или **глобально**. Не выбирай
   сам, если пользователь путь не назвал.
5. Запиши `SKILL.md` и `reference.md` в каталог этого клиента. Другие skills
   не затирай. Перезаписывай только каталог `cfsmcp2`.
6. Проверь, что целевой `SKILL.md` на месте. Кратко скажи клиент и путь.

Workspace — клон cfsmcp2: в Cursor skill уже лежит в `.cursor/skills/cfsmcp2/`.
Для DSH, Claude Code и Codex всё равно скопируй файлы в каталог этого клиента,
если skill нужен именно там.

### Куда класть

| Клиент | Проект | Глобально |
|--------|--------|-----------|
| **Cursor** | `<workspace>/.cursor/skills/cfsmcp2/` | `~/.cursor/skills/cfsmcp2/` (Windows: `%USERPROFILE%\.cursor\skills\cfsmcp2\`) |
| **DSH** | `<workspace>/.dsh/skills/cfsmcp2/` | `~/.dsh/skills/cfsmcp2/` |
| **Claude Code** | `<workspace>/.claude/skills/cfsmcp2/` | `~/.claude/skills/cfsmcp2/` |
| **Codex** | `<workspace>/.agents/skills/cfsmcp2/` | `~/.agents/skills/cfsmcp2/` |

- Cursor: **не** класть в `~/.cursor/skills-cursor/` — служебный каталог.
- DSH также читает `.agents/skills/`; для DSH предпочитай `.dsh/skills/`.
- Codex: канон — `.agents/skills/`. Устаревшие `.codex/skills/` и `~/.codex/skills/`
  используй только если этот клиент явно читает именно их.
- Ставь skill **текущего** клиента, не всех сразу.

### Вручную

Скачай два файла в каталог из таблицы выше. Пример для Cursor в текущий проект
(Windows PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path ".\.cursor\skills\cfsmcp2" | Out-Null
$base = "https://raw.githubusercontent.com/folonsd-ai/cfsmcp2/master/.cursor/skills/cfsmcp2"
Invoke-WebRequest "$base/SKILL.md" -OutFile ".\.cursor\skills\cfsmcp2\SKILL.md"
Invoke-WebRequest "$base/reference.md" -OutFile ".\.cursor\skills\cfsmcp2\reference.md"
```

Linux / macOS: `curl -fsSL` тех же URL в нужный каталог клиента.

### Обновление skill

Повтори команду агенту или скачай те же два файла заново. Новый чат
подхватит обновлённый `SKILL.md`.

### Проверка

- Файл существует: `<каталог-клиента>/cfsmcp2/SKILL.md`
- В новом чате агент может опереться на skill **cfsmcp2** при запросе про
  метаданные 1С через cfsmcp2.
- Для реальных MCP-вызовов сервер всё равно должен быть online (следующий раздел).

### Skill + MCP (полная связка)

1. **Skill** (этот раздел) — как вызывать tools.
2. **MCP-сервер** — [AGENT-INSTALL.md](../../../AGENT-INSTALL.md): Docker, UI,
   контексты `ready`.
3. **MCP в клиенте** — `http://127.0.0.1:8559/mcp/` в `.cursor/mcp.json`.

Команда «всё сразу» агенту — в § «Установить skill».

## Установить MCP-сервер

Skill ≠ работающий MCP. Сервер поднимается отдельно — полный протокол в
[AGENT-INSTALL.md](../../../AGENT-INSTALL.md) в корне репозитория.

Кратко:

1. Docker (по умолчанию), **Windows portable (exe, §4.5)** или native (venv) — см. AGENT-INSTALL.
2. Health: `GET …/api/health` → `{"status":"ok",…}` (Docker/native `:8559`, portable `:8561` по умолчанию — URL из launcher).
3. MCP в клиенте (Cursor — merge, не затирать другие серверы; portable — URL из окна launcher):

```json
{
  "mcpServers": {
    "cfsmcp2": {
      "url": "http://127.0.0.1:8559/mcp/"
    }
  }
}
```

4. UI → добавить сущность → «Точка подключения» / локальный путь → дождаться
   `ready`.
5. LM Studio (`:1234`) — для `semantic_search`; без него работают FTS и карточки.

Команда пользователю для установки сервера:

> Установи cfsmcp2 из `https://github.com/folonsd-ai/cfsmcp2` по `AGENT-INSTALL.md`.

Windows portable без Docker/Python (ZIP с GitHub Releases репозитория):

> Установи cfsmcp2 portable для Windows из `https://github.com/folonsd-ai/cfsmcp2` по `AGENT-INSTALL.md` §4.5.

С каталогом установки (если путь не в команде — агент спросит один раз):

> Установи cfsmcp2 portable для Windows из `https://github.com/folonsd-ai/cfsmcp2` в `D:\tools\cfsmcp2` по `AGENT-INSTALL.md` §4.5.

## Preflight перед работой с tools

1. MCP подключён и health OK.
2. `list_contexts` — только **enabled + ready** (если пользователь **не** назвал
   контекст).
3. Смотреть `profile` в ответе:
   - `source_mode=report` или `lean=true` / `bsl=false` — **нет** BSL, call graph,
     СКД, help из dump.
   - `source_mode=dump` + `bsl=true` — полный набор code-tools.
4. При сомнении в актуальности индекса: `get_indexing_status` → `index_stale`.

## Scoping контекста (обязательно)

- Строку контекста из запроса пользователя передать **как есть, один раз**;
  из ответа cfsmcp2 копировать только **`effective_context`** / **`hit.context`**
  / **`contexts`** из JSON — **не** пересобирать CamelCase.
- `list_contexts` — когда контекст неизвестен или tool вернул `unknown`/`ambiguous`.
- **Не** повторять запрос по всем контекстам (fan-out).
- `get_*` tools — имя **одной** сущности, **никогда** `tag:…`.
- Поиск по группе тегов — только `context=tag:Имя` в **search**-tools и только
  если пользователь просил группу.
- `context` в `get_*` бери из поля `context` hit'а, не подставляй другое имя.

## Workflow

```
[контекст неизвестен]  list_contexts | list_context_groups → одно имя
[контекст известен]    сразу search/get в этом имени

search_metadata (FTS) → при слабом результате semantic_search
  → get_object | get_object_dossier (detail_level=L2 по умолчанию)
  → find_usages | trace_impact (summary=true; expand=paths при необходимости)
```

Остановись, когда ответ получен — не строй длинную цепочку без нужды.

## Маршруты по типу задачи

| Задача | Маршрут |
|--------|---------|
| Найти объект по имени | `search_metadata` → `get_object` |
| Смысл / синоним / «похожее» | `semantic_search` (если LM Studio online) |
| Точный идентификатор, FTS промах | retry без `literal`, или `literal=true` **с** `path_prefix` объекта |
| После корня документа/справочника | `search_under(parent_path=…)` или `path_prefix` |
| UUID из XML | `find_by_guid` (только dump) |
| Обязательность поля | `get_required_fields` |
| Связи / кто ссылается | `find_usages` (summary) → `get_links` |
| Impact по метаданным | `trace_impact` — type, movements, based_on, composition |
| Цепочка вызовов BSL | `trace_call_chain` (не путать с impact) |
| JOIN-путь между объектами | `get_query_path(source, target)` |
| Разница двух объектов | `compare_objects` |
| How-to / справка | `helpsearch` → `get_object` по `props.owner` |
| BSL: найти процедуру | `find_methods` → `get_method` |
| BSL: текст в модуле | `find_code_references(identifier, parent_path=модуль)` |
| Список модулей | `list_code_modules(q=…)` — **q обязателен**, ≥2 символа |
| СКД | `get_skd`; при `skd_hint` в search — вызвать по кандидату |
| Формы | `search_forms` → `get_object` на путь формы |

Полная таблица 26 tools — [reference.md](reference.md).

## Поиск: правила

- **FTS первым** для точных имён; `semantic_search` — если FTS пустой/слабый
  или запрос на естественном языке.
- `literal=true` — **только** один идентификатор (без пробелов) **и** конкретный
  `path_prefix` / `parent_path` объекта. Не на фразу, не на корень коллекции
  (`Документы`, `ОбщиеМодули`, …) → refused (`too_broad`).
- `find_methods` / `find_code_references`: корень коллекции как `parent_path` →
  `parent_too_broad`. Сначала сузь до модуля или объекта из prior hit.
- `compact=true` на search-tools; `get_object` / dossier — L2 default (attrs+ТЧ+
  movements); L0 только для полного `props`.
- Читай поле `comment` в hit'ах — там часто бизнес-правила.

## BSL и профиль ingest

- Code-tools (`find_methods`, `get_method`, `trace_call_chain`, …) — только
  **dump** с `bsl=true` в профиле.
- `get_method` / `find_code_references` при `index_stale` читают `.bsl` с диска.
- `trace_call_chain` — BFS по BSL `calls`; для регистров/d movements →
  `trace_impact` / `find_usages(link_type=movements)`.
- Если chain пуст — следуй `hint` / `next_tool` в ответе (обычно `trace_impact`).

## Чего НЕ делать

- Fan-out одного запроса по всем контекстам из `list_contexts`.
- `literal=true` на естественной фразе или без сужения path.
- `get_*` с `tag:…`.
- `trace_call_chain` вместо `trace_impact` для движений регистров.
- `find_methods` / BSL-tools в контексте `report` или `lean`.
- Искать «сколько документов в базе» — это livedata1c, не cfsmcp2.
- Чинить offline LM Studio правкой исходников cfsmcp2.

## Дополнительно

- Установка сервера: [AGENT-INSTALL.md](../../../AGENT-INSTALL.md)
- Архитектура и workflow: [ARCHITECTURE.md](../../../ARCHITECTURE.md) §6
- Tools (детали): [reference.md](reference.md)
