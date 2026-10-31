
```markdown
# 📊 Контракты API модуля А-134 (Frontend Integration)

Этот документ описывает все эндпоинты для получения данных от ML-модуля анализа аномалий дороги А-134. Все данные предварительно импортированы в базу Turso и строго соответствуют Pydantic-моделям в `contract/models.py`.

**Базовый URL:** `http://localhost:8000`  
**Префикс всех эндпоинтов:** `/api/v1/a134`  
**Формат ответов:** JSON  
**Кодировка:** UTF-8  
**Автор:** @Lexandrine  
**Версия:** 1.0

---

## 🗺️ 1. Получение списка датчиков

**`GET /api/v1/a134/sensors`**

Возвращает массив всех активных датчиков на участке А-134 с их географическими координатами и направлениями движения. Используется для отрисовки карты и формирования выпадающих списков фильтрации.

### 📥 Query-параметры

Параметры отсутствуют — возвращаются все датчики участка.

### 📤 Успешный ответ (Response 200 JSON)

```json
[
  {
    "id": "a134-km12",
    "name": "Датчик 12 км",
    "km": 12.5,
    "lat": 51.6607,
    "lon": 39.2003,
    "directions": {
      "direct": "на Воронеж",
      "reverse": "из Воронежа"
    }
  },
  {
    "id": "a134-km15",
    "name": "Датчик 15 км",
    "km": 15.0,
    "lat": 51.6710,
    "lon": 39.2150,
    "directions": {
      "direct": "на Воронеж",
      "reverse": "из Воронежа"
    }
  }
]
```

### 📋 Описание полей

| Поле | Тип | Описание |
| :--- | :---: | :--- |
| `id` | `string` | Уникальный идентификатор датчика (формат: `a134-<идентификатор>`) |
| `name` | `string` | Человеко-читаемое название датчика |
| `km` | `float` | Километраж участка (≥ 0) |
| `lat` | `float` | Широта (от -90 до 90) |
| `lon` | `float` | Долгота (от -180 до 180) |
| `directions.direct` | `string` | Название прямого направления |
| `directions.reverse` | `string` | Название обратного направления |

### 🧪 Пример запроса через curl

```bash
curl -s http://127.0.0.1:8000/api/v1/a134/sensors | python3 -m json.tool
```

---

## 🔍 2. Получение информации о конкретном датчике

**`GET /api/v1/a134/sensors/{sensor_id}`**

Возвращает детальную информацию о конкретном датчике по его уникальному идентификатору. Используется для отображения карточки датчика или фильтрации данных по конкретному местоположению.

### 📥 Path-параметры

| Параметр | Тип | Обязательный | Описание | Пример |
| :--- | :---: | :---: | :--- | :--- |
| **`sensor_id`** | `string` | **Да** | Уникальный идентификатор датчика | `a134-km12` |

### 📤 Успешный ответ (Response 200 JSON)

```json
{
  "id": "a134-km12",
  "name": "Датчик 12 км",
  "km": 12.5,
  "lat": 51.6607,
  "lon": 39.2003,
  "directions": {
    "direct": "на Воронеж",
    "reverse": "из Воронежа"
  }
}
```

### ⚠️ Возможные ошибки

| Код | Описание | Пример ответа |
| :---: | :--- | :--- |
| **404** | Датчик с указанным ID не найден | `{"detail": "Sensor not found"}` |

### 🧪 Пример запроса через curl

```bash
curl -s http://127.0.0.1:8000/api/v1/a134/sensors/a134-km12 | python3 -m json.tool
```

---

## 📈 3. Получение временных рядов (Графики / Charts)

**`GET /api/v1/a134/series`**

Возвращает исторические почасовые данные интенсивности и скорости для построения линейных графиков (Line Charts) на фронтенде. Данные отсортированы по времени (`ts`) по убыванию.

### 📥 Query-параметры

| Параметр | Тип | Обязательный | Описание | Пример |
| :--- | :---: | :---: | :--- | :--- |
| **`sensor_id`** | `string` | Нет | Фильтр по конкретному датчику | `a134-km12` |
| **`limit`** | `int` | Нет | Максимальное количество записей (дефолт: `100`, макс: `1000`) | `50` |

### 📤 Успешный ответ (Response 200 JSON)

```json
[
  {
    "sensor_id": "a134-km12",
    "ts": "2026-10-17T17:00:00+03:00",
    "volume": 1250,
    "volume_direct": 700,
    "volume_reverse": 550,
    "cars": 1000,
    "small_trucks": 100,
    "medium_trucks": 50,
    "large_trucks": 50,
    "road_trains": 10,
    "buses": 40,
    "motorcycles": 0,
    "speed_direct": 72.4,
    "speed_reverse": 75.0,
    "load_direct": 15.2,
    "load_reverse": 12.0,
    "state": "normal",
    "imputation_method": null
  },
  {
    "sensor_id": "a134-km12",
    "ts": "2026-10-17T16:00:00+03:00",
    "volume": 1180,
    "volume_direct": 650,
    "volume_reverse": 530,
    "cars": 950,
    "small_trucks": 95,
    "medium_trucks": 48,
    "large_trucks": 47,
    "road_trains": 8,
    "buses": 32,
    "motorcycles": 0,
    "speed_direct": 74.1,
    "speed_reverse": 76.5,
    "load_direct": 14.8,
    "load_reverse": 11.5,
    "state": "normal",
    "imputation_method": null
  }
]
```

### 📋 Описание полей

| Поле | Тип | Описание |
| :--- | :---: | :--- |
| `sensor_id` | `string` | Идентификатор датчика |
| `ts` | `string` | Временная метка в формате ISO 8601 (начало часа) |
| `volume` | `int` | Общий объем трафика (авт./ч) |
| `volume_direct` | `int` | Объем в прямом направлении |
| `volume_reverse` | `int` | Объем в обратном направлении |
| `cars` | `int \| null` | Количество легковых авто |
| `small_trucks` | `int \| null` | Малые грузовики |
| `medium_trucks` | `int \| null` | Средние грузовики |
| `large_trucks` | `int \| null` | Большие грузовики |
| `road_trains` | `int \| null` | Автопоезда |
| `buses` | `int \| null` | Автобусы |
| `motorcycles` | `int \| null` | Мотоциклы |
| `speed_direct` | `float \| null` | Средняя скорость в прямом направлении (км/ч) |
| `speed_reverse` | `float \| null` | Средняя скорость в обратном направлении (км/ч) |
| `load_direct` | `float \| null` | Загрузка в прямом направлении (%) |
| `load_reverse` | `float \| null` | Загрузка в обратном направлении (%) |
| `state` | `string` | Статус: `normal`, `anomaly`, `imputed` |
| `imputation_method` | `string \| null` | Метод заполнения пропусков: `interpolation`, `profile` |

### 🧪 Примеры запросов через curl

```bash
# Получить последние 100 записей (по умолчанию)
curl -s http://127.0.0.1:8000/api/v1/a134/series | python3 -m json.tool

# Получить последние 5 записей
curl -s "http://127.0.0.1:8000/api/v1/a134/series?limit=5" | python3 -m json.tool

# Получить данные конкретного датчика
curl -s "http://127.0.0.1:8000/api/v1/a134/series?sensor_id=a134-km12&limit=50" | python3 -m json.tool
```

---

## 🚨 4. Получение списка аномалий (Таблица инцидентов)

**`GET /api/v1/a134/anomalies`**

Возвращает список зафиксированных аномалий. Поддерживает фильтрацию по датчику, уровню критичности и категории. Данные отсортированы по времени начала (`starts_at`) по убыванию.

### 📥 Query-параметры

| Параметр | Тип | Обязательный | Описание | Пример |
| :--- | :---: | :---: | :--- | :--- |
| **`sensor_id`** | `string` | Нет | Фильтр по конкретному датчику | `a134-km12` |
| **`level`** | `string` | Нет | Фильтр по уровню критичности | `critical` |
| **`category`** | `string` | Нет | Фильтр по категории | `traffic` |

#### Допустимые значения для `level`:
- `low` — низкий уровень
- `medium` — средний уровень
- `high` — высокий уровень
- `critical` — критический уровень

#### Допустимые значения для `category`:
- `traffic` — транспортные аномалии (заторы, всплески, спад)
- `technical` — технические аномалии (поломки датчиков, залипания)

### 📤 Успешный ответ (Response 200 JSON)

```json
[
  {
    "id": "a134-anom-001",
    "sensor_id": "a134-km12",
    "starts_at": "2026-10-17T18:00:00+03:00",
    "ends_at": "2026-10-17T20:00:00+03:00",
    "category": "traffic",
    "type": "volume_drop",
    "detector": "consensus",
    "level": "critical",
    "metric": "volume",
    "actual": 150.0,
    "expected": 500.0,
    "deviation_pct": -70.0,
    "score": 4.5,
    "is_mega": true,
    "event_id": null,
    "description": "Аномальный спад интенсивности, подтвержденный 2+ ML-методами (Prophet + Isolation Forest)"
  },
  {
    "id": "a134-anom-002",
    "sensor_id": "a134-km15",
    "starts_at": "2026-10-16T08:00:00+03:00",
    "ends_at": "2026-10-16T09:00:00+03:00",
    "category": "technical",
    "type": "sensor_flatline",
    "detector": "heuristic",
    "level": "high",
    "metric": "volume",
    "actual": 250.0,
    "expected": 250.0,
    "deviation_pct": 0.0,
    "score": 4.0,
    "is_mega": false,
    "event_id": null,
    "description": "Залипание датчика: значение не менялось 3 часа подряд"
  }
]
```

### 📋 Описание полей

| Поле | Тип | Описание |
| :--- | :---: | :--- |
| `id` | `string` | Уникальный идентификатор аномалии (формат: `a134-anom-<номер>`) |
| `sensor_id` | `string` | Идентификатор датчика, зафиксировавшего аномалию |
| `starts_at` | `string` | Время начала аномалии (ISO 8601, начало часа) |
| `ends_at` | `string` | Время окончания аномалии (ISO 8601, начало часа) |
| `category` | `string` | Категория: `traffic` или `technical` |
| `type` | `string` | Тип аномалии в snake_case (например: `volume_drop`, `speed_jam`, `sensor_flatline`) |
| `detector` | `string` | Метод обнаружения: `prophet`, `isolation_forest`, `consensus`, `heuristic` |
| `level` | `string` | Уровень критичности: `low`, `medium`, `high`, `critical` |
| `metric` | `string` | Измеряемая метрика: `volume`, `speed`, `load` |
| `actual` | `float \| null` | Фактическое значение метрики |
| `expected` | `float \| null` | Ожидаемое (нормальное) значение метрики |
| `deviation_pct` | `float \| null` | Отклонение от нормы в процентах |
| `score` | `float \| null` | Индекс аномальности (≥ 0, чем выше — тем сильнее аномалия) |
| `is_mega` | `bool` | Флаг мега-аномалии (крупное событие) |
| `event_id` | `string \| null` | ID связанного внешнего события (если есть
