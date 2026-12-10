# Как редактировать курс

Курс — обычный Git-репозиторий с Markdown. Правки можно делать локально в Cursor/VS Code или прямо на GitHub.

## Быстрая правка на GitHub (из браузера)

1. Откройте нужный файл (например `01_Linux/README.md`).
2. Нажмите иконку карандаша **Edit**.
3. Внесите изменения.
4. Внизу: **Commit changes** → короткое сообщение (`fix(linux): clarify auditd rules`).
5. Commit напрямую в `main` (для личных правок) или через Pull Request (если работаете с копией/форком).

## Локальная работа (рекомендуется для больших правок)

```bash
git clone https://github.com/<USERNAME>/sre-appsec-course.git
cd sre-appsec-course
# правки в Cursor...
git add -A
git status
git commit -m "docs(haproxy): add drain lab notes"
git push
```

## Структура модулей

Каждый модуль живёт в своей папке и содержит `README.md`:

```text
NN_Topic/README.md   ← теория, команды, лабы, чеклист
labs/                ← compose, конфиги, setup
resources/           ← план, глоссарий, шпаргалки
```

Правило: **не раздувайте корневой README** — добавляйте глубину в модуль.

## Сообщения коммитов

Формат (желательно):

```text
docs(module): short description
lab(haproxy): add keepalived sketch
fix(networks): correct TLS handshake steps
chore: update weekly plan
```

`module` примеры: `linux`, `networks`, `haproxy`, `docker`, `sre`, `appsec`, `interview`.

## Чего не коммитить

- Секреты, `.env`, private keys, реальные токены Jira/GitLab
- Дампы БД, большие бинарники, персональный `lab-journal/` с prod-данными
- См. `.gitignore`

Для примеров используйте плейсхолдеры: `change-me`, `labpass`, `replace-with-long-random`.

## Предложения улучшений (для других)

1. Fork → ветка `feat/...` или `docs/...`
2. Pull Request с кратким «что / зачем»
3. Для фактических ошибок — issue с путём к файлу и цитатой

## Локальный предпросмотр

Дополнительный генератор сайта не обязателен: GitHub сам рендерит Markdown.  
Опционально позже: GitHub Pages / MkDocs / Quarto — отдельным шагом.
