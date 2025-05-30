# Руководство по стилю кода и разработке проекта

## 1. Введение

Цель этого документа — определить набор правил и рекомендаций по написанию кода для проекта "[Название Вашего Проекта]". Соблюдение этих правил обязательно для всех участников команды и направлено на:

*   **Повышение читаемости и понимания кода:** Код должен быть легок для чтения и понимания другими разработчиками (и вами в будущем).
*   **Улучшение поддерживаемости:** Единообразный стиль упрощает внесение изменений, рефакторинг и исправление ошибок.
*   **Снижение когнитивной нагрузки:** Разработчикам не нужно гадать о стиле или структуре, они могут сосредоточиться на решении задач.
*   **Упрощение код-ревью:** Ревьюеры могут фокусироваться на логике, а не на стилевых несоответствиях.
*   **Обеспечение консистентности:** Весь код проекта выглядит так, как будто его написал один человек.

Этот документ является "живым" и может обновляться по мере развития проекта и команды. Не стесняйтесь задавать вопросы, если что-то непонятно. Предложения по улучшению приветствуются.

## 2. Основные принципы

Мы придерживаемся следующих фундаментальных принципов при написании кода:

*   **KISS (Keep It Simple, Stupid):** Предпочитайте простые и ясные решения сложным и запутанным.
*   **DRY (Don't Repeat Yourself):** Избегайте дублирования кода. Используйте функции, классы, модули и другие абстракции для переиспользования логики.
*   **YAGNI (You Ain't Gonna Need It):** Не добавляйте функциональность, которая не требуется прямо сейчас.
*   **SOLID (для ООП):** Старайтесь следовать принципам SOLID при проектировании классов и их взаимодействий.
    *   **S**ingle Responsibility Principle (Принцип единственной ответственности)
    *   **O**pen/Closed Principle (Принцип открытости/закрытости)
    *   **L**iskov Substitution Principle (Принцип подстановки Барбары Лисков)
    *   **I**nterface Segregation Principle (Принцип разделения интерфейса)
    *   **D**ependency Inversion Principle (Принцип инверсии зависимостей)
*   **Чистый код (Clean Code):** Стремитесь писать код, который легко читается, понятен и не содержит "мусора". Руководствуйтесь идеями из книги Роберта Мартина "Чистый код".
*   **Пишите код для людей, а не только для машин.**

## 3. Язык программирования: Python

### 3.1. Форматирование кода (PEP 8)

*   **Основа:** Мы строго следуем **PEP 8** – официальному руководству по стилю кода Python.
*   **Инструменты для автоматической проверки и форматирования (Обязательны к использованию):**
    *   **Black:** Используется для автоматического форматирования кода. Устанавливается глобально или в виртуальное окружение.
        *   *Установка:* `pip install black`
        *   *Конфигурация:* Создайте файл `pyproject.toml` в корне проекта со следующим содержимым (если его еще нет):
            ```toml
            [tool.black]
            line-length = 100
            # target-version = ['py39', 'py310'] # Укажите версии Python, которые вы поддерживаете
            ```
        *   *Команда:* `black .` (запускать из корня проекта)
    *   **Ruff:** Современный, очень быстрый линтер и форматтер, который может заменить Flake8, isort и даже частично Black (хотя мы будем использовать Black для форматирования, а Ruff для линтинга и сортировки импортов).
        *   *Установка:* `pip install ruff`
        *   *Конфигурация:* Добавьте в `pyproject.toml`:
            ```toml
            [tool.ruff]
            line-length = 100
            select = [
                "E",  # pycodestyle errors
                "W",  # pycodestyle warnings
                "F",  # Pyflakes
                "I",  # isort
                "C90", # McCabe complexity
                "N",  # pep8-naming
                "UP", # pyupgrade
                "ANN",# flake8-annotations (базовые проверки)
                # Добавьте другие категории по мере необходимости (например, B - flake8-bugbear)
            ]
            ignore = [
                "E501", # line too long (обрабатывается Black и уже настроено в line-length)
                # "ANN101", # Missing type annotation for `self` in method (может быть спорным)
                # "ANN102", # Missing type annotation for `cls` in classmethod
            ]
            # Для flake8-annotations (если хотите сделать их строже)
            # [tool.ruff.flake8-annotations]
            # mypy-init-return = true
            # suppress-dummy-args = true

            [tool.ruff.isort]
            known-first-party = ["app"] # Укажите здесь имя вашего основного пакета приложения
            ```
        *   *Команда:* `ruff check . --fix` (для автоматического исправления), `ruff format .` (если используете Ruff для форматирования вместо Black)
    *   **Рекомендуемая `max-line-length`**: Устанавливаем **`100`**.
*   **Интеграция с IDE:** Настройте вашу IDE (VS Code, PyCharm) для автоматического форматирования с помощью **Black** и линтинга с помощью **Ruff** при сохранении файла.
    *   *Для VS Code:* Установите расширения Python, Black Formatter, Ruff. В настройках (`settings.json`) укажите:
        ```json
        "[python]": {
            "editor.defaultFormatter": "ms-python.black-formatter",
            "editor.formatOnSave": true,
            "editor.codeActionsOnSave": {
                "source.organizeImports": "explicit" // Позволит Ruff (через isort-правила) сортировать импорты
            }
        },
        "ruff.lint.args": ["--fix"], // Для автофикса Ruff при сохранении
        ```
*   **Pre-commit хуки (Настоятельно рекомендуется для внедрения):** Используйте [pre-commit](https://pre-commit.com/) для автоматического запуска Black и Ruff перед каждым коммитом.
    *   *Установка:* `pip install pre-commit`
    *   *Настройка:* Создайте файл `.pre-commit-config.yaml` в корне проекта:
        ```yaml
        repos:
        -   repo: https://github.com/pre-commit/pre-commit-hooks
            rev: v4.5.0 # Используйте актуальную версию
            hooks:
            -   id: trailing-whitespace
            -   id: end-of-file-fixer
            -   id: check-yaml
            -   id: check-added-large-files
        -   repo: https://github.com/psf/black
            rev: 24.4.2 # Используйте актуальную версию Black
            hooks:
            -   id: black
                args: ["--line-length=100"]
        -   repo: https://github.com/astral-sh/ruff-pre-commit
            rev: v0.4.4 # Используйте актуальную версию Ruff
            hooks:
            -   id: ruff
                args: ["--fix", "--exit-non-zero-on-fix"] # --exit-non-zero-on-fix чтобы коммит не прошел, если были автофикс
            # Если хотите отдельно форматирование Ruff, но мы используем Black для этого
            # -   id: ruff-format 
        ```
    *   *Инициализация:* `pre-commit install` (выполнить один раз в репозитории)

### 3.2. Именование

*   **Переменные:** `snake_case` (например, `user_name`, `total_count`).
*   **Функции:** `snake_case` (например, `calculate_total_sum()`).
*   **Классы:** `PascalCase` или `CamelCase` (например, `ValveCalculator`, `CalculationResult`).
*   **Методы:** `snake_case` (например, `perform_calculations()`).
*   **Константы:** `UPPER_SNAKE_CASE` (например, `MAX_CONNECTIONS`, `DEFAULT_TIMEOUT`).
*   **Модули/Пакеты:** `snake_case` (короткие, строчные имена, например, `valve_utils.py`, пакет `reporting`).
*   **Осмысленные имена:** Имена должны четко отражать назначение переменной, функции или класса. Избегайте однобуквенных имен (кроме общепринятых итераторов, как `i`, `j`, `k` в коротких циклах, или `e` в `try-except` блоках).
*   **Приватные атрибуты/методы:** Используйте один префикс подчеркивания (`_private_method`) для методов/атрибутов, предназначенных для внутреннего использования в классе/модуле (соглашение, не строгое ограничение). Используйте два префикса подчеркивания (`__really_private_method`) только при необходимости избежать коллизий имен в наследовании (name mangling).

### 3.3. Комментарии

*   **Пишите самодокументирующийся код:** Лучший комментарий — это код, который не нуждается в комментариях. Стремитесь к ясности имен и структуры.
*   **Когда писать комментарии:**
    *   Для объяснения **"почему"**, а не **"что"** делает код (если "что" не очевидно из самого кода).
    *   Для сложной бизнес-логики или неочевидных алгоритмических решений.
    *   Для документирования публичных API (см. Docstrings).
    *   Для временных пометок `TODO:`, `FIXME:`, `XXX:` с указанием вашего GitHub username (или имени) и кратким описанием. **Это хороший способ оставлять себе напоминания или помечать места для обсуждения.**
        *   `TODO: [user/JIRA-XXX] Описание задачи.`
        *   `FIXME: [user/JIRA-XXX] Описание проблемы, которую нужно исправить.`
        *   `XXX: [user/JIRA-XXX] Описание потенциально проблемного или спорного участка кода.`
    *   **Пример**
        *   `TODO: [username] Доделать обработку граничных условий.`
*   **Стиль комментариев:** Комментарии должны быть краткими, ясными и актуальными. Удаляйте или обновляйте комментарии при изменении кода.
*   **Блочные комментарии:** Начинаются с `#` и пробела.
*   **Строчные комментарии:** Используются умеренно, отделяются двумя пробелами от кода и начинаются с `#` и пробела.

### 3.4. Docstrings (Строки документации)

*   **Обязательны для:** Всех публичных модулей, функций, классов и методов. **Это критически важно для понимания кода другими членами команды.**
*   **Стиль:** **Google Style Docstrings**.
    ```python
    def my_function(arg1: str, arg2: int = 0) -> bool:
        """Краткое описание функции: что она делает.

        Функция выполняет такую-то операцию, используя arg1 для X и arg2 для Y.
        Важно для понимания, если есть неочевидные детали или сайд-эффекты.

        Args:
            arg1: Строковый параметр, представляющий имя пользователя.
            arg2: Целочисленный параметр, определяющий количество попыток.
                  По умолчанию равен 0.

        Returns:
            Булево значение: True, если операция прошла успешно, False в противном случае.

        Raises:
            ValueError: Если `arg1` пустая строка или `arg2` отрицательное.
            CustomError: Если произошла специфичная для домена ошибка.
        """
        # ... тело функции ...
        pass
    ```
*   **Инструменты:** В будущем мы можем использовать Sphinx для генерации документации.

### 3.5. Типизация (PEP 484)

*   **Обязательна:** Мы используем аннотации типов для ВСЕХ определений функций, методов (включая `self` и `cls`), переменных, где это возможно и имеет смысл. **Это ключевой инструмент для предотвращения ошибок и улучшения читаемости.**
*   **Инструмент (Обязателен к использованию):** **Mypy** для статической проверки типов.
    *   *Установка:* `pip install mypy`
    *   *Конфигурация:* Добавьте в `pyproject.toml`:
        ```toml
        [tool.mypy]
        python_version = "3.9" # Укажите вашу минимальную версию Python
        warn_return_any = true
        warn_unused_configs = true
        # Начните с этих опций, постепенно можно ужесточать:
        disallow_untyped_defs = true  # Требовать аннотации для функций
        disallow_incomplete_defs = true # Требовать полные аннотации
        # В будущем стремиться к:
        # strict = true
        # Игнорирование ошибок от сторонних библиотек, если у них нет стабов
        # [[tool.mypy.overrides]]
        # module = "third_party_lib_without_stubs.*"
        # ignore_missing_imports = true
        ```
    *   *Команда:* `mypy app/` (или путь к вашему коду)
*   **Pydantic:** Активно используем Pydantic для моделей данных (схем). **Все поля в Pydantic моделях должны быть типизированы.**

### 3.6. Обработка ошибок и исключения

*   **Конкретные исключения:** Перехватывайте наиболее специфичные исключения, которые вы ожидаете и можете обработать. Избегайте голого `except:` или `except Exception:`, если только вы не собираетесь перевыбросить исключение или выполнить общую очистку.
*   **Пользовательские исключения:** Определяйте собственные классы исключений для специфичных ошибок вашего приложения (например, `CalculationError`, `DatabaseError`, `ValidationError`). Наследуйте их от встроенных классов исключений. Это помогает лучше структурировать обработку ошибок.
*   **Сообщения об ошибках:** Сообщения должны быть информативными, описывать, что пошло не так, и, по возможности, как это исправить или какие параметры были использованы.
*   **Не подавляйте ошибки молча:** Если вы перехватываете исключение, но не можете его обработать, либо перевыбросите его (`raise`), либо перевыбросите новое, более специфичное исключение, сохранив исходное (`raise NewException("...") from e`), либо залогируйте его подробно.
*   **Fail Fast:** Старайтесь проверять предусловия и выявлять ошибки как можно раньше.

### 3.7. Логирование

*   **Библиотека:** Используйте стандартный модуль `logging`.
*   **Уровни логирования:** Используйте уровни логирования осмысленно:
    *   `DEBUG`: Подробная информация, интересная только при отладке.
    *   `INFO`: Информация о нормальном ходе выполнения операций (старт/остановка сервиса, успешное завершение важной задачи).
    *   `WARNING`: Предупреждения о потенциальных проблемах или необычных ситуациях, которые не являются критическими ошибками.
    *   `ERROR`: Ошибки, которые привели к невозможности выполнения какой-либо операции, но приложение в целом может продолжать работу.
    *   `CRITICAL`: Критические ошибки, которые могут привести к остановке всего приложения.
*   **Конфигурация:** Конфигурация логирования должна быть гибкой (например, через переменные окружения, конфигурационные файлы). Для разработки может быть достаточно базовой конфигурации, для продакшена — более сложной (ротация логов, отправка в централизованные системы).
*   **Содержание логов:** Логи должны быть информативными, содержать временную метку, уровень, имя логгера, сообщение. При логировании ошибок включайте трассировку стека (используйте `logger.exception("Сообщение")` или `logger.error("Сообщение", exc_info=True)`).
*   **Не логируйте чувствительные данные** (пароли, токены, персональные данные) без надлежащего маскирования.
*   **Пример базовой конфигурации для FastAPI (в `app/core/config.py` или `app/main.py`):**
    ```python
    import logging
    from logging.config import dictConfig

    # Простая конфигурация для начала
    LOGGING_CONFIG = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "default": {
                "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s",
            },
        },
        "handlers": {
            "console": {
                "class": "logging.StreamHandler",
                "formatter": "default",
                "stream": "ext://sys.stdout", # или sys.stderr
            },
        },
        "root": { # Логгер по умолчанию для всех модулей
            "level": "INFO", # Уровень по умолчанию, можно менять через ENV
            "handlers": ["console"],
        },
        "loggers": { # Конфигурация для конкретных логгеров
            "uvicorn.error": { # Логи ошибок Uvicorn
                "level": "INFO",
                "handlers": ["console"],
                "propagate": False, # Не передавать сообщения в root логгер
            },
            "uvicorn.access": { # Логи доступа Uvicorn (запросы)
                "level": "INFO",
                "handlers": ["console"],
                "propagate": False,
            },
             "app": { # Логгер для вашего приложения
                "level": "DEBUG", # Для разработки можно DEBUG
                "handlers": ["console"],
                "propagate": False,
            }
        },
    }

    def setup_logging():
        dictConfig(LOGGING_CONFIG)

    # В app/main.py:
    # from app.core.config import setup_logging
    # @app.on_event("startup")
    # async def startup_event():
    #     setup_logging()
    ```
*   **Получение логгера в модулях:** `logger = logging.getLogger(__name__)` или `logger = logging.getLogger("app.services.my_service")`

### 3.8. Структура проекта (Пример)

```
project_root/
├── .git/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .venv/
├── app/
│   ├── __init__.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── endpoints/      # Роутеры FastAPI
│   │       │   ├── __init__.py
│   │       │   ├── calculations.py # эндпоинты для расчетов
│   │       │   └── valves.py       # эндпоинты для клапанов
│   │       └── deps.py           # Зависимости FastAPI (get_db, get_current_user и т.п.)
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py           # Настройки приложения (из .env)
│   │   └── security.py         # Функции, связанные с безопасностью (пароли, JWT)
│   ├── crud/                   # Функции для взаимодействия с БД (CRUD)
│   │   ├── __init__.py
│   │   ├── base_crud.py        # (Опционально) Базовый класс для CRUD операций
│   │   └── crud_valve.py
│   ├── db/
│   │   ├── __init__.py
│   │   ├── models/             # Модели SQLAlchemy (каждая модель в своем файле)
│   │   │   ├── __init__.py
│   │   │   ├── valve_model.py
│   │   │   └── calculation_result_model.py
│   │   ├── base.py             # Declarative base для SQLAlchemy
│   │   └── session.py          # Создание сессии БД, инициализация
│   ├── schemas/                # Pydantic схемы (для API, валидации, и внутреннего использования)
│   │   ├── __init__.py
│   │   ├── valve_schema.py
│   │   └── calculation_schema.py # Содержит CalculationParams, CalculationResult и т.д.
│   ├── services/               # Бизнес-логика, сервисный слой
│   │   ├── __init__.py
│   │   └── calculation_service.py # Содержит класс ValveCalculator и логику его использования
│   └── main.py                 # Точка входа FastAPI, создание FastAPI app
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── unit/                   # Юнит-тесты
│   │   └── services/
│   │       └── test_calculation_service.py
│   └── integration/            # Интеграционные тесты
│       └── api/
│           └── v1/
│               └── test_calculations_endpoint.py
├── .env.example
├── .gitignore
├── .pre-commit-config.yaml
├── Dockerfile                # (Будет добавлен позже, когда понадобится)
├── mypy.ini                  # (Можно не использовать, если все в pyproject.toml)
├── poetry.lock               # (Если используете Poetry)
├── pyproject.toml
├── README.md
```
*   **Модульность:** Разбивайте код на логические модули и пакеты.
*   **Избегайте циклических импортов.**
*   **Модели SQLAlchemy (`app/db/models/`):** Каждая таблица/модель БД в своем файле (например, `user_model.py`, `item_model.py`). Импортируйте их все в `app/db/models/__init__.py`, чтобы Alembic (если будете использовать для миграций) их увидел.
*   **Схемы Pydantic (`app/schemas/`):** Аналогично, можно разбивать по файлам для крупных сущностей.
*   **CRUD операции (`app/crud/`):** Функции, принимающие сессию БД и данные Pydantic, выполняющие операции с моделями SQLAlchemy. Старайтесь не смешивать логику API (HTTP запросы/ответы) с CRUD логикой.
*   **Сервисы (`app/services/`):** Инкапсулируют бизнес-логику. Используют CRUD функции для работы с данными, выполняют расчеты. API эндпоинты вызывают методы сервисов.

### 3.9. Тестирование

*   **Фреймворк:** **pytest**.
    *   *Установка:* `pip install pytest pytest-cov`
*   **Типы тестов:**
    *   **Unit-тесты:** Тестирование отдельных функций и методов в изоляции. Мокайте внешние зависимости.
    *   **Интеграционные тесты:** Тестирование взаимодействия нескольких компонентов (например, сервис + база данных).
    *   **(Опционально) E2E-тесты (End-to-End):** Тестирование полных сценариев работы приложения через API.
*   **Покрытие кода (Code Coverage):** Стремитесь к **минимум 70%** для начала, постепенно увеличивая до 80-90%.
    *   *Команда:* `pytest --cov=app tests/`
*   **Расположение тестов:** В директории `tests/`, структура которой зеркалит структуру основного кода приложения `app/`.
*   **Тесты должны быть:**
    *   **F**ast (Быстрые)
    *   **I**ndependent/Isolated (Независимые/Изолированные)
    *   **R**epeatable (Повторяемые)
    *   **S**elf-Validating (Самопроверяющиеся)
    *   **T**imely (Своевременные - пишите тесты до или вместе с кодом)
*   **Написание тестов для FastAPI:**
    *   Используйте `TestClient` из FastAPI: `from fastapi.testclient import TestClient`.
    *   Мокайте зависимости (например, сессию БД для unit-тестов сервисов или CRUD) с помощью `unittest.mock` или `pytest-mock`.
    *   Для интеграционных тестов API можно использовать реальную тестовую БД (но убедитесь, что она очищается после тестов).

### 3.10. Управление зависимостями

*   **Инструмент:** Начнем с `pip` и `requirements.txt`. **В ближайшем будущем рассмотрим переход на Poetry.**
    *   Создайте `requirements.txt` для основных зависимостей: `pip freeze > requirements.txt`.
    *   Создайте `requirements-dev.txt` для зависимостей разработки (pytest, black, ruff, mypy, etc.):
        ```
        # requirements-dev.txt
        -r requirements.txt # Включить основные зависимости
        pytest
        pytest-cov
        black
        ruff
        mypy
        # другие dev-зависимости
        ```
    *   *Установка:* `pip install -r requirements-dev.txt`
*   **Виртуальные окружения:** **Обязательно!** Используйте `python -m venv .venv` и активируйте его (`source .venv/bin/activate` или `.venv\Scripts\activate` на Windows). Добавьте `.venv/` в `.gitignore`.

### 3.11. Работа с базой данных (PostgreSQL + SQLAlchemy)

*   **ORM:** SQLAlchemy.
*   **Асинхронность:** Если FastAPI используется в асинхронном режиме, рассмотрите использование асинхронной версии SQLAlchemy с `asyncpg` драйвером. (Для начала можно использовать синхронную версию, обернув вызовы БД в `database.run_sync_in_threadpool` если эндпоинты асинхронные, или сделав эндпоинты синхронными, если работа с БД - основная IO операция). **Рекомендация для старта: синхронная SQLAlchemy, чтобы не усложнять.**
*   **Модели (`app/db/models/`):**
    *   Четкие имена таблиц и полей.
    *   Используйте `Column` с указанием типов (`String`, `Integer`, `Float`, `Boolean`, `DateTime`, `JSONB` и т.д.).
    *   Определяйте первичные ключи (`primary_key=True`), внешние ключи (`ForeignKey`), индексы (`index=True`), ограничения (`nullable=False`, `unique=True`).
    *   Определяйте связи (`relationship`) с `back_populates` для двунаправленных связей.
*   **CRUD операции (`app/crud/`):**
    *   Функции должны принимать `Session` из SQLAlchemy как аргумент.
    *   Пример:
        ```python
        # app/crud/crud_valve.py
        from sqlalchemy.orm import Session
        from app.db.models.valve_model import Valve
        from app.schemas.valve_schema import ValveCreateSchema, ValveUpdateSchema

        def get_valve(db: Session, valve_id: int) -> Valve | None:
            return db.query(Valve).filter(Valve.id == valve_id).first()

        def create_valve(db: Session, valve_in: ValveCreateSchema) -> Valve:
            db_valve = Valve(**valve_in.model_dump())
            db.add(db_valve)
            db.commit()
            db.refresh(db_valve)
            return db_valve
        ```
*   **Сессии БД (`app/db/session.py` и `app/api/v1/deps.py`):**
    *   Управляйте жизненным циклом сессии БД для каждого запроса.
    *   Для FastAPI: создайте зависимость, которая предоставляет сессию, и автоматически закрывает ее после запроса.
        ```python
        # app/db/session.py
        from sqlalchemy import create_engine
        from sqlalchemy.orm import sessionmaker
        from app.core.config import settings # Предполагается, что у вас есть объект настроек

        engine = create_engine(settings.DATABASE_URL, pool_pre_ping=True)
        SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

        # app/api/v1/deps.py
        from typing import Generator
        from app.db.session import SessionLocal

        def get_db() -> Generator:
            try:
                db = SessionLocal()
                yield db
            finally:
                db.close()
        ```
    *   В эндпоинтах: `db: Session = Depends(get_db)`
*   **Миграции БД:** Используйте **Alembic** для управления изменениями схемы БД.
    *   *Установка:* `pip install alembic`
    *   *Инициализация:* `alembic init alembic`
    *   Настройте `env.py` в Alembic для работы с вашими моделями SQLAlchemy.

### 3.12. Рекомендации по FastAPI

*   **Структура эндпоинтов (`app/api/v1/endpoints/`):** Группируйте связанные эндпоинты в отдельные роутеры (файлы).
*   **Зависимости (`app/api/v1/deps.py`):** Используйте систему зависимостей FastAPI (`Depends`) для переиспользуемой логики (получение сессии БД, аутентификация пользователя, получение текущего пользователя).
*   **Pydantic схемы (`app/schemas/`):**
    *   Определяйте отдельные схемы для создания (`ValveCreate`), обновления (`ValveUpdate`), чтения одного (`ValveRead`) и чтения списка (`ValveReadList` - может быть просто `list[ValveRead]`).
    *   Используйте `response_model` в декораторах эндпоинтов для автоматической сериализации и валидации ответа.
    *   Используйте Pydantic модели в теле запроса для автоматической валидации.
*   **Обработка ошибок в API:**
    *   Используйте `HTTPException` из FastAPI для возврата ошибок с соответствующими HTTP статусами.
    *   Можно создать кастомные обработчики исключений (`@app.exception_handler(CustomError)`) для преобразования ваших доменных ошибок в HTTP ответы.
*   **Асинхронность:** Если операции ввода-вывода (БД, внешние API) долгие, используйте `async def` для эндпоинтов и асинхронные версии библиотек. Если основная работа CPU-bound (как ваши расчеты), выполняйте их в отдельных потоках/процессах, чтобы не блокировать event loop (например, с помощью `fastapi.concurrency.run_in_threadpool`). **Ваши расчеты (`ValveCalculator`) являются CPU-bound, поэтому их вызов из асинхронного эндпоинта должен быть обернут.**
    ```python
    # app/api/v1/endpoints/calculations.py
    from fastapi import APIRouter, Depends, HTTPException
    from fastapi.concurrency import run_in_threadpool # Важно!
    from app.schemas.calculation_schema import CalculationParams, CalculationResult
    from app.services.calculation_service import CalculationService # Предполагаем, что ValveCalculator внутри этого сервиса
    # ... другие импорты ...

    router = APIRouter()

    @router.post("/calculate", response_model=CalculationResult)
    async def perform_calculation_endpoint(
        params: CalculationParams,
        # valve_info: ValveInfo, # Предположим, что ValveInfo получается из БД по valve_id в params
        calc_service: CalculationService = Depends(), # Пример зависимости для сервиса
    ):
        try:
            # Получение ValveInfo, если нужно
            # valve_info_obj = await run_in_threadpool(calc_service.get_valve_info, params.valve_id)
            # if not valve_info_obj:
            #     raise HTTPException(status_code=404, detail="Valve not found")

            # Выполнение CPU-bound задачи в отдельном потоке
            # result = await run_in_threadpool(calc_service.run_valve_calculation, params, valve_info_obj)
            
            # Если calc_service.run_valve_calculation уже вызывает ValveCalculator,
            # и ValveCalculator синхронный, то это правильно.
            # Пример:
            # def run_valve_calculation(self, params: CalculationParams, valve_info: ValveInfoModel) -> CalculationResultModel:
            #     calculator = ValveCalculator(params, valve_info)
            #     return calculator.perform_calculations()

            # result = await run_in_threadpool(calculation_service.some_method_that_runs_calculator, params)
            # Этот момент нужно продумать в структуре вашего CalculationService
            # Допустим, у вас есть метод, который принимает CalculationParams
            # и сам находит ValveInfo и запускает калькулятор
            
            # Для простоты, если сервис сам по себе синхронный и инкапсулирует получение ValveInfo и вызов калькулятора
            # ValveCalculator сам по себе синхронный, его методы не async
            
            # Прямой вызов синхронного кода из async эндпоинта (если он не очень долгий, но для расчетов лучше run_in_threadpool)
            # valve_info_data = ... # получить ValveInfo
            # calculator = ValveCalculator(params, valve_info_data)
            # result = await run_in_threadpool(calculator.perform_calculations) # Вот так правильно для CPU-bound
            
            # Более вероятно, что у вас будет сервисный метод:
            result = await run_in_threadpool(calc_service.process_calculation_request, params)

            return result
        except CalculationError as e: # Ваше кастомное исключение из ValveCalculator
            raise HTTPException(status_code=400, detail=str(e))
        except Exception as e: # Общий обработчик
            # Логирование ошибки
            # logger.exception("Unhandled error during calculation endpoint")
            raise HTTPException(status_code=500, detail="Internal server error")
    ```

## 4. Процесс разработки

### 4.1. Система контроля версий (Git)

*   **Обязательно:** Весь код хранится в Git-репозитории.
*   **Ветки (Branching Model):**
    *   `main` (или `master`): Основная стабильная ветка. Прямые коммиты в `main` запрещены (кроме hotfix-релизов по специальной процедуре). Код в `main` всегда должен быть готов к развертыванию.
    *   `develop`: Ветка для интеграции завершенных фич. Из нее создаются релизные ветки.
    *   `feature/<feature-name>` или `feat/<JIRA-ID>-<short-description>`: Ветки для разработки новых фич. Создаются от `develop`.
    *   `bugfix/<bug-name>` или `fix/<JIRA-ID>-<short-description>`: Ветки для исправления багов. Создаются от `develop` или `main` (для hotfix).
    *   `hotfix/<fix-name>`: Для срочных исправлений в `main`.
    *   *Предпочтительная схема именования веток: `[тип]/[JIRA-ID]-[краткое-описание]`, например `feat/PROJ-123-add-user-auth`.*
*   **Коммиты:**
    *   **Атомарные:** Каждый коммит должен представлять собой небольшое логически завершенное изменение.
    *   **Информативные сообщения:** Следуйте [Conventional Commits](https://www.conventionalcommits.org/) или подобному стандарту.
        *   Пример: `feat: добавить возможность расчета для нового типа клапана`
        *   `fix: исправить ошибку округления в расчете энтальпии`
        *   `docs: обновить руководство по стилю кода`
        *   `refactor: улучшить читаемость функции calculate_pressure`
        *   `test: добавить unit-тесты для ValveService`
        *   Тело коммита (если есть) должно объяснять *что* и *почему* было сделано.
    *   **Используйте настоящее время, повелительное наклонение** (например, "Add feature" вместо "Added feature" или "Adds feature").
*   **Pull Requests (PR) / Merge Requests (MR):**
    *   Весь новый код (фичи, багфиксы) должен проходить через Pull Request в ветку `develop` (или `main` для hotfix).
    *   **Описание PR:** Должно быть четким, объяснять цель изменений, ссылаться на задачу в трекере (Jira, Trello и т.д.). Если есть UI изменения, прикладывайте скриншоты.
    *   **Код-ревью:** Обязательно для каждого PR. Минимум один (лучше два) аппрув от других членов команды.
    *   **CI-проверки:** PR должен успешно проходить все CI-проверки (линтеры, тесты, сборка) перед мержем.
    *   **Squash and Merge / Rebase and Merge:** Определитесь со стратегией мержа. "Squash and Merge" часто предпочтительнее для сохранения чистой истории в `develop`/`main`.

### 4.2. Код-ревью

*   **Цель:** Улучшение качества кода, обмен знаниями, выявление потенциальных проблем, обеспечение соответствия стандартам.
*   **Что проверять:**
    *   Соответствие требованиям задачи.
    *   Корректность логики.
    *   Архитектурные решения.
    *   Читаемость и понятность кода.
    *   Соответствие стилю кода.
    *   Наличие и качество тестов.
    *   Отсутствие багов и потенциальных уязвимостей.
    *   Качество документации (docstrings, комментарии).
*   **Для автора PR:**
    *   Перед отправкой на ревью самостоятельно просмотрите свои изменения.
    *   Убедитесь, что все тесты и линтеры проходят.
    *   Кратко опишите изменения в PR.
*   **Для ревьюера:**
    *   Будьте конструктивны и вежливы.
    *   Задавайте вопросы, если что-то непонятно.
    *   Предлагайте улучшения, а не только указывайте на ошибки.
    *   Старайтесь проводить ревью своевременно.
    *   Автоматизируйте проверку стиля с помощью линтеров, чтобы сосредоточиться на более важных аспектах.

### 4.3. Управление задачами

*   Используйте систему управления задачами (GitHub Issues и т.д.).
*   Каждая задача должна быть четко описана, иметь критерии приемки.
*   Связывайте коммиты и PR с задачами.
*   **ВАЖНО** На любое изменение/добавление чего-либо создавайте, пожалуйста, задачу чтобы потом их можно было удобно собирать в отчёты о проделанной работе.

## 5. Безопасность

*   **Никогда не храните секреты (пароли, API-ключи, токены) в коде или репозитории.** Используйте переменные окружения, конфигурационные файлы (не добавляемые в Git), или системы управления секретами (Vault, AWS Secrets Manager и т.д.).
*   **Проверяйте зависимости на уязвимости** (например, с помощью `safety` или GitHub Dependabot).
*   **Валидируйте все входные данные**, особенно поступающие от пользователя или внешних систем.
*   **Следуйте принципу наименьших привилегий.**
*   **Остерегайтесь распространенных уязвимостей** (SQL-инъекции, XSS, CSRF и т.д., если применимо к вашему стеку).

## 6. Документация проекта

*   **README.md:** Корневой `README.md` должен содержать:
    *   Краткое описание проекта.
    *   Инструкции по установке и запуску для разработки.
    *   Инструкции по запуску тестов.
    *   Ссылки на другую важную документацию (API, архитектура).
*   **Архитектурная документация:** (Опционально, но полезно для сложных систем) Диаграммы, описание основных компонентов и их взаимодействия.
*   **API документация:** FastAPI генерирует OpenAPI (Swagger UI на `/docs` и ReDoc на `/redoc`) автоматически. **Убедитесь, что все эндпоинты, параметры и схемы Pydantic хорошо описаны (используйте `title`, `description`, `example` в схемах и параметрах FastAPI).**
*   **Эта Wiki-страница (Руководство по стилю).**

## 7. Инструменты

*   **IDE:** VS Code, PyCharm (с настроенными плагинами для Python, Black, Flake8/Ruff, Mypy, isort).
*   **Система контроля версий:** Git, GitHub.
**CI/CD (Планируется):** Начнем с GitHub Actions для автоматического запуска линтеров и тестов на PR.
    *   *Пример `.github/workflows/ci.yml` будет предоставлен.*
```yaml
# .github/workflows/ci.yml
name: Python CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.9", "3.10", "3.11"] # Укажите ваши версии Python

    steps:
    - uses: actions/checkout@v4
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v5
      with:
        python-version: ${{ matrix.python-version }}
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements-dev.txt # Если у вас есть такой файл
        # или pip install black ruff mypy pytest pytest-cov и другие нужные пакеты
    - name: Lint with Ruff
      run: |
        ruff check .
    - name: Format with Black (check only)
      run: |
        black --check --diff . --line-length=100
    - name: Type check with Mypy
      run: |
        mypy app/ --config-file pyproject.toml # Убедитесь, что mypy настроен в pyproject.toml или mypy.ini
    - name: Test with pytest
      run: |
        pytest --cov=app --cov-report=xml --cov-fail-under=70 tests/ # Установите желаемый порог покрытия
    # - name: Upload coverage reports to Codecov
    #   uses: codecov/codecov-action@v4
    #   with:
    #     token: ${{ secrets.CODECOV_TOKEN }} # (Опционально) для отчетов о покрытии в Codecov
    #     files: coverage.xml
```
*   **Управление зависимостями:** Poetry, PDM или pip+venv, `requirements.txt`.
*   **Линтеры и форматтеры:** Black, Ruff.
*   **Проверка типов:** Mypy.
*   **Тестирование:** pytest, pytest-cov.
*   **Управление задачами:** GitHub.

## 8. Заключение

Следование этому руководству поможет нам создавать качественный, надежный и поддерживаемый продукт. Важно, чтобы каждый член команды понимал и принимал эти правила.