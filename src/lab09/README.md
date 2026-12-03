# ЛР9 — «База данных» на CSV: CRUD-функции над students.csv и CLI

## Задание А - group.py


### `ensure_storage(path)`

```python
def ensure_storage(path):
    """Создаёт CSV-файл с заголовком, если хранилища ещё нет."""
    path = Path(path)
    if not path.exists():
        save_students(path, [])
```

Функция проверяет, существует файл или нет. Если файл отсутствует, создаёт его с заголовком.

### `load_students(path)`

```python
def load_students(path) -> list[dict]:
    """Читает все записи из CSV. Каждая строка проходит через student_from_dict."""
    path = Path(path)

    if not path.is_file():
        raise FileNotFoundError(f"Файл не найден: {path}")

    students = []

    with open(path, encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)

        if reader.fieldnames is None:
            raise ValueError("В CSV нет строки-заголовка")

        if reader.fieldnames != list(HEADER):
            raise ValueError(f"Неверный заголовок CSV: {reader.fieldnames}, "
                             f"ожидается {HEADER}")

        for number, row in enumerate(reader, start=2):
            if None in row:
                raise ValueError(f"Строка {number}: лишние колонки")

            try:
                students.append(student_from_dict(row))
            except (ValueError, KeyError, TypeError) as e:
                raise ValueError(f"Строка {number}: {e}") from e

    return students
```

Читает CSV-файл, проверяет наличие заголовка, правильность названий и порядка столбцов, а также наличие лишних колонок. Каждая запись проходит проверку и преобразование через `student_from_dict()`. Возвращает список словарей.

### `save_students(path, students)`

```python
def save_students(path, students):
    """Перезаписывает файл целиком."""
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=HEADER)
        writer.writeheader()
        writer.writerows(students)
```

Перезаписывает весь CSV-файл, создаёт необходимые папки, записывает заголовок и все записи студентов.

### `add_student(path, student)`

```python
def add_student(path, student):
    """Валидирует запись студента и дописывает её в конец CSV файла."""
    validate_student(student)
    students = load_students(path)
    students.append(student_to_dict(student))
    save_students(path, students)
```

Валидирует запись студента и добавляет её в конец списка. Затем сохраняет весь список в CSV-файл.

### `list_students(path, sort_by=None)`

```python
def list_students(path, sort_by=None):
    students = load_students(path)
    if sort_by is None:
        return students

    if sort_by not in ("fio", "gpa"):
        raise ValueError("Недопустимый параметр сортировки. Используйте 'fio' или 'gpa'.")

    return sorted(students, key=lambda x: x[sort_by])
```

Сортирует список студентов по `fio` или `gpa` по возрастанию либо возвращает список без сортировки.

### `find_students(path, substr)`

```python
def find_students(path, substr: str) -> list[dict]:
    """Ищет студентов по подстроке в ФИО без учёта регистра."""
    students = load_students(path)
    search_text = substr.casefold()
    return [s for s in students if search_text in s["fio"].casefold()]
```

Возвращает студентов, у которых `substr` входит в `"fio"`. Регистр не учитывается.

### `remove_student(path, fio)`

```python
def remove_student(path, fio: str) -> int:
    """Удаляет все записи с таким ФИО и возвращает их количество."""

    students = load_students(path)
    initial_count = len(students)

    students = [s for s in students if s["fio"].casefold() != fio.casefold()]

    removed_count = initial_count - len(students)
    if removed_count > 0:
        save_students(path, students)

    return removed_count
```

Удаляет все записи с ФИО, указанным пользователем. Регистр не учитывается. Возвращает количество удалённых записей.

### `update_student(path, fio, **fields)`

```python
def update_student(path, fio: str, **fields):
    """Обновляет поля первой записи с таким ФИО. True, если запись найдена."""
    for key in fields:
        if key not in HEADER:
            raise KeyError(f"Неизвестное поле: {key}")

    students = load_students(path)

    for i in range(len(students)):
        if students[i]["fio"].casefold() == fio.casefold():
            new_rec = dict(students[i])
            new_rec.update(fields)
            students[i] = student_from_dict(new_rec)
            save_students(path, students)
            return True

    return False
```

Функция обновляет запись первого студента с заданным ФИО по указанным параметрам. Проверяет допустимость полей и валидирует результат. Возвращает `True`, если студент найден и обновлён, и `False`, если не найден.

## Задание В - cli_students.py
```python
    import argparse
    import sys

    from src.lab08.models import make_student, format_student
    from src.lab09.group import ensure_storage, add_student, list_students, find_students, remove_student, update_student

    DEFAULT_DB = "data/lab09/students.csv"


    def fail(message):
        """Печатает ошибку в stderr и завершает программу с кодом 1."""
        print(f"Ошибка: {message}", file=sys.stderr)
        raise SystemExit(1)


    def main():

        common = argparse.ArgumentParser(add_help=False)
        common.add_argument("--db", default=DEFAULT_DB, help=f"путь к CSV-хранилищу (по умолчанию {DEFAULT_DB})")

        parser = argparse.ArgumentParser(description="CLI для хранилища студентов (CSV)")
        sub = parser.add_subparsers(dest="cmd")

        p = sub.add_parser("add", parents=[common], help="Добавить студента")
        p.add_argument("--fio", required=True)
        p.add_argument("--birthdate", required=True, help="YYYY-MM-DD")
        p.add_argument("--group", required=True)
        p.add_argument("--gpa", type=float, required=True, help="от 0 до 5")

        p = sub.add_parser("list", parents=[common], help="Вывести всех студентов")
        p.add_argument("--sort", choices=["fio", "gpa"], help="сортировка")

        p = sub.add_parser("find", parents=[common], help="Поиск по подстроке в ФИО")
        p.add_argument("--q", required=True, help="подстрока (без учёта регистра)")

        p = sub.add_parser("remove", parents=[common], help="Удалить студента по ФИО")
        p.add_argument("--fio", required=True)

        p = sub.add_parser("update", parents=[common], help="Обновить поля студента")
        p.add_argument("--fio", required=True)
        p.add_argument("--gpa", type=float)
        p.add_argument("--group")
        p.add_argument("--birthdate")

        args = parser.parse_args()
        if args.cmd is None:
            parser.error("нужно указать подкоманду: add, list, find, remove или update")

        try:
            ensure_storage(args.db)

            if args.cmd == "add":
                student = make_student(args.fio, args.birthdate, args.group, args.gpa)
                add_student(args.db, student)
                print(f"Добавлен: {format_student(student)}")

            elif args.cmd == "list":
                students = list_students(args.db, args.sort)
                if not students:
                    print("Студентов нет")
                for s in students:
                    print(format_student(s))

            elif args.cmd == "find":
                students = find_students(args.db, args.q)
                if not students:
                    print("Ничего не найдено")
                for s in students:
                    print(format_student(s))

            elif args.cmd == "remove":
                print(f"Удалено записей: {remove_student(args.db, args.fio)}")

            elif args.cmd == "update":
                fields = {}
                if args.gpa is not None:
                    fields["gpa"] = args.gpa
                if args.group is not None:
                    fields["group"] = args.group
                if args.birthdate is not None:
                    fields["birthdate"] = args.birthdate
                if not fields:
                    parser.error("укажите хотя бы одно поле для обновления: --gpa, --group или --birthdate")
                if update_student(args.db, args.fio, **fields):
                    print(f"Обновлено: {args.fio}")
                else:
                    fail(f"студент не найден: {args.fio}")

        except KeyError as e:
            fail(e.args[0])
        except (ValueError, FileNotFoundError) as e:
            fail(e)


    if __name__ == "__main__":
        main()
```


- Параметр **`--db`** задан один раз в родительском парсере `common` (`add_help=False`), чтобы не было конфликта со справкой основного парсера. Параметр подключён ко всем подкомандам через `parents=[common]`. По умолчанию установлено `data/lab09/students.csv`.

- Подкоманды: **`add`, `list`, `find`, `remove`, `update`** создаются через `add_subparsers(dest="cmd")`. У `add` все поля обязательные, у `update` обязателен `--fio`, остальные поля необязательные. Параметр `--sort` ограничен `choices=["fio", "gpa"]`.

- Функция **`fail()`** печатает `Ошибка: ...` в `stderr` и завершает программу с **кодом 1**. Программа обрабатывает **`ValueError`** (невалидные данные), **`KeyError`** (неизвестное поле) и **`FileNotFoundError`** (файл не найден). Ошибки аргументов (например, `update` без полей или неверный `--sort`) обрабатывает **`argparse`**, код возврата — **2**.

## Работа парсера

#### Блок создания csv и добавления студентов

![Скрин 1](../../images/lab09/1.png)

#### Блок взаимодействия с созданным набором записей

![Скрин 2](../../images/lab09/2.png)

#### Что осталось в csv после удаления записи студента

![Скрин 3](../../images/lab09/3.png)

#### Обработка ошибок
Неверный gpa и несуществующая дата

![Скрин 4](../../images/lab09/4.png)