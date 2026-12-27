# Привет, я Григорий — вайб-кодер-разработчик 👋⚡

Кодю вайбом: беру бриф, веду ИИ-агента (ZCode · Codex) по шагам — и довожу до настоящего релиза: тесты, Docker, живой сайт, публикация. Агент печатает код — я держу вайб, требования и приёмку результата.

> 📌 **Полная версия портфолио** — задача → что сделал → демо по каждому из 18 проектов: **[portfolio.md](portfolio.md)**

![Python](https://img.shields.io/badge/Python-stdlib%20%7C%20Flask-3776AB?logo=python&logoColor=white)
![Frontend](https://img.shields.io/badge/HTML%2FCSS%2FJS-no%20build%2C%20no%20deps-E34F26?logo=html5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-healthcheck%20in%20every%20repo-2496ED?logo=docker&logoColor=white)
![AI Agents](https://img.shields.io/badge/AI%20agents-ZCode%20%7C%20Codex-8A2BE2?logo=github&logoColor=white)

## 🌀 Мой вайб-цикл

**бриф → задача агенту → итерации → независимая проверка → Docker → публикация**

- 🤖 Агент генерирует — я формулирую требования и границы («что не делать»), правлю по замечаниям проверяющего
- 🧪 Верю только проверкам: сценарии из брифа, граничные случаи, unittest до 165 тестов на проект, независимая перепроверка «другими средствами», stranger-test
- 📸 В каждом README — журнал проверок «ожидание → факт» и скриншоты состояний
- 🐳 18 публичных репозиториев — каждый поднимается одной командой: `docker compose up -d --build`

**Стек:** Python (stdlib / Flask) · HTML/CSS/JS без сборки · SQLite · Docker Compose · Git (revert, метки релизов) · Netlify · Vercel · VK API · Web3Forms · MCP · Agent Skills

## 🌐 Живые демо — открывай по ссылке

| Проект | Демо |
|---|---|
| 🚲 Веломастерская «Круг» v2 — калькулятор услуг, заявка письмом владельцу, тёмная тема | **[krug-velo-v2.vercel.app](https://krug-velo-v2.vercel.app/)** |
| 🚲 Веломастерская «Круг» v1 — расчёт стоимости, заявка с проверкой полей | **[krug-velomasterskaya.netlify.app](https://krug-velomasterskaya.netlify.app)** |

## 🛠 Проекты

**Веб-инструменты — один HTML-файл, без зависимостей**

- [dashboard-rental-bookings](https://github.com/GregoryTver/dashboard-rental-bookings) — дашборд броней проката: совместные фильтры, 4 показателя, график, 4 CSV-экспорта
- [calculator-photo-shoot](https://github.com/GregoryTver/calculator-photo-shoot) — калькулятор стоимости фотосъёмки: живой расчёт + готовый ответ клиенту
- [generator-utm-links](https://github.com/GregoryTver/generator-utm-links) — UTM-ссылки для рассылок: пресеты, кириллица, защита от двойных меток
- [navigator-library-reader](https://github.com/GregoryTver/navigator-library-reader) — навигатор читателя библиотеки: 4 ситуации → инструкция из 20 разделов с автосвязками
- [trainer-hotel-front-desk](https://github.com/GregoryTver/trainer-hotel-front-desk) — тренажёр стойки отеля: 3 сцены, разбор по пунктам регламента

**Сервисы на Python**

- [ai-request-classifier](https://github.com/GregoryTver/ai-request-classifier) — заявки студии с классификацией нейросетью: сначала SQLite, потом модель, дневные лимиты, 165 тестов
- [report-shelter-stock](https://github.com/GregoryTver/report-shelter-stock) — CLI-валидатор склада приюта + HTML-отчёт к закупке с независимой перепроверкой
- [organizer-field-files](https://github.com/GregoryTver/organizer-field-files) — раскладка материалов экспедиции: идемпотентно, без дублей, отчёт по каждому прогону
- [plan-day-release-practice](https://github.com/GregoryTver/plan-day-release-practice) — полный релизный цикл: 3 бага → независимая проверка → фиксы → revert → метки v0-start / v1-ready
- [kontur-portal](https://github.com/GregoryTver/kontur-portal) — клиентский портал: заявки, статусы, переписка, своя регистрация с одноразовыми кодами
- [vk-post-generator](https://github.com/GregoryTver/vk-post-generator) — генератор постов с публикацией в VK: токен только на сервере, живой тест публикации
- [ai-digest](https://github.com/GregoryTver/ai-digest) — подборка о нейросетях: 10 карточек, живой поиск, контент из `content.json`

**Вайб с ИИ-агентами**

- [mcp-yandex-disk](https://github.com/GregoryTver/mcp-yandex-disk) — MCP-сервер Яндекс Диска в агенте: stdio + OAuth, без платной подписки
- [skill-weekly-review](https://github.com/GregoryTver/skill-weekly-review) — агентный навык «Пятничный обзор»: шаблон + образец, два проверенных цикла
- [posts-from-brief](https://github.com/GregoryTver/posts-from-brief) — конвейер из 3 субагентов (аналитик → автор → проверяющий), доступ только на чтение
- [proposal-rental-microphones](https://github.com/GregoryTver/proposal-rental-microphones) — КП из письма клиента: черновик без цен → финал с помеченными предположениями

---

💡 Учебные проекты — с настоящей инженерной дисциплиной: брифы, приёмка, тесты, Docker и живые релизы.
