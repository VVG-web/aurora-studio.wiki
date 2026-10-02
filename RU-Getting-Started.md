# Быстрый старт

[Wiki](RU-Home) · дальше: [Цикл](RU-The-Cycle)

## Что нужно

- **Python 3.9+** и **git**. У самого движка нет внешних зависимостей (только стандартная библиотека).
- По желанию: `pandoc` (выгрузка в docx/pdf), `beautifulsoup4` + `markdownify` (синк Confluence), `markitdown`, `openpyxl`,
  `pypdf` (офисные документы). Раздел панели **Установка** показывает, чего не хватает и какие команды от этого зависят.
- По желанию: OpenAI-совместимый шлюз LLM для встроенного агента. Всё, что не требует модели, работает без него.

## Установка тремя командами

```bash
git clone https://github.com/<org>/aurora-studio.git
cd aurora-studio
python3 aurora.py new /путь/к/вашему-проекту     # развернуть в новую или существующую папку; ответить на вопросы
python3 aurora.py cockpit                        # открыть локальную панель управления
```

Нет терминала? Дважды щёлкните `start-aurora.command` (macOS) или `start-aurora.bat` (Windows): он проверит Python и git,
предложит поставить недостающее и откроет панель. Без терминала вопросы настройки пропускаются, проект разворачивается со
значениями по умолчанию — доделайте настройку позже: `python3 aurora.py setup <проект>` или в панели.

## Что вы получаете

Папку проекта с **фиксированной раскладкой** (одинаковой во всех проектах Авроры): `Sources/` (зеркала, пишутся только
синком), `Raw/` (неизменяемые доказательства), `AuroraKnowledgeDB/` (карточки), `Artifacts/`, `Deliverables/`,
`Workspaces/` и `.opencode/` с копией движка. Подробности: [INSTALL](https://github.com/VVG-web/aurora-studio/blob/master/docs/INSTALL.md).

## Первые пятнадцать минут

1. **Проверьте готовность.** В панели `kit:doctor` (или `python3 aurora.py doctor <проект>`): он называет, чего не хватает —
   репозитория git, конфига, `AGENTS.md`, секрета, которому не место в git.
2. **Заполните настройки.** `aurora.config.yaml` хранит адреса, пространства, ключи проектов и JQL (он в git); токены — в
   `.env.aurora.local` (он вне git). Образец — `aurora.env.local.example`. См. [INSTALL, разделы 3–4](https://github.com/VVG-web/aurora-studio/blob/master/docs/INSTALL.md).
3. **Откройте проект в панели и нажмите «Обновить базу».** Она синхронизирует зеркала, собирает карточки партиями, пишет
   тезисы, связывает карточки, считает доверие и фиксирует каждый оборот в git. Останавливать можно в любой момент:
   сделанное остаётся годным. → [Цикл](RU-The-Cycle)
4. **Загляните в «Здоровье».** Доля `knowledge`, ошибки линтера, что осталось человеку (`ops:todo`).
5. **Спросите что-нибудь.** Раздел **Спросить** отвечает только по карточкам и ставит ссылку на каждое утверждение. →
   [Спросить базу](RU-Asking-the-Base)

## Куда дальше

| Если вы… | Читайте |
|---|---|
| аналитик, работающий каждый день | [Повседневная работа](RU-Daily-Work), затем [Практика](https://github.com/VVG-web/aurora-studio/blob/master/docs/readme/04-practice.md) |
| настраиваете команду | [Правила команды](https://github.com/VVG-web/aurora-studio/blob/master/docs/readme/03-team-rules.md), [Уход за базой](https://github.com/VVG-web/aurora-studio/blob/master/docs/readme/05-gardening.md) |
| подключаете Confluence и Jira | [Источники и зеркала](RU-Sources-and-Mirrors) |
| подключаете LLM | [Агент](RU-The-Agent) |

---
_Эта wiki собирается из папки [`wiki/`](https://github.com/VVG-web/aurora-studio/tree/master/wiki) репозитория — правьте страницы там, изменения, сделанные здесь, будут перезаписаны._ · [Home](Home)
