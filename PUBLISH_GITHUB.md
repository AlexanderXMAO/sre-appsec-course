# Публикация курса на GitHub

Этот каталог (`Курс_SRE_AppSec`) — **корень будущего репозитория**.  
Не публикуйте всю папку `Текучка` (там посторонние docx/rar).

Рекомендуемое имя репо: `sre-appsec-course`

---

## 1. Один раз установить инструменты (Windows)

### Git

1. Скачайте: https://git-scm.com/download/win  
2. Установите с опциями по умолчанию (PATH = Git from the command line).  
3. Откройте **новый** PowerShell и проверьте:

```powershell
git --version
```

### GitHub CLI (удобно, но не обязательно)

1. Скачайте: https://cli.github.com/  
2. Войдите:

```powershell
gh auth login
```

Выберите: GitHub.com → HTTPS → Login with browser.

---

## 2. Создать репозиторий на GitHub

### Вариант A — через сайт

1. https://github.com/new  
2. Repository name: `sre-appsec-course`  
3. Description: `SRE + AppSec self-study course (6 months, Senior track)`  
4. **Public** (для портфолио) или Private → потом Settings → Change visibility  
5. **Не** добавляйте README/License на сайте (они уже есть локально)  
6. Create repository

### Вариант B — через `gh`

```powershell
cd "C:\Users\Александр\Documents\Cursor\Текучка\Курс_SRE_AppSec"
gh repo create sre-appsec-course --public --source=. --remote=origin --push
```

Если `--push` сразу не нужен — создайте без push и выполните шаг 3.

---

## 3. Первый push из этой папки

В PowerShell:

```powershell
cd "C:\Users\Александр\Documents\Cursor\Текучка\Курс_SRE_AppSec"

git init -b main
git add -A
git status
git commit -m "docs: initial SRE + AppSec senior course"

# замените USERNAME на свой GitHub login
git remote add origin https://github.com/USERNAME/sre-appsec-course.git
git push -u origin main
```

Если Git спросит имя/email (один раз на машину):

```powershell
git config --global user.name "Ваше Имя"
git config --global user.email "you@example.com"
```

---

## 4. Проверка портфолио-ссылки

Откройте:

`https://github.com/USERNAME/sre-appsec-course`

Должны быть видны:
- корневой `README.md` с картой модулей  
- папки `01_Linux`, `02b_LoadBalancing_HAProxy`, …  
- `LICENSE`, `CONTRIBUTING.md`

Добавьте ссылку в резюме / LinkedIn / HH:

> Self-paced SRE + AppSec course (Linux, HAProxy, Docker, SLO, AppSec, CI/CD) — GitHub: …

---

## 5. Как редактировать «всегда под рукой»

| Способ | Когда |
|--------|-------|
| GitHub web editor | Мелкие правки с телефона/планшета |
| Cursor: Open Folder → этот каталог | Основная работа |
| `git pull` перед работой на другом ПК | Синхронизация |

Подробности: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## 6. Перед тем как сделать репо публичным

Чеклист:
- [ ] В истории нет `.env`, ключей, паролей (`git log` / поиск `password`, `token`, `BEGIN OPENSSH`)
- [ ] В примерах только `labpass` / `change-me`
- [ ] В README указано, что сканирование — только своих стендов
- [ ] License вас устраивает (сейчас MIT)

Если секрет уже попал в commit — недостаточно удалить файл в новом коммите; нужна очистка истории или revoke секрета + новый репозиторий.

---

## 7. Опционально позже

- GitHub Pages / MkDocs — сайт-оглавление  
- Topics на репо: `sre`, `devops`, `appsec`, `haproxy`, `docker`, `linux`  
- Pin репозитория на профиле GitHub  
- Releases: `v0.1-course-skeleton`, `v1.0-complete`  

GitLab в этом курсе изучается как **инструмент CI/CD**, отдельный учебный проект; дом курса — GitHub.
