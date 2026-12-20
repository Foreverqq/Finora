![Finora. Личные финансы для Windows](media/finora.svg)

<p align="center">
  Планируйте расходы и смотрите, сколько денег останется к концу месяца.
</p>

<p align="center">
  <a href="https://github.com/Foreverqq/Finora/releases/download/v1.1.0/Finora-Setup-1.1.0.exe"><img src="media/setup.svg" width="252" alt="Скачать установщик Finora для Windows x64 в формате EXE"></a>
  &nbsp;
  <a href="https://github.com/Foreverqq/Finora/releases/download/v1.1.0/Finora-Portable-1.1.0.zip"><img src="media/portable.svg" width="252" alt="Скачать Finora Portable для Windows x64 в формате ZIP"></a>
</p>

<p align="center">
  <a href="https://github.com/Foreverqq/Finora/releases/tag/v1.1.0">Версия 1.1.0</a> &nbsp;·&nbsp; Windows x64 &nbsp;·&nbsp; Офлайн
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/overview-dark.png">
  <img src="media/overview-light.png" alt="Обзор Finora. График баланса, расходы по категориям, последние операции и ближайшие платежи">
</picture>

## Как начать

**Установка на компьютер.** Запустите [установщик](https://github.com/Foreverqq/Finora/releases/download/v1.1.0/Finora-Setup-1.1.0.exe), выберите папку и нажмите «Установить». При первом запуске выберите валюту, назовите первый счёт и укажите начальный остаток.

**Запуск с флешки.** Распакуйте [архив Portable](https://github.com/Foreverqq/Finora/releases/download/v1.1.0/Finora-Portable-1.1.0.zip) целиком в папку с правом записи. Откройте `Finora.exe` из папки `Finora Portable`. Для переноса на другой компьютер скопируйте всю папку вместе с `Data`.

> **Хотите сначала попробовать?** Нажмите «Посмотреть демоверсию» на приветственном экране или в настройках. В отдельном профиле уже есть операции за полгода. Добавьте расход и посмотрите, как изменится баланс. При выходе изменения в демо сбросятся.

## Возможности Finora

**Операции и аналитика.** Найдите покупку по комментарию, отфильтруйте операции по счёту и периоду или сравните расходы за полгода. Список операций можно сохранить в Excel или PDF.

<p align="center">
  <a href="media/transactions-light.png"><img width="390" src="media/transactions-light.png" alt="История операций с поиском и фильтрами в светлой теме"></a>
  <a href="media/analytics-dark.png"><img width="390" src="media/analytics-dark.png" alt="График доходов и расходов и диаграмма категорий в тёмной теме"></a>
</p>

**Бюджеты и цели.** Установите лимит на кафе и следите, сколько ещё можно потратить в этом месяце. Для крупной покупки укажите сумму и срок, а затем отмечайте пополнения.

<p align="center">
  <a href="media/budgets-dark.png"><img width="390" src="media/budgets-dark.png" alt="Месячные лимиты по категориям и сумма перерасхода на кафе"></a>
  <a href="media/goals-light.png"><img width="390" src="media/goals-light.png" alt="Прогресс накоплений на путешествие и ноутбук"></a>
</p>

## Где хранятся данные

Операции хранятся на вашем устройстве в базе SQLite. В настройках можно включить блокировку по PIN-коду и отдельно настроить шифрование базы.

Установленная и портативная версии используют разные профили. Для переноса операций создайте резервную копию в настройках и восстановите её в другой версии. **Восстановление заменит текущую базу.**

[Все версии](https://github.com/Foreverqq/Finora/releases) · [Сообщить об ошибке](https://github.com/Foreverqq/Finora/issues/new)
