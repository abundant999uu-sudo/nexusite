# nexus — Roblox FTAP

Статический сайт: главная, тарифы, оплата через Telegram. Работает на GitHub Pages без сервера.

## Как выложить на GitHub Pages

1. Создайте на GitHub новый пустой репозиторий (например, `nexus`).
2. В папке проекта выполните:

```bash
git remote add origin https://github.com/ВАШ_ЛОГИН/nexus.git
git push -u origin main
```

3. Откройте репозиторий → **Settings** → **Pages**.
4. В разделе **Build and deployment** выберите **Source: Deploy from a branch**, ветку **main** и папку **/(root)**. Нажмите **Save**.
5. Через 1–2 минуты сайт откроется по адресу `https://ВАШ_ЛОГИН.github.io/nexus/`.

## Что внутри

- `index.html` — главная страница, тарифы, модалка «Оплатить в Telegram».
- `css/`, `js/`, `images/`, `fonts/` — оформление и картинки.
- `_headers` — заголовки безопасности для Netlify и Cloudflare Pages.

## Локальный просмотр

Открыть `index.html` в браузере или запустить любой статический сервер.

## Безопасность

- GitHub Pages отдаёт сайт по HTTPS. В настройках репозитория включите **Enforce HTTPS**.
- На странице включены CSP (запрет чужих скриптов и фреймов) и Referrer-Policy.
- Внешние ссылки открываются с `rel="noopener noreferrer"`.
- Файл `_headers` добавляет заголовки безопасности на Netlify и Cloudflare Pages (GitHub Pages его не использует, там CSP задан в `<meta>`).
- В репозитории нет паролей, ключей и токенов.

Аккаунтов и капчи нет: оплата и выдача доступа идут через Telegram.
