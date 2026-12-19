# AI Sales Assistant

**English** | [Русский](#русский)

A chat assistant for small businesses. It answers customers' questions about courses and services, shows a catalog and leads them to a payment link. It is built with React, TypeScript and the Google Gemini API. The interface is in Kazakh, and the assistant is instructed to reply in the customer's language, Kazakh or Russian.

> **Status:** early demo. Please read [Limitations](#limitations) before using it with real customers.

## Features

- Chat with an AI sales consultant powered by Gemini
- Catalog of courses and services with prices and durations
- Purchase window with a Kaspi payment link
- Opens as a regular web page or inside Telegram as a Mini App
- Products, texts and links are kept in one file: `constants.ts`

## Quick start

You need [Node.js](https://nodejs.org/) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Saule22/AI-Sales-Assistant.git
cd AI-Sales-Assistant
npm install
```

Create a file named `.env.local` in the project folder:

```
GEMINI_API_KEY=your_key_here
```

Start the app and open http://localhost:3000:

```bash
npm run dev
```

## Make it yours

Edit `constants.ts`:

| What | Where |
|---|---|
| Assistant name | `BOT_NAME` |
| WhatsApp, Telegram and Instagram links | `WHATSAPP_LINK`, `TELEGRAM_LINK`, `INSTAGRAM_LINK` |
| Products, prices and payment links | `PRODUCTS` |
| Sales phrases | `generateSalesInfo` |
| Assistant behavior | `SYSTEM_INSTRUCTION` |

Set `keywords` for each product: the app uses them to recognize which product is being discussed. Products and prices are also mentioned in `generateSalesInfo` and `SYSTEM_INSTRUCTION`, so update them there too.

## Limitations

- **API key:** the key is built into the browser code. Run the app locally, or move the Gemini calls to a server before publishing it.
- **Payments are not verified:** when a customer writes that they have paid, the app only replies that the payment will be checked. Check it yourself.
- **Payment links:** `kaspiLink` points to the author's account. Replace it with your own before use.
- **Voice input is a demo:** the recording is not transcribed. A sample question is sent instead.

## Roadmap

- [ ] Move the Gemini calls to a server
- [ ] Real voice transcription
- [ ] Payment verification
- [ ] Separate file with sample products

## Contributing

Found a bug or have an idea? Open an [issue](https://github.com/Saule22/AI-Sales-Assistant/issues). Pull requests are welcome.

## License

[MIT](LICENSE)

## Author

Saule Uteulieva, Saule Ai Media · [Instagram](https://www.instagram.com/saule__abisheva/) · [Telegram](https://t.me/sauleu)

---

# Русский

Чат-ассистент для малого бизнеса. Он отвечает на вопросы клиентов о курсах и услугах, показывает каталог и подводит к ссылке на оплату. Сделан на React, TypeScript и Google Gemini API. Интерфейс на казахском, а ассистент настроен отвечать на языке клиента: казахском или русском.

> **Статус:** ранняя демоверсия. Перед работой с реальными клиентами прочитайте раздел [«Ограничения»](#ограничения).

## Возможности

- Чат с AI-консультантом по продажам на базе Gemini
- Каталог курсов и услуг с ценами и сроками
- Окно покупки со ссылкой на оплату через Kaspi
- Работает как обычный сайт или внутри Telegram как Mini App
- Товары, тексты и ссылки собраны в одном файле: `constants.ts`

## Быстрый старт

Понадобятся [Node.js](https://nodejs.org/) и [ключ Gemini API](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Saule22/AI-Sales-Assistant.git
cd AI-Sales-Assistant
npm install
```

Создайте в папке проекта файл `.env.local`:

```
GEMINI_API_KEY=ваш_ключ
```

Запустите приложение и откройте http://localhost:3000:

```bash
npm run dev
```

## Как настроить под себя

Отредактируйте `constants.ts`:

| Что | Где |
|---|---|
| Имя ассистента | `BOT_NAME` |
| Ссылки на WhatsApp, Telegram и Instagram | `WHATSAPP_LINK`, `TELEGRAM_LINK`, `INSTAGRAM_LINK` |
| Товары, цены и ссылки на оплату | `PRODUCTS` |
| Фразы для продаж | `generateSalesInfo` |
| Поведение ассистента | `SYSTEM_INSTRUCTION` |

Для каждого товара задайте `keywords`: по ним приложение понимает, о каком товаре идёт речь. Товары и цены упоминаются ещё в `generateSalesInfo` и `SYSTEM_INSTRUCTION`, поэтому обновите их и там.

## Ограничения

- **Ключ API:** он попадает в код, который загружается в браузер. Запускайте приложение локально или перенесите запросы к Gemini на сервер, прежде чем публиковать сайт.
- **Оплата не проверяется:** если клиент напишет, что оплатил, приложение только ответит, что оплату проверят. Проверяйте поступление сами.
- **Ссылки на оплату:** `kaspiLink` ведёт на счёт автора. Перед использованием замените её своей.
- **Голосовой ввод пока демонстрационный:** запись не расшифровывается, вместо неё отправляется готовый вопрос.

## Планы

- [ ] Перенести запросы к Gemini на сервер
- [ ] Настоящая расшифровка голоса
- [ ] Проверка оплаты
- [ ] Отдельный файл с примерами товаров

## Участие в проекте

Нашли ошибку или есть идея? Создайте [issue](https://github.com/Saule22/AI-Sales-Assistant/issues). Pull requests приветствуются.

## Лицензия

[MIT](LICENSE)
