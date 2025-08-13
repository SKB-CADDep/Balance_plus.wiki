Проект Parameter Registry Manager — настольное приложение на Tkinter для ведения реестра инженерных параметров. Здесь вы узнаете, что умеет приложение, для чего оно создано, как им пользоваться, как устроено хранение данных и валидации, а также как импортировать/экспортировать определения параметров.

Содержание:
- [Что это и зачем](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%87%D1%82%D0%BE-%D1%8D%D1%82%D0%BE-%D0%B8-%D0%B7%D0%B0%D1%87%D0%B5%D0%BC)
- [Возможности](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
- [Основные понятия](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%B5-%D0%BF%D0%BE%D0%BD%D1%8F%D1%82%D0%B8%D1%8F)
- [Установка и запуск](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA)
- [Обзор интерфейса](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%BE%D0%B1%D0%B7%D0%BE%D1%80-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81%D0%B0)
- [Работа с параметрами](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%B0%D0%BC%D0%B8)
- [Справочники (сегменты, типы/формы/виды, единицы)](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA%D0%B8)
    - [Описание сегментов](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%B5%D0%B3%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
- [Импорт/экспорт JSON](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%B8%D0%BC%D0%BF%D0%BE%D1%80%D1%82%D1%8D%D0%BA%D1%81%D0%BF%D0%BE%D1%80%D1%82-json)
- [Правила валидации](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8)
- [Концепция и грамматика “длинного кода”](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%BA%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D0%B8-%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0-%D0%B4%D0%BB%D0%B8%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE-%D0%BA%D0%BE%D0%B4%D0%B0)
- [Схемы (ER-диаграмма и поток создания)](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%81%D1%85%D0%B5%D0%BC%D1%8B)
- [Резервное копирование](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%80%D0%B5%D0%B7%D0%B5%D1%80%D0%B2%D0%BD%D0%BE%D0%B5-%D0%BA%D0%BE%D0%BF%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
- [Частые вопросы](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D1%87%D0%B0%D1%81%D1%82%D1%8B%D0%B5-%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B)
- [Для разработчиков (структура кода, миграции)](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%A0%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D1%85-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2#%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%87%D0%B8%D0%BA%D0%BE%D0%B2)

----------------------------------------

## Что это и зачем
- Приложение решает задачу централизованного хранения описаний инженерных параметров: семантика (длинные коды), короткие коды, методики (как часть длинного кода), единицы измерения, допустимые единицы, тип данных, форма, диапазоны, метки/описания — с проверками и экспортом в JSON.
- Подходит для команд, где параметры используются в расчетных модулях, симуляциях, отчетах, и нужна единая номенклатура.

<img width="1282" height="852" alt="image" src="https://github.com/user-attachments/assets/8e978198-33c1-4e70-96ba-5b8d0c3d265d" />

## Возможности
- Ведение канонических параметров с:
  - Длинным кодом (автосборка из сегментов)
  - Методикой (как сегмент long code)
  - Коротким кодом (уникальность внутри методики)
  - Видом величины, типом данных, формой
  - Системной единицей и списком разрешенных единиц
  - Диапазонами (min/max), тегами, метками/описаниями
  - Версионирование (авто-инкремент minor при изменениях)
- Поиск по long/short code, меткам, тегам, виду величины, методике
- Валидация (синтаксис long code, справочники, единицы, диапазоны, short code и др.)
- Импорт/экспорт одного параметра в JSON
- Встроенные справочники:
  - Сегменты long code (quantity, medium, location, component, state, statistic, method)
  - Типы данных, формы, виды величин
  - Единицы измерения (с безопасным переименованием кода единицы)
- Локальное хранение в SQLite без сторонних зависимостей

## Основные понятия
- Длинный код (long code): строка формата dot-path, задающая семантику параметра (пример: temperature.gas.inlet.compressor.k-101.total.mean.poly).
- Сегменты long code:
  - quantity (обяз.), medium (обяз.)
  - location ИЛИ component (обяз. хотя бы одно из)
  - state, statistic, method — опциональны
  - context — опциональный свободный хвост (может содержать точки; нормализуется по slug)
- Методика (method): управляемый словарь значений (“poly”, “mapfit”, “default”, …). Методика является сегментом длинного кода.
- Короткий код (short code): читаемый идентификатор параметра в рамках методики. Уникален в пределах одной методики (может совпадать в разных методиках). Формат: [A-Za-z][A-Za-z0-9_]{0,31}.
- Системная единица (system unit): эталонная единица хранения.
- Разрешенные единицы (allowed units): список единиц, допустимых для параметра.
- Вид величины (quantityKind), тип данных (dataType), форма (shape): выбираются из справочников.

## Установка и запуск
- Требования: Python 3.x, Tkinter (идет в стандартной библиотеке).
- Склонируйте репозиторий и запустите приложение:
  - Windows/macOS/Linux: python app.py
- При первом запуске рядом будет создан файл базы данных registry.db. В него будут добавлены демонстрационные записи и минимальные справочники.

## Обзор интерфейса
- Левая панель: список параметров и панель поиска.
  - Колонки: PID, Вид величины, Длинный код, Системная ед., Диапазон, Тип данных, Методика
  - Полосы прокрутки: вертикальная и горизонтальная
  - Поиск ищет по long code, short code, labels, tags, quantityKind, method
  - Кнопки: Найти, Сброс, Добавить, Дублировать, Удалить, Экспорт JSON, Импорт JSON, Проверить
- Правая панель: вкладки с деталями параметра:
  - Общее: сегменты автосборки long code, короткий код, вид/тип/форма, system unit, метки/описание, теги, диапазоны, Сохранить
  - Единицы: выбор разрешенных единиц, Справочник единиц
  - Валидация: отчет об ошибках/предупреждениях

## Работа с параметрами
1) Создание
- Нажмите “Добавить” в левой панели (будет создан черновик с long code вида draft.item.<uuid>, system unit — запросом).
- Перейдите на вкладку “Общее”:
  - Заполните сегменты: величина, среда, место / компонент, при необходимости состояние, статистика, методика, контекст.
  - Long code собирается автоматически (только чтение).
  - Заполните “Короткий код” (при необходимости). Уникальность внутри методики будет проверена.
  - Укажите вид величины, тип данных, форму, системную единицу, подписи, теги, диапазон min/max.
  - Сохраните.
- Вкладка “Единицы”: отметьте разрешенные единицы (рекомендуется включить system unit).
- Вкладка “Валидация”: проверьте и исправьте замечания.

2) Редактирование
- Выберите параметр слева.
- Внесите изменения на вкладке “Общее” (или обновите allowed units).
- Сохраните и, при необходимости, проверьте валидатором.

3) Дублирование
- Нажмите “Дублировать” — создается новый параметр, long code будет с суффиксом “-copy”.
- short code в дубликате очищается, чтобы избежать конфликта уникальности в методике.

## Справочники
- Справочник сегментов (кнопка “Справочник сегментов...” на вкладке “Общее”):
  - Управляет словарями для сегментов long code:
    - величина, среда, место, компонент, состояние, статистика, методика
  - Значения нормализуются к slug [a-z0-9-], длина сегмента ≤ 32
- Справочник типов/форм/видов (кнопка “Справочник типа данных...”):
  - Виды величин (quantityKind) — например: thermodynamic-temperature, pressure, mass-flow
  - Типы данных (dataType) — например: float64, int64, int32, string, bool
  - Формы (shape) — scalar, vector, matrix, timeseries
- Справочник единиц (кнопка “Справочник единиц...” на вкладке “Единицы”):
  - Добавление/редактирование/удаление единиц
  - Безопасное переименование кода единицы (все ссылки в параметрах и разрешенных единицах обновятся)
  - Внимание: при удалении единицы записи allowedUnits будут удалены, а параметры с этой systemUnit останутся со ссылкой на несуществующую единицу (валидатор подсветит)

### Описание сегментов

1. **Величина** (_quantity_) - отвечает за физический смысл параметра. Допустимы следующие варианты:
    - плотность (_density_),
    - измерение (_dimension_),
    - КПД (_efficiency_),
    - энтальпия (_enthalpy_),
    - расход (_mass-flow_),
    - мощность (_power_),
    - давление (_pressure_),
    - скорость (_speed_),
    - температура (_temperature_),
    - объем (_volume_)
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

2. **Среда** (_medium_) - отвечает за среду к которой относится параметр. Допустимы следующие варианты:
    - пар (_steam_),
    - вода (_water_),
    - металл (_metal_),
    - воздух (_air_),
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

3. **Место** (_location_) - отвечает за местоположения замеряемого параметра. Допустимы следующие варианты:
    - вход (_inlet_),
    - выход (_outlet_).

4. **Компонент** (_component_) - отвечает за узел / оборудование к которому относится параметр. Допустимы следующие варианты:
    - компрессор (_compressor_),
    - конденсатор (_condenser_),
    - трубопроводы (_pipe_),
    - турбина (_turbine_),
    - клапана (_valve_),
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

5. **Состояние** (_state_) - отвечает за состояние параметра (например давление - полное). Допустимы следующие варианты:
    - сухой (_dry_),
    - статический (_static_),
    - полный (_total_),
    - влажный (_wet_),
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

6. **Статистика** (_statistic_) - отвечает за особые требования к параметры. Допустимы следующие варианты:
    - максимальный (_max_),
    - минимальный (_min_),
    - средний (_mean_),
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

7. **Методика** (_method_) - отвечает за принадлежность параметра к методике. Допустимы следующие варианты:
    - [metrovickers-strategy](https://github.com/LevShlyogin/Balance_plus/wiki/%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D0%B8%D0%BA%D0%B0-%D1%80%D0%B0%D1%81%D1%87%D0%B5%D1%82%D0%B0-%D1%83%D1%87%D0%B0%D1%81%D1%82%D0%BA%D0%B0-%D0%BA%D0%BE%D0%BD%D0%B4%D0%B5%D0%BD%D1%81%D0%B0%D1%82%D0%BE%D1%80%D0%B0#13-%D0%BF%D0%BE-%D0%BC%D0%B5%D1%82%D1%80%D0%BE-%D0%B2%D0%B8%D0%BA%D0%BA%D0%B5%D1%80%D1%81%D1%83-%D0%BE%D1%82-5%D1%81-%D0%B4%D0%BE-150%D1%81),
    - и т.д. (список будет пополняться по мере работы над расчетным комплексом).

## Импорт/экспорт JSON
- Экспорт: кнопка “Экспорт JSON” в левой панели — сохраняет один параметр в JSON.
- Импорт: кнопка “Импорт JSON” — добавляет новый параметр в базу (новый PID).
- Схема JSON (пример):

```json
{
  "id": "PRM-00000007",
  "longCode": "dimension.metal.condenser.metrovickers-strategy.diameter-inner",
  "labels": {
    "ru": "Внутренний диаметр труб"
  },
  "description": {
    "ru": "Необходим для определения площади поверхности трубного пучка"
  },
  "quantityKind": "geometry",
  "dataType": "float64",
  "shape": "scalar",
  "systemUnit": "мм",
  "method": "metrovickers-strategy",
  "shortCode": "d1",
  "allowedUnits": [
    "мм"
  ],
  "tags": [],
  "constraints": {
    "min": 0.0,
    "max": 100.0
  },
  "version": "1.4.0"
}
```

- Ограничения при импорте:
  - Если method и shortCode указаны, shortCode должен быть уникален в этой методике (иначе ошибка импорта).
  - Версия (version) игнорируется при создании нового параметра — система стартует с 1.0.0.

## Правила валидации
- Long code:
  - Только [a-z0-9-] в сегменте; сегменты через точку
  - Длина сегмента ≤ 32, весь путь ≤ 200
  - Обязательные сегменты: величина, среда и хотя бы один из (место | компонент)
  - Проверки на известные значения по словарям: quantity, medium (mixture-* допускается), location/component (в т.ч. шаблоны node-*, section-*, station-*), state/statistic (опционально), method (опционально; предупреждение валидации, если задана не из словаря)
- Eдиницы:
  - systemUnit должна существовать в справочнике UNIT
  - allowedUnits не пустой и ссылается на существующие единицы
  - Рекомендуется включить systemUnit в allowedUnits (иначе предупреждение)
- Диапазон:
  - Если заданы min и max, то min ≤ max; числа
- Короткий код:
  - Формат [A-Za-z][A-Za-z0-9_]{0,31}
  - Если method задан, shortCode должен быть уникален (в пределах method)
- Справочники quantityKind/dataType/shape:
  - При несоответствии — предупреждения

## Концепция и грамматика “длинного кода”
- Формат: quantity.medium.[location|component].state.statistic.method.context
  - Обязательны: quantity, medium, (location или component)
  - Дополнительно (по необходимости): state, statistic, method
  - context — произвольный хвост, разбивается точками и нормализуется (slug)
- Примеры:
  - temperature.gas.inlet.compressor.k-101.total.mean.poly
  - pressure.gas.outlet.compressor.k-101.static.mean.mapfit
  - mass-flow.gas.inlet.compressor.k-101.mean.poly
- Рекомендации:
  - Английский язык и kebab-case в сегментах
  - При изменении смысла — меняйте long code (авто-версионирование зафиксирует изменения)

## Схемы

ER-диаграмма базы данных (Mermaid)

```mermaid
erDiagram
    PARAMETER {
        TEXT id PK
        TEXT long_code  "UNIQUE"
        TEXT quantity_kind
        TEXT data_type
        TEXT shape
        TEXT system_unit
        TEXT method_name
        TEXT short_code
        TEXT labels      "JSON"
        TEXT description "JSON"
        TEXT tags        "JSON"
        TEXT constraints "JSON"
        INT  version_major
        INT  version_minor
        INT  version_patch
    }

    UNIT {
        TEXT code PK
        TEXT dimension
    }

    PARAMETER_ALLOWED_UNIT {
        TEXT parameter_id FK
        TEXT unit_code FK
    }

    CODE_SEGMENT {
        TEXT kind
        TEXT value
        TEXT label
        TEXT notes
    }

    DATA_DICT {
        TEXT kind
        TEXT value
        TEXT label
        TEXT notes
    }

    SEQ {
        TEXT name PK
        INT  value
    }

    PARAMETER ||--o{ PARAMETER_ALLOWED_UNIT : has
    UNIT ||--o{ PARAMETER_ALLOWED_UNIT : allows
    CODE_SEGMENT ||--o{ PARAMETER : "drives long_code segments"
```


Поток создания параметра

```mermaid
flowchart LR
    A[Добавить параметр] --> B[Заполнить сегменты long code<br/>quantity, medium, ... method, context]
    B --> C[Long code собран автоматически]
    C --> D[Указать short code <br/>Проверка формата и уникальности в методике]
    D --> E[Выбрать quantityKind, dataType, shape]
    E --> F[Указать systemUnit]
    F --> G[Метки/описания, теги, диапазоны]
    G --> H[Вкладка Единицы: выбрать allowedUnits]
    H --> I[Сохранить]
    I --> J[Валидация и исправление замечаний при необходимости]
```

## Резервное копирование
- Достаточно скопировать файл registry.db.
- Импорт/экспорт JSON — для переноса отдельных параметров.

## Частые вопросы

- Ошибка: “shortCode уже используется в методике X”
  - Введите другой short code или оставьте пустым; короткий код должен быть уникальным в рамках одной методики.

- Предупреждение: “systemUnit отсутствует в allowedUnits”
  - Рекомендуется включить системную единицу в список разрешенных единиц (но это не запрет).

- Ошибка: “Системная единица не найдена в UNIT”
  - Добавьте единицу через “Справочник единиц...” и выберите её в параметре.

- Несобирается long code или странные сегменты
  - Проверьте значения в “Справочник сегментов...”. Сегменты нормализуются к [a-z0-9-].

## Для разработчиков

Архитектура и ключевые классы
- Database — инициализация и миграции схемы, CRUD-операции к справочникам и параметрам, заполнение seed-данных.
- ParameterRegistry — кэш, бизнес-логика параметров, валидация, проверки уникальности short code.
- UI:
  - ParameterListFrame — левая панель (поиск, список, операции)
  - GeneralParamFrame — вкладка “Общее”
  - AllowedUnitsFrame — вкладка “Единицы”
  - ValidationFrame — вкладка “Валидация”
  - Справочники: SegmentManagerDialog, DataDictManagerDialog, UnitManagerDialog
- Хранение:
  - PARAMETER: id, long_code, quantity_kind, data_type, shape, system_unit, method_name, short_code, labels/description/tags/constraints (JSON), version_major/minor/patch
  - UNIT, PARAMETER_ALLOWED_UNIT, CODE_SEGMENT, DATA_DICT, SEQ
  - Уникальный индекс: idx_param_method_short (method_name, short_code)
    - Важно: пустые short_code и method_name хранятся как NULL → SQLite допускает множество NULL в уникальном индексе. Это позволяет не проверять уникальность, если поле пустое.
- Миграции:
  - При старте приложение гарантирует наличие столбцов method_name и short_code в PARAMETER и создает уникальный индекс (если его нет).
  - Таблицы от более старых версий (например, ALIAS/METHOD) приложением не используются.

## Горячие клавиши
- F1 — открыть справку
- Enter в поле “Поиск” — выполнить поиск

## Начальные словари (по умолчанию)
- Сегменты long code:
  - quantity: temperature, pressure, mass-flow, density, enthalpy, efficiency, power, speed, torque, volume-flow, humidity
  - medium: air, gas, water, steam, mixture, mixture-xyz, fuel, oil
  - location: inlet, outlet, ambient (+ допускаются шаблоны node-*, section-*, station-*)
  - component: compressor, turbine, pipe, pump, valve, mixer, site-1, site-2
  - state: static, total, wet, dry, mass-basis, vol-basis
  - statistic: mean, min, max, std, instant, integral
  - method: poly, mapfit, default
- DATA_DICT:
  - quantityKind: thermodynamic parameter, geometry, thermodynamic-temperature, pressure, mass-flow
  - dataType: float64, int64, int32, string, bool
  - shape: scalar, vector, matrix, timeseries
- Единицы (UNIT): K, Cel, degF, Pa, kPa, bar, MPa, kg/s, kg/h, g/s, lb/s