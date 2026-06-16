# Урок 1. Обзор Python как языка

Дата: 2026-06-16.

Связь с программой: `learning/PYTHON_LEARNING_PROGRAM.md`, этап 1.

## Цель урока

Понять Python как язык и среду выполнения до погружения в Django: что такое `.py` файл, модуль, пакет, импорт, точка входа, отступы, базовый синтаксис, функции, классы и исключения. После урока код в `manage.py` должен читаться как понятная Python-программа, а не как магический запуск Django.

## План занятия

Продолжительность: 90-120 минут.

1. Контекст: чем Python отличается от JavaScript/PHP для разработчика с опытом.
2. Как запускается Python-код: интерпретатор, файл, модуль, пакет.
3. Структура `.py` файла: imports, constants, functions, classes, executable block.
4. Синтаксис: отступы, блоки, комментарии, docstring.
5. Имена и объекты: присваивание, ссылки, изменяемость.
6. Базовые типы и коллекции.
7. Управляющие конструкции: `if`, `for`, `while`, `match`.
8. Функции и аргументы.
9. Исключения и context managers.
10. Классы на уровне чтения проектного кода.
11. Type hints: зачем они нужны в проекте.
12. Разбор `manage.py`.
13. Мини-практика и вопросы для самопроверки.

## Что нужно открыть перед уроком

Файлы проекта:

- `manage.py`;
- `config/settings.py`;
- `apps/workorders/policies.py`;
- `apps/workorders/selectors.py`;
- `apps/core/json_utils.py`.

Команды:

```bash
pwd
ls
.venv/bin/python --version
.venv/bin/python -c "print('Python работает')"
```

Если `.venv` еще не создан:

```bash
make venv
make install
```

## Текст урока

### 1. Python как язык и runtime

Python - интерпретируемый язык. На практике это значит, что мы обычно не собираем отдельный исполняемый файл проекта. Мы запускаем интерпретатор Python, а он читает `.py` файлы, загружает модули, выполняет код и обращается к установленным библиотекам.

В этом проекте основной запуск начинается с файла `manage.py`. Когда мы пишем:

```bash
.venv/bin/python manage.py check
```

происходит простая вещь: интерпретатор `.venv/bin/python` открывает файл `manage.py`, выполняет его сверху вниз, а аргументы `manage.py check` доступны программе через `sys.argv`.

Для сравнения:

- в JavaScript роль runtime часто выполняет Node.js или браузер;
- в PHP код часто запускается веб-сервером или `php` CLI;
- в Python здесь runtime - это интерпретатор из `.venv`, а Django уже библиотека поверх него.

Важный вывод: Django не заменяет Python. Django - это набор Python-пакетов, функций и классов.

### 2. Файл, модуль, пакет

Обычный файл с расширением `.py` в Python называется модулем. Например:

```text
manage.py
config/settings.py
apps/workorders/policies.py
```

Каждый из этих файлов можно рассматривать как отдельный модуль с именами, функциями, классами и импортами.

Пакет - это каталог с Python-модулями. Обычно пакет содержит файл `__init__.py`. Например:

```text
config/
  __init__.py
  settings.py
  urls.py

apps/
  workorders/
    __init__.py
    models.py
    services.py
```

Импорт связывает один модуль с другим:

```python
import os
from pathlib import Path
from django.core.exceptions import ImproperlyConfigured
```

Такой код означает:

- `import os` загружает модуль `os`;
- `from pathlib import Path` берет имя `Path` из модуля `pathlib`;
- `from django.core.exceptions import ImproperlyConfigured` берет класс исключения из Django.

### 3. Структура Python-файла

Типичный `.py` файл в проекте читается сверху вниз:

1. Импорты стандартной библиотеки.
2. Импорты внешних библиотек.
3. Импорты модулей проекта.
4. Константы и настройки.
5. Функции.
6. Классы.
7. Редкий исполняемый блок в конце файла.

Пример из `manage.py`:

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys
```

Первая строка помогает Unix-системам понять, чем запускать файл, если он исполняемый. Вторая строка - docstring, строка документации модуля. Затем идут импорты.

### 4. Отступы и блоки

В Python отступы являются частью синтаксиса. Фигурных скобок для блоков нет.

```python
def main():
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
    execute_from_command_line(sys.argv)
```

Тело функции - это строки с отступом. Если отступ сломан, программа не запустится.

То же правило работает для `if`, `for`, `while`, `try`, `class`:

```python
if DEBUG:
    print("Режим разработки")
else:
    print("Production")
```

Практическое правило: в проектном Python используем 4 пробела на уровень отступа.

### 5. Имена, присваивание и объекты

В Python переменная - это имя, которое ссылается на объект.

```python
name = "portal"
count = 3
items = ["one", "two"]
```

Здесь `name`, `count`, `items` - имена. Строка, число и список - объекты.

Главное отличие, которое часто важно после JavaScript/PHP: присваивание не копирует объект само по себе.

```python
a = [1, 2]
b = a
b.append(3)
print(a)
```

Результат:

```text
[1, 2, 3]
```

`a` и `b` указывают на один и тот же список. Список изменяемый.

А строка неизменяемая:

```python
title = "Portal"
title = title.upper()
```

`upper()` не меняет старую строку. Она возвращает новую строку, и имя `title` начинает ссылаться на нее.

### 6. Базовые типы

Чаще всего в проекте встречаются:

```python
is_enabled = True
count = 10
ratio = 0.95
title = "Корпоративный портал"
items = ["a", "b", "c"]
pair = ("code", "title")
payload = {"status": "ok", "count": 3}
codes = {"open", "closed"}
missing = None
```

Коротко:

- `list` - изменяемый список;
- `tuple` - неизменяемая последовательность;
- `dict` - словарь ключ-значение;
- `set` - множество уникальных значений;
- `None` - отсутствие значения.

Проверка на `None` пишется так:

```python
if value is None:
    ...
```

Сравнение значений:

```python
if status == "open":
    ...
```

`is` проверяет идентичность объекта, `==` проверяет равенство значений. Для строк, чисел и бизнес-значений почти всегда нужен `==`. Для `None` нужен `is None`.

### 7. Truthiness

В Python многие значения можно проверять напрямую:

```python
if items:
    print("Список не пустой")

if not errors:
    print("Ошибок нет")
```

Ложными считаются:

- `False`;
- `None`;
- `0`;
- пустая строка `""`;
- пустые коллекции `[]`, `{}`, `set()`, `()`.

Это похоже на JavaScript/PHP по идее, но конкретные правила отличаются. В проектном коде лучше писать проверки так, чтобы намерение было очевидно:

```python
if user_id is None:
    ...

if not allowed_roles:
    ...
```

### 8. Управляющие конструкции

Условие:

```python
if status == "open":
    label = "Открыта"
elif status == "closed":
    label = "Закрыта"
else:
    label = "Неизвестно"
```

Цикл по коллекции:

```python
for item in items:
    print(item)
```

Цикл с индексом:

```python
for index, item in enumerate(items):
    print(index, item)
```

Цикл по словарю:

```python
for key, value in payload.items():
    print(key, value)
```

`match` полезен для выбора по форме значения:

```python
match status:
    case "open":
        label = "Открыта"
    case "closed":
        label = "Закрыта"
    case _:
        label = "Неизвестно"
```

В проекте чаще встречаются `if` и словари правил, но `match` важно узнавать при чтении современного Python.

### 9. Функции

Функция объявляется через `def`:

```python
def normalize_status(status):
    return status.strip().lower()
```

Аргументы могут быть позиционными и именованными:

```python
def build_label(code, *, fallback="Неизвестно"):
    if not code:
        return fallback
    return code.upper()
```

Звездочка `*` означает: `fallback` нужно передавать только по имени.

```python
build_label("open", fallback="Нет статуса")
```

Такой прием часто полезен для читаемости, особенно когда функция принимает несколько настроек.

Опасное место Python - изменяемые значения по умолчанию:

```python
def bad_append(value, items=[]):
    items.append(value)
    return items
```

Так писать нельзя: один и тот же список будет переиспользоваться между вызовами.

Правильно:

```python
def good_append(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items
```

### 10. Comprehensions и генераторы

Python часто обрабатывает коллекции компактно.

Список:

```python
codes = [" open ", "closed", ""]
normalized = [code.strip().lower() for code in codes if code.strip()]
```

Словарь:

```python
labels = {code: code.upper() for code in normalized}
```

Генератор:

```python
non_empty_codes = (code.strip() for code in codes if code.strip())
```

Список сразу строит все значения в памяти. Генератор выдает значения по одному. На старте достаточно уметь читать оба варианта.

### 11. Исключения

Исключение - это способ остановить обычный ход выполнения и передать ошибку выше.

Пример из `manage.py`:

```python
try:
    from django.core.management import execute_from_command_line
except ImportError as exc:
    raise ImportError(
        "Couldn't import Django. Are you sure it's installed and "
        "available on your PYTHONPATH environment variable? Did you "
        "forget to activate a virtual environment?"
    ) from exc
```

Смысл:

1. Попробовать импортировать Django-функцию.
2. Если импорт не удался, поймать `ImportError`.
3. Выбросить новое, более понятное исключение.
4. `from exc` сохраняет исходную причину ошибки.

В проектном коде нельзя бездумно проглатывать исключения:

```python
try:
    risky_operation()
except Exception:
    pass
```

Такой код скрывает сбой. Обычно нужно либо обработать конкретную ошибку, либо залогировать, либо вернуть управляемый результат.

### 12. Context managers и `with`

`with` управляет ресурсом: открыть, использовать, корректно закрыть.

```python
from pathlib import Path

path = Path("example.txt")
with path.open("w", encoding="utf-8") as file:
    file.write("hello")
```

Даже если внутри блока будет ошибка, файл будет закрыт корректно.

В Django и Python-проектах похожий принцип используется для транзакций, временных файлов, блокировок и сетевых соединений.

### 13. Классы на уровне чтения

Класс задает тип объектов с данными и поведением:

```python
class StatusLabel:
    def __init__(self, code, title):
        self.code = code
        self.title = title

    def display(self):
        return f"{self.code}: {self.title}"
```

`self` - текущий объект. Вызов:

```python
label = StatusLabel("open", "Открыта")
print(label.display())
```

На первом уроке не нужно глубоко уходить в ООП. Важно читать:

- где объявлен класс;
- какие данные он хранит;
- какие методы у него есть;
- кто создает объект;
- кто вызывает методы.

В Django модели, формы, views и настройки часто оформлены классами.

### 14. Type hints

Type hints - подсказки типов:

```python
def normalize_status(status: str | None) -> str:
    if status is None:
        return ""
    return status.strip().lower()
```

Они помогают читать границы функции:

- `status: str | None` - вход может быть строкой или `None`;
- `-> str` - функция возвращает строку.

Python не превращается от этого в TypeScript. Подсказки не заменяют тесты и не всегда проверяются во время выполнения. Но они сильно помогают читать проектный код.

### 15. Разбор `manage.py`

Файл:

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys
```

Здесь:

- `os` нужен для переменных окружения;
- `sys` нужен для аргументов командной строки;
- docstring объясняет назначение файла.

Дальше:

```python
def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')
```

Функция `main()` задает переменную окружения `DJANGO_SETTINGS_MODULE`, если она еще не задана. Значение `config.settings` говорит Django: настройки проекта лежат в модуле `config/settings.py`.

Дальше:

```python
try:
    from django.core.management import execute_from_command_line
except ImportError as exc:
    raise ImportError(...) from exc
```

Django импортируется только внутри функции. Если виртуальная среда не активирована или зависимости не установлены, пользователь получает понятную ошибку.

Последняя рабочая строка функции:

```python
execute_from_command_line(sys.argv)
```

Она передает Django аргументы командной строки. Например:

```bash
.venv/bin/python manage.py check
```

`sys.argv` примерно такой:

```python
["manage.py", "check"]
```

Финал:

```python
if __name__ == '__main__':
    main()
```

Когда файл запускают напрямую, Python задает специальное имя модуля `__main__`. Поэтому условие истинно и вызывается `main()`.

Если бы `manage.py` импортировали как модуль из другого файла, `__name__` был бы не `__main__`, и `main()` сам не запустился бы.

Главный вывод: `manage.py` - обычный Python-файл. Он задает настройки, импортирует Django и передает ему команду.

## Мини-практика

### Задание 1. Запуск коротких выражений

Выполнить:

```bash
.venv/bin/python -c "items = ['open', 'closed']; print([item.upper() for item in items])"
```

Ожидаемый смысл результата: Python создал список строк, прошел по нему циклом внутри list comprehension и напечатал новый список.

### Задание 2. Проверка изменяемости

Выполнить:

```bash
.venv/bin/python -c "a = [1, 2]; b = a; b.append(3); print(a)"
```

Ответить письменно в `learning/notes/python-language-overview.md`: почему изменился `a`, хотя вызывали `append` у `b`.

### Задание 3. Прочитать `manage.py`

Открыть `manage.py` и выписать:

- какие модули импортируются;
- какая функция объявлена;
- какая переменная окружения задается;
- где вызывается `main()`;
- что будет, если Django не установлен.

### Задание 4. Найти Python-пакеты проекта

Найти каталоги с `__init__.py`:

```bash
find config apps services -name "__init__.py" | head -50
```

Ответить:

- какие из них похожи на основные пакеты проекта;
- какие из них являются Django-приложениями;
- почему `config/settings.py` можно указать как `config.settings`.

## Вопросы для самопроверки

1. Чем `.py` файл отличается от Python-пакета?
2. Почему Python-код чувствителен к отступам?
3. Что делает `import os`?
4. Чем `is None` отличается от `== None`, и почему в проекте нужен `is None`?
5. Почему `items=[]` в аргументах функции - плохая идея?
6. Что делает `try/except` в `manage.py`?
7. Что значит `if __name__ == "__main__"`?
8. Почему Django в этом проекте является Python-библиотекой, а не отдельным языком?
9. Как `manage.py` понимает, где лежат настройки проекта?
10. Какие части `config/settings.py` уже читаются как обычный Python?

## Домашняя работа

1. Создать файл `learning/notes/python-language-overview.md`.
2. Записать туда:
   - 10 ключевых отличий Python от JavaScript/PHP;
   - краткое объяснение `manage.py` своими словами;
   - 5 вопросов, которые остались непонятными.
3. Прочитать первые 80 строк `config/settings.py` и отметить:
   - импорты;
   - константы;
   - использование `Path`;
   - чтение переменных окружения через `os.environ`.

Проверочные команды:

```bash
.venv/bin/python --version
.venv/bin/python manage.py check
git check-ignore -v learning/PYTHON_LEARNING_PROGRAM.md
git check-ignore -v learning/LESSON_01_PYTHON_LANGUAGE_OVERVIEW.md
```

## Критерий завершения урока

Урок считается пройденным, если:

- `manage.py` можно объяснить построчно;
- понятно, что такое модуль, пакет, импорт и точка входа;
- понятно, как Python хранит имена и объекты;
- есть личная заметка в `learning/notes/python-language-overview.md`;
- можно открыть новый `.py` файл проекта и отделить импорты, настройки, функции, классы и исполняемый код.
