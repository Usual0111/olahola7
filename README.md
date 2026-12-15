# Cashsugar — макет

Статичный макет каталога заданий с выплатами. Главный файл — `cashsugar.html`.
Публичная папка для деплоя — `public/` (в ней `index.html` — копия макета).

## Деплой на Vercel

Способ 1 — через GitHub (рекомендуется):
1. Зайдите на vercel.com → **Add New… → Project** → импортируйте этот репозиторий.
2. Фреймворк: Other, Build command: пусто, Output directory: `public` (подхватится из `vercel.json`).
3. **Deploy**. Каждые 5 минут после push в `main` Vercel подтянет изменения автоматически (если git-интеграция не сработала — нажмите Redeploy в дашборде).

Способ 2 — из терминала (нужен аккаунт Vercel):
```bash
npm i -g vercel   # или используйте npx без установки
vercel            # первый раз: логин и привязка проекта
vercel --prod     # публикация продакшена
```

Либо готовая команда в проекте:
```bash
npm run deploy    # копирует cashsugar.html в public/index.html и публикует прод
```

## Важно про синхронизацию

`public/index.html` — это копия `cashsugar.html`. После любой правки макета выполняйте:
```bash
npm run sync      # cp cashsugar.html public/index.html
```
и коммитьте обе версии. Команды `dev` и `deploy` делают это автоматически.

## Локальный предпросмотр
```bash
npm run dev       # откроет http://localhost:3000
```

## Структура
- `cashsugar.html` — главный файл макета (править здесь)
- `public/index.html` — копия для деплоя
- `vercel.json` — конфиг Vercel (outputDirectory, rewrites /tasks и /business, заголовки кэша)
- `.github/workflows/deploy.yml` — запасной деплой на GitHub Pages (выключен, см. ниже)

### GitHub Pages (не используется)
Workflow оставлен как запасной вариант. По умолчанию он выключен (`if: false`),
чтобы не конфликтовать с Vercel. Чтобы включить: измените условие в файле workflow
и в настройках репозитория включите Pages → Source: GitHub Actions.
