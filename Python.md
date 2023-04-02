## Типы данных

Тип данных | Определение в Python | Значение | Вариант использования
-- | -- | -- | --
Целые числа | int | -3, -2, -1, 0, 1, 2, 3 | a = int(input())
Вещественные числа | float | -1.5, -1.1, 0.6, 1.7 | a = float(input())
Комплексные числа | complex | −5i, 3+2i | a = complex(input())
Булевы значения | True, False | True, False | flag = True
NoneType | None | None | a = None
Строка | str | 'abracadabra' | a = str(5)
Список | list | [1, 2, 3], ['a', 'b', 'c'] | a = list(('a', 'b', 'c'))
Кортеж | tuple | ('red', 'blue', 'green') | a = tuple(('red', 'blue', 'green'))
Изменяемое множество | set | {'black', 'blue', 'white'}, {1, 3, 9, 7} | a = set(('black', 'blue', 'white'))
Неизменяемое множество | frozenset | {'red', 'blue', 'green'}, {2, 3, 9, 5} | a = frozenset((2, 5, 3, 9))
Диапазон | range | 0, 1, 2, 3, 4, 5 | a = range(6)
Словарь | dict | {'color': 'red', 'model': 'VC6', 'dimensions': '30x50'} | a = dict(color='red', model='VC6', dimensions='30x50')
Байты | bytes | b'\x00\x00\x00' | a = bytes(3)
Байтовая строка | bytearray | (b'\x00\x00') | a = bytearray(2)
Просмотр памяти | 0x1477a5813a00 | memoryview | a = memoryview(bytes(15))