# acs-skills — дом скиллов stream

Единственный источник скиллов. Правка — только через PR в этот репо. Хаб stream сверяется с ним раз в 10 минут (`skill_get`, `skills_list` отдают те же тексты), машины ставят скиллы как плагины Claude Code.

## Установка и обновление на машине

```
/plugin marketplace add socaseinpoint/acs-skills
/plugin install acs-core@acs-skills
/plugin install acs-flow@acs-skills
/plugin marketplace update acs-skills
```

## Темы (плагины)

| Плагин | Скиллы | О чём |
|---|---|---|
| acs-core | acs-rules | ядро правил: слова SC, план и «да», чат, как вести задачу, проблемы; оглавление тем |
| acs-flow | acs-verify, acs-plane, acs-releases | сдача и проверка, карточки и память, релизы и «О проекте» |
| acs-workplace | acs-desk, acs-panel, acs-guests | браузер и стенды, элементы панели, гости |
| acs-lead | acs-lead | скилл ведущего проекта |
| acs-writing | asd-ste100-ru | простой технический русский |

## Как править

1. Скилл — `plugins/<плагин>/skills/<имя>/SKILL.md`; `name` во frontmatter равен имени папки, `description` обязателен.
2. Новый скилл — папка в нужном плагине; новая тема — новый плагин и строка в `.claude-plugin/marketplace.json`.
3. Тексты пишем простым русским (скилл `asd-ste100-ru`).
