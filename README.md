# olahola7
# Деплой

Сайт статичный, собирать нечего. Публичная папка — `public/`.

## GitHub Pages (бесплатно)
1. В настройках репозитория: Settings → Pages → Source: «Deploy from a branch», ветка `main`, папка `/docs`.
2. Скопируйте `public/index.html` в `docs/index.html` (или включите GitHub Action ниже).

## Vercel (рекомендуется для быстрых превью по ссылке)
1. Зайдите на vercel.com → New Project → импортируйте этот репозиторий.
2. Фреймворк определится сам (конфиг `vercel.json` уже лежит), кнопка Deploy.

## Netlify
1. netlify.com → Add new site → Import from Git.
2. Build command оставить пустым, publish directory: `public` (прописано в `netlify.toml`).

## Render (статический хостинг)
Конфиг `render.yaml` готов: New + → Blueprint → выбрать репозиторий.

## Локальный предпросмотр
```bash
npm run dev   # откроет http://localhost:3000
```

## Важно
`cashsugar.html` — главный файл макета. `public/index.html` — его копия для деплоя.
После любой правки макета выполняйте: `cp cashsugar.html public/index.html` и коммитьте обе версии.
