# support.erida.ai

Статичен сайт с формата за тикети (Salesforce Web-to-Case, org `00DWV00000J1h1b`).

| Файл | Адрес |
|---|---|
| `index.html` | https://support.erida.ai/ |
| `thank-you/index.html` | https://support.erida.ai/thank-you/ |

- Хостинг: GitHub Pages от това публично repo (Deploy from a branch: `main`, `/ (root)`). Всяка промяна на `main` се публикува автоматично. Документацията на тикет системата е в private repo erida-ai/ticket-system.
- DNS (GoDaddy, erida.ai): `CNAME support → erida-ai.github.io`.
- reCAPTCHA ключ `Erida_support`. Ако в Google reCAPTCHA конзолата е разрешен `erida.ai`, поддомейните са включени автоматично.
- Тикетите влизат в Erida prod като Case с Origin = Web. Тестов тикет от формата се изтрива след теста.
