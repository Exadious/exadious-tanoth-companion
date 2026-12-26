<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Exadious Tanoth Companion</h1>
  <hr width="85%">
  <p>Управляйте сеансом Tanoth через локальную панель.</p>
  <p>
    <img alt="Runtime Node.js" src="https://img.shields.io/badge/Runtime-Node.js-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Browser Chromium" src="https://img.shields.io/badge/Browser-Chromium-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="CHANGELOG.md">История изменений</a></p>
  <p><a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <strong>Русский</strong></p>
</div>

## О проекте

Игроки могут посмотреть данные персонажа и выбрать действия для автоматизации. Пока сеанс активен, можно просматривать итоги дня и менять приоритеты приключений без повторного входа.

## Возможности

<p align="left">
  <img width="367" src="docs/features/ru/user.svg" alt="Сохранённый сеанс — Используйте локальный сеанс Chromium повторно.">&nbsp;&nbsp; <img width="367" src="docs/features/ru/screen.svg" alt="Панель управления — Запускайте и останавливайте бота в браузере."></p>

<p align="left">
  <img width="367" src="docs/features/ru/list.svg" alt="Персонаж — Проверьте снаряжение, инвентарь и спутников.">&nbsp;&nbsp; <img width="367" src="docs/features/ru/chart.svg" alt="Отчёты за день — Следите за действиями и статистикой."></p>

<p align="left">
  <img width="367" src="docs/features/ru/play.svg" alt="Автоматизация — Настройте приключения, PvP и подземелья.">&nbsp;&nbsp; <img width="367" src="docs/features/ru/globe.svg" alt="Четыре языка — Английский, немецкий, французский и испанский."></p>

> Неофициальный проект сообщества, не связанный с Gameforge или Tanoth. Перед использованием изучите правила игры и условия сервиса. Используйте на свой риск.

## Установка и первый вход

Потребуются Windows 10 или 11, [Node.js](https://nodejs.org/) версии 18 или выше с npm, Git для загрузки, аккаунт Tanoth и интернет.

~~~powershell
git clone https://github.com/Exadious/exadious-tanoth-companion.git
cd exadious-tanoth-companion
npm install
npx playwright install chromium
npm run login
~~~

Войдите в Chromium, выберите сервер и персонажа. Дождитесь полной загрузки игры и нажмите `Enter` в терминале. Сеанс хранится локально в `.browser-profile/`. Данные входа не записываются в настройки.

~~~powershell
npm start
~~~

Откройте <http://127.0.0.1:3210>. Управляйте ботом через панель и оставьте терминал открытым. `Ctrl+C` останавливает сервер. `npm run check` проверяет синтаксис JavaScript.

## Настройка

При первом запуске `config.json` создаётся из [шаблона](config.example.json). Многие параметры можно изменить через панель.

| Параметр | Описание |
| --- | --- |
| `serverUrl` | Адрес сервера Tanoth |
| `dashboardHost` | Локальный адрес панели |
| `dashboardPort` | Порт, по умолчанию 3210 |
| `autoStart` | Запускать бота вместе с сервером |
| `uiLocale` | Язык панели и игры |

Рядом с кнопками запуска и остановки выберите `en-EN` (по умолчанию), `de-DE`, `fr-FR` или `es-ES`.

## Действия и отчёты

Выберите золото или опыт, сложность и резервы золота и кровавых камней. Настройте PvP с противниками ниже уровнем, бесплатные бои на карте и в подземельях и лимиты расхода камней. Работу можно завершать к полуночи. После перезапуска бот ждёт завершения текущих заданий.

Улучшайте характеристики или покупайте предметы для круга призыва. Настройте приоритеты экипировки персонажа и спутников и фильтры продажи по редкости, стоимости и защищённым характеристикам. Пожертвования гильдии учитывают резерв золота, а улучшения за золото — приоритеты и суточные лимиты.

В сворачиваемых разделах видны ресурсы, ранг, слава, зелья, участники гильдии, бонусы, уровни улучшений, оставшееся время и результаты. Статистика дня сохраняется при перезапуске. Discord может сообщать итоги дня, результаты, события инвентаря и гильдии, изменения подключения и ошибки. Настройте пороги и часы тишины.

## Конфиденциальность и устранение ошибок

Не публикуйте следующие локальные файлы и каталоги.

~~~text
.browser-profile/
config.json
.env*
.player-cache.json
.daily-stats.json
.reports.json
*.log
node_modules/
~~~

Если панель недоступна, проверьте сервер и порт. Если нет Chromium, повторите `npx playwright install chromium`. Если сеанс истёк или нет данных игрока, остановите сервер через `Ctrl+C`, повторите `npm run login` и выполните `npm start`.

## Лицензия

Лицензия не предоставлена. Все права сохраняются за правообладателем.

## Участники

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
