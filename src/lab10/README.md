# ЛР10 — Структуры данных: Stack, Queue, Linked List и бенчмарки

## Теория

**Стек (LIFO)** - структура данных, работающая по принципу LIFO (Last In, First Out - «последним пришёл, первым вышел»). Элементы добавляются и удаляются с одного конца. Стек реализован на `list`, его вершина - последний элемент списка.

**Очередь (FIFO)** - структура данных, работающая по принципу FIFO (First In, First Out - «первым пришёл, первым вышел»). Элементы добавляются в конец, а удаляются с начала. Очередь реализована на `collections.deque`, которая позволяет работать с обоими концами.

**Односвязный список** - цепочка узлов, каждый содержит значение (`value`) и ссылку (`next`) на следующий узел. У последнего узла ссылка равна `None`. Весь список задаётся головой (`head`) - ссылкой на первый узел. Пустой список обозначается `None`. При добавлении или удалении первого узла голова может измениться.

**Сложность (O-нотация)** - показывает, как растёт количество операций при увеличении данных. `O(1)` - не зависит от их количества, `O(n)` - растёт пропорционально, `O(n²)` - при увеличении данных в 10 раз количество операций может вырасти примерно в 100 раз.


## Сложность операций

| Операция | Сложность |
|---|---|
| Стек: `push`, `pop`, `peek` | `O(1)` |
| Очередь на `deque`: `enqueue`, `dequeue`, `peek` | `O(1)` |
| Очередь на `list`: `pop(0)` | `O(n)` |
| Список: `ll_prepend` | `O(1)` |
| Список: `ll_append`, `ll_insert`, `ll_remove`, доступ по индексу, `ll_length` | `O(n)` |
| Список: `ll_reverse`, `ll_to_list`, `ll_from_list`, `ll_repr` | `O(n)` |
| `list.insert(0, x)` | `O(n)` |


## Задание А

### structures.py

```python

    from collections import deque

    # СТЕК

    def stack_push(st, item):
        '''Добавить элемент на вершину стека'''
        st.append(item)


    def stack_pop(st):
        '''Снять верхний элемент стека и вернуть его'''
        if not st:
            raise IndexError('Стек пуст')
        return st.pop()


    def stack_peek(st):
        '''Вернуть верхний элемент без удаления.'''
        if not st:
            return None
        return st[-1]


    def stack_is_empty(st: list)-> bool:
        '''Проверить пустоту стека'''
        return not st

    # ОЧЕРЕДЬ

    def queue_enqueue(q, item):
        '''Добавить элемент в конец очереди'''
        q.append(item)


    def queue_dequeue(q):
        '''Снять первый элемент очереди и вернуть его'''
        if not q:
            raise IndexError('Пустая очередь')
        return q.popleft()


    def queue_peek(q):
        """Вернуть первый элемент без удаления. Для пустой очереди возвращает None."""
        if not q:
            return None
        return q[0]


    def queue_is_empty(q) -> bool:
        '''Проверить пустоту очереди'''
        return not q


    # Задача на стек

    def is_balanced(s: str) -> bool:
        '''Проверить скобки через стек'''
        st = []

        # закрывающая скобка: какая открывающая должна быть на вершине стека
        pairs=  {")": "(", "]": "[", "}": "{"}
        for char in s:
            if char in '({[':
                stack_push(st, char)
            elif char in pairs:
                #стек не должен быть пуст, а на вершине - пара скобки
                if stack_is_empty(st) or stack_peek(st)!=pairs[char]:
                    return False
                stack_pop(st)

        # если стек не пустой - есть незакрытые скобки
        return stack_is_empty(st)


    if __name__ == "__main__":
        print('Стек')
        st = []
        stack_push(st, 1)
        stack_push(st, 2)
        stack_push(st, 3)
        print('после push 1, 2, 3:', st)
        print('peek:', stack_peek(st))
        print('pop:', stack_pop(st), '->', st)
        print('is_empty:', stack_is_empty(st))
        print('peek пустого стека:', stack_peek([]))
        try:
            stack_pop([])
        except IndexError as e:
            print('pop пустого стека -> IndexError:', e)

        print("="*60)

        print('Очередь')
        q = deque()
        queue_enqueue(q, '4')
        queue_enqueue(q, '5')
        queue_enqueue(q, '6')
        print('после enqueue 4, 5, 6:', list(q))
        print('peek:', queue_peek(q))
        print('dequeue:', queue_dequeue(q), '->', list(q))
        print('is_empty:', queue_is_empty(q))
        try:
            queue_dequeue(deque())
        except IndexError as e:
            print('dequeue пустой очереди -> IndexError:', e)

        print("="*60)
        
        print('Последовательность скобок')
        for text in ["([]{})", "([)]", "((", "", "a*(b)*[c]", ")("]:
            print(f"{text} -> {is_balanced(text)}")
```


1. **Стек на `list`:** `stack_push()` добавляет элемент через `append()`, `stack_pop()` удаляет через `pop()`, `stack_peek()` возвращает верхний элемент, `stack_is_empty()` проверяет пустоту. Основные операции — `O(1)`. Создание: `st = []`.

2. **Пустой стек:** `stack_pop()` возбуждает `IndexError` с понятным сообщением, `stack_peek()` возвращает `None`.

3. **Очередь на `deque`:** `queue_enqueue()` добавляет элемент через `append()`, `queue_dequeue()` удаляет через `popleft()`, `queue_peek()` возвращает первый элемент, `queue_is_empty()` проверяет пустоту. Основные операции — `O(1)`. Создание: `q = deque()`.

4. **Пустая очередь:** `queue_dequeue()` возбуждает `IndexError` с понятным сообщением, `queue_peek()` возвращает `None`.

5. **`is_balanced(s)`:** проверяет правильность скобок `()`, `[]`, `{}` за один проход со стеком. Открывающие скобки добавляются в стек, закрывающие проверяются на соответствие. В конце стек должен быть пустым, остальные символы игнорируются.

![Скрин 1](../../images/lab10/1.png)


## Задание В

### linked_list.py

```python

    class Node:
        def __init__(self, value, next=None):
            self.value = value
            self.next = next


    def ll_prepend(head, value):
        '''Добавить узел в начало(за O(1) ) и вернуть голову'''
        return Node(value, head)

    def ll_from_list(values):
        '''Собрать связный список из обычного списка с сохранением порядка. O(n)'''
        head = None
        for value in reversed(values):
            head = ll_prepend(head, value)
        return head


    def ll_to_list(head):
        '''Вернуть значения узлов от головы к хвосту обычным списком. O(n)'''
        values = []
        current = head
        while current is not None:
            values.append(current.value)
            current = current.next
        return values


    def ll_length(head):
        '''Количество узлов, проходом от головы ( O(n) )'''
        count = 0
        current = head
        while current is not None:
            count += 1
            current = current.next
        return count

    def ll_append(head, value):
        '''Добавить элемент в конец( проходом от головы, O(n) ) и вернуть голову'''
        new_node = Node(value)
        if head is None:
            return new_node
        current = head
        while current.next is not None:
            current = current.next
        current.next = new_node
        return head


    def ll_insert(head, idx, value) -> Node:
        '''Вставить элемент, чтобы он оказался на позиции idx, и вернуть голову.
        Индекс от нуля и до длины. O(n)
        '''
        if idx < 0 or idx > ll_length(head):
            raise IndexError(f'Индекс {idx} вне диапазона для списка длины {ll_length(head)}')

        if idx == 0:
            return ll_prepend(head, value)

        # Идем к индексу, который будет стоять перед новым
        current = head
        for _ in range(idx - 1):
            current = current.next

        current.next= Node(value, current.next)

        return head


    def ll_remove(head, value):
        '''Удалить первое вхождение value. Возвращает голову. Если значения нет в списке — ValueError.'''

        if head is None:
            raise ValueError(f"значение {value} не найдено: список пуст")

        if head.value == value:
            return head.next

        current = head
        while current.next is not None:
            if current.next.value == value:
                current.next = current.next.next  # перешагнуть через удаляемый узел
                return head
            current = current.next

        raise ValueError(f"значение {value} не найдено")


    def ll_reverse(head: Node | None) -> Node | None:
        '''Разворачивает список на месте(без копий). Возвращает новую голову.'''

        prev = None      #предыдущий
        cur = head       #текущий ставим на старую голову
        while cur is not None:
            nxt = cur.next      #запоминаем следующий узел
            cur.next = prev
            prev = cur
            cur = nxt
        return prev


    def ll_repr(head):
        """Строка вида [1] -> [2] -> [3] -> None; для пустого списка - None."""
        parts = []
        cur = head
        while cur is not None:
            parts.append(f"[{cur.value}]")
            cur = cur.next
        parts.append("None")
        return " -> ".join(parts)


    if __name__ == "__main__":

        print("связный список")
        head = ll_from_list([1, 2, 3])
        print("from_list:", ll_repr(head))
        print("to_list:", ll_to_list(head), "длина:", ll_length(head))
        head = ll_prepend(head, 0)
        print("prepend 0:", ll_repr(head))
        head = ll_append(head, 4)
        print("append 4: ", ll_repr(head))
        head = ll_insert(head, 2, 99)
        print("insert(2, 99):", ll_repr(head))
        head = ll_remove(head, 99)
        print("remove 99:", ll_repr(head))
        head = ll_remove(head, 0)
        print("remove 0 (голова):", ll_repr(head))

        print("ll_reverse")
        head = ll_from_list([1, 2, 3, 4])
        print("до:   ", ll_repr(head))
        head = ll_reverse(head)
        print("после:", ll_repr(head))

        try:
            ll_remove(head, 100)
        except ValueError as e:
            print("ValueError:", e)

        try:
            ll_insert(head, 10, 5)
        except IndexError as e:
            print("IndexError:", e)

        print("пустой список:", ll_repr(None), "|", ll_repr(ll_from_list([])))

```

1. **`Node`:** класс узла с конструктором `__init__` и двумя полями: `value` — значение, `next` — ссылка на следующий узел. Других методов нет.

2. **`ll_from_list`:** собирает связный список из обычного списка, проходя по значениям с конца. Для пустого списка возвращает `None`.

3. **`ll_to_list` и `ll_length`:** проходят по цепочке от `head` через `cur.next`: первая функция собирает значения в обычный список, вторая считает количество узлов.

4. **`ll_prepend`:** создаёт новый узел, который указывает на старую голову. Возвращает новую голову за `O(1)`.

5. **`ll_append`:** для пустого списка возвращает новый узел. Иначе доходит до последнего узла и подключает новый в конец за `O(n)`.

6. **`ll_insert`:** проверяет допустимость индекса, при `idx == 0` создаёт новую голову. В остальных случаях доходит до узла перед нужной позицией и вставляет новый узел, сохраняя цепочку. При неверном индексе возбуждает `IndexError`.

7. **`ll_remove`:** удаляет первое вхождение значения. Если удаляется голова, возвращает `head.next`, иначе переключает ссылку предыдущего узла через удаляемый. Если значение не найдено, возбуждает `ValueError`.

8. **`ll_reverse`:** разворачивает список на месте с помощью трёх ссылок `prev`, `cur`, `nxt`. Меняет связи между узлами без создания новых и возвращает новую голову.

9. **`ll_repr`:** формирует строку вида `[1] -> [2] -> [3] -> None`. Для пустого списка возвращает `None`.

![Скрин 2](../../images/lab10/2.png)


## Задание С

### bench.py

```python
    import timeit
    from collections import deque

    from src.lab04.io_txt_csv import ensure_parent_dir, write_csv
    from src.lab10.linked_list import ll_prepend

    SIZES = (10_000, 100_000)

    def bench_queue(n: int) -> tuple[float, float]:
        '''Измерить n удалений из начала list и deque'''
        lst = list(range(n))
        dq = deque(range(n))
        t_list = timeit.timeit(lambda: lst.pop(0), number=n)
        t_deque = timeit.timeit(lambda: dq.popleft(), number=n)
        return t_list, t_deque


    def bench_prepend(n: int) -> tuple[float, float]:
    '''Измерить время n вставок в начало list и связного списка'''

        def fill_list() -> None:
            lst = []
            for i in range(n):
                lst.insert(0, i)

        def fill_linked_list() -> None:
            head = None
            for i in range(n):
                head = ll_prepend(head, i)

        t_list = timeit.timeit(fill_list, number=1)
        t_ll = timeit.timeit(fill_linked_list, number=1)

        return t_list, t_ll


    def main() -> None:
        '''Сравниваем структуры и сохраняем CSV'''

        rows = []
        for n in SIZES:
            for operation, fn in (('queue', bench_queue),('prepend', bench_prepend)):
                t_list, t_other = fn(n)
                speedup = t_list / t_other
                rows.append((operation,n,f'{t_list:.6f}',f'{t_other:.6f}',f'{speedup:.2f}'))

        print(f"{'operation':<16} {'n':<8} {'list, c':<12} {'deque/ll, c':<14} {'во сколько раз':<16}")
        print('-' * 68)
        for operation, n, t_list, t_other, speedup in rows:
            print(f'{operation:<16} {n:<8} {t_list:<12} {t_other:<14} {speedup:<16}')

        ensure_parent_dir("data/lab10/bench.csv")
        write_csv(rows,"data/lab10/bench.csv",header=("operation", "n", "list_seconds", "deque_or_ll_seconds", "ratio"))

    
    if __name__ == '__main__':
        main()
```

1. **`bench_queue(n)`:** измеряет время `n` удалений из начала `list` через `pop(0)` и `deque` через `popleft()`. Начальные данные создаются до замера.

2. **`bench_prepend(n)`:** сравнивает `n` вставок в начало `list` и связного списка через `ll_prepend()`. Для каждой структуры создаётся отдельная функция, которая выполняет все вставки. Замер проводится через `timeit` с `number=1`.

3. **`main()`:** запускает оба бенчмарка для размеров `10 000` и `100 000`, сохраняет результаты в `rows` и рассчитывает отношение времени `list` к времени второй структуры.

4. **Вывод результатов:** таблица печатается в консоль, результаты записываются в `data/lab10/bench.csv` через `write_csv` из ЛР4. `ensure_parent_dir` создаёт папку для файла, если её ещё нет.


## Способ запуска:

    python -m src.lab10.bench

### Результат:

![Скрин 2](../../images/lab10/3.png)


## Выводы по бенчмаркам:

Почему pop(0) медленный. Обычный list хранит ссылки на элементы в одном непрерывном массиве. Когда убирают первый элемент, все остальные приходится сдвинуть на одно место влево. Поэтому одна операция занимает время, пропорциональное длине списка (O(n)).

Почему ll_prepend не замедляется с ростом n. Для добавления в начало не нужно трогать остальные узлы. Функция создаёт один новый узел, записывает в его next старую голову и возвращает этот узел как новую голову. Количество действий всегда одинаковое и не зависит от длины списка (O(1)).







