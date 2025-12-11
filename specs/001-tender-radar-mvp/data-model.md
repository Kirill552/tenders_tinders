# Модель Данных: Tender-Radar MVP

## ER Диаграмма (Концептуальная)

```mermaid
erDiagram
    User ||--o| UserProfile : "has"
    User ||--o{ UserTenderAction : "swipes"
    User ||--o{ Transaction : "makes"
    Tender ||--o{ UserTenderAction : "is_swiped"
```

## Сущности

### 1. User (Пользователи)
Базовая информация о пользователе Telegram.

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | BigInteger (PK) | Telegram User ID (без автоинкремента) |
| `username` | String | @username |
| `full_name` | String | Имя из профиля TG |
| `created_at` | DateTime | Дата первого запуска |
| `is_active` | Boolean | Не заблокировал ли бот |

### 2. UserProfile (Профиль поиска)
Настройки фильтрации для конкретного пользователя.

| Поле | Тип | Описание |
|------|-----|----------|
| `user_id` | BigInteger (PK, FK) | Ссылка на User |
| `inn` | String | ИНН компании (10-12 цифр) |
| `role` | Enum | Роль (Поставщик/Заказчик - для MVP "Поставщик") |
| `keywords` | JSONB | Список ключевых слов/ОКПД2 |
| `region` | String | Код региона или название |
| `updated_at` | DateTime | Время последнего обновления |

### 3. Tender (Тендеры)
Справочник загруженных тендеров (уникальные лоты).

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | Integer (PK) | Внутренний ID |
| `external_id` | String (Unique) | Номер закупки (напр. 0123...) |
| `title` | Text | Заголовок закупки |
| `price` | Decimal | Начальная цена |
| `deadline` | DateTime | Дата окончания подачи |
| `source_link` | String | Ссылка на источник |
| `raw_data` | JSONB | Полный дамп (для AI анализа) |
| `created_at` | DateTime | Когда был спаршен |

### 4. UserTenderAction (История взаимодействия/Стек)
Хранит состояние "свайпов" и служит для формирования ленты (исключает показанные).

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | Integer (PK) |  |
| `user_id` | BigInteger (FK) | Ссылка на User |
| `tender_id` | Integer (FK) | Ссылка на Tender |
| `status` | Enum | `VIEWED` (просмотрен/скипнут), `LIKED` (отложено), `DETAILS_REQUESTED` |
| `created_at` | DateTime | Время действия (для TTL очистки) |

### 5. Transaction (Транзакции)
История платежей за отчеты/подписку.

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | String (PK) | Telegram Payment Charge ID |
| `user_id` | BigInteger (FK) | Кто платил |
| `amount` | Integer | Сумма (в звездах/рублях) |
| `item_type` | Enum | `ONE_TIME_REPORT`, `SUBSCRIPTION` |
| `status` | Enum | `PENDING`, `SUCCESS`, `FAILED` |
| `created_at` | DateTime | Время транзакции |
