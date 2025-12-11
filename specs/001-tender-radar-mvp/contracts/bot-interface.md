# Интерфейс Телеграм Бота: Tender-Radar

## Команды (Commands)

| Команда | Описание | Состояние FSM |
|---------|----------|---------------|
| `/start` | Запуск бота, проверка регистрации. Если нет профиля -> FSM Onboarding. Если есть -> Меню. | `*` -> `Onboarding` / `MainMenu` |
| `/search` | Принудительный запуск поиска тендеров (выдача из стека). | `MainMenu` -> `TenderView` |
| `/profile` | Просмотр и редактирование настроек поиска. | `MainMenu` -> `ProfileView` |
| `/help` | Справка и контакты поддержки. | `*` |

## Машина Состояний (FSM)

### 1. OnboardingSG (Группа состояний регистрации)
- `InputInn`: Ожидание ввода ИНН.
- `InputRegion`: Ожидание выбора региона (кнопки или текст).
- `InputKeywords`: Ожидание ключевых слов.

### 2. TenderFeedSG (Просмотр ленты)
- `Viewing`: Пользователь смотрит карточку. Ожидает Callback (Next/Details).

### 3. PaymentSG (Оплата)
- `Invoice`: Отображение счета. Ожидание `pre_checkout_query` и `successful_payment`.

## Callback Data (Кнопки)

### Навигация по ленте
- `tender:next:{tender_id}`: Пропустить ("Свайп влево").
- `tender:details:{tender_id}`: Запросить детали ("Свайп вправо").

### Оплата
- `pay:report:{tender_id}`: Купить разовый отчет.
- `pay:sub:month`: Купить подписку.

### Профиль
- `profile:edit:inn`: Редактировать ИНН.
- `profile:edit:keywords`: Редактировать ключи.
- `profile:notifications:{on/off}`: Переключить уведомления.
