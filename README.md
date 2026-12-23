# Numbr landing

Лендинг Telegram-сервиса для голосового учёта расходов. Astro 7, без клиентского фреймворка.

```bash
npm install
npm run dev
npm run check
npm run build
```

## Структура

| Путь | Назначение |
|---|---|
| `src/config/product.ts` | Название, ссылки, SEO-тексты и примеры расходов |
| `src/components/` | Секции и общие элементы лендинга |
| `src/layouts/` | Основной и документный HTML-каркас |
| `src/pages/` | Главная, политика конфиденциальности и условия |
| `src/styles/global.css` | Дизайн-система и адаптивность |

## Публикация

Лендинг работает на https://numbr.siteseven.io/. Старый домен numbr.siteseven.by возвращает 301 на основной домен с сохранением пути и параметров запроса. Кнопки ведут на /go, где Caddy отвечает редиректом 302 на https://t.me/numbr_ai_bot?startapp. Адреса canonical, Open Graph и sitemap используют SITE_URL из окружения сборки либо основной домен.

На сервере hb статика из dist хранится в /srv/numbr-landing/releases/<версия>. Символическая ссылка /srv/numbr-landing/current указывает на активную версию. Блок deploy/Caddyfile входит в общий /etc/caddy/Caddyfile на сервере. При обновлении статики достаточно переключить ссылку на новый каталог.
