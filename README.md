# support.erida.ai

Страница за поддръжка с формата за тикети (Salesforce Web-to-Case, org `00DWV00000J1h1b`), в стила на erida.ai.

| Файл | Адрес |
|---|---|
| `index.html` | https://support.erida.ai/ |
| `thank-you/index.html` | https://support.erida.ai/thank-you/ |
| `assets/site.css` | общ стил (цветове и шрифтове като на erida.ai) |
| `assets/` | лого, favicon и снимки, копирани от erida.ai |

- Хостинг: GitHub Pages от това публично repo (Deploy from a branch: `main`, `/ (root)`). Всяка промяна на `main` се публикува автоматично, затова промените първо се правят в отделен клон.
- DNS (GoDaddy, erida.ai): `CNAME support → erida-ai.github.io`. HTTPS е включен.
- reCAPTCHA ключ `Erida_support`. Полетата и скритите полета на формата не бива да се променят, иначе тикетите спират да влизат.
- Тикетите влизат в Erida prod като Case с Origin = Web. Тестов тикет от формата се изтрива след теста.
