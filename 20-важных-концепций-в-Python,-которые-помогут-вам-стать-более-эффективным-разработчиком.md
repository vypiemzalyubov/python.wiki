## 1. Распаковка кортежа + Распаковка кортежа с *

Мы можем использовать распаковку кортежей для одновременного назначения нескольких переменных.
```python
person = ['bob', 30, 'male']

name, age, gender = person

# name='bob, age=30, gender='male'
```

Мы можем добавить `*` перед переменными, чтобы распаковать все остальное в эту переменную.
```python
fruits = ['apple', 'orange', 'pear', 'pineapple', 'durian', 'banana']

first, second, *others = fruits

# first='apple', second='orange'
# others = ['pear', 'pineapple', 'durian', 'banana']
```

## 2. Генератор списка + понимание генератора словарей/множеств

С генератором списка мы можем создать собственный список в одной строке кода.
```python
lis = [expression for i in iterable if condition]

l1 = [i for i in range(1,4)]              # [1,2,3]

l2 = [i*2 for i in range(1,4)]            # [2,4,6]

l3 = [i**2 for i in range(1,4)]           # [1,4,9]

l4 = [i for i in range(1,4) if i%2==1]    # [1,3]
```
    
Генератор множества и генератор словаря можно использовать для создания множеств и словарей так же, как мы создаем списки, используя генератор списков.
```python     
set1 = {i for i in range(1,4)}          # {1,2,3}

d1 = {i:i**2 for i in range(1,4)}       # {1:1, 2:4, 3:9}
```
    
## 3. Тернарный оператор

Обычный блок `if-elif-else`.
```python        
score = 57
if score > 90:
  grade = 'A*'
elif score > 50:
  grade = 'pass'
else:
  grade = 'fail'

# grade = 'pass'
```
    
Мы можем сжать блок `if-elif-else` в ОДНУ строку, используя тернарный оператор.
```python   
score = 57
grade = 'A*' if score>90 else 'pass' if score>50 else 'fail'

# grade = 'pass'
```

## 4. Магические методы в классах Python

`__ init __` , `__str__` и `__ gt __` являются магическими методами, которые позволяют нам работать по-особенному с нашими объектами `Dog`.
```python        
class Dog():
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def __str__(self):
    return f'Dog(name={self.name}, age={self.age})'

  def __gt__(self, otherDog):
    return self.age > otherDog.age
```

Магический метод `__str__` определяет, что возвращается, когда мы вызываем `str(dog)`, который вызывается, когда мы печатаем объекты `Dog`.    
```python
dog = Dog('rocky', 4)
print(dog)    # Dog(name=rocky, age=4)
```

Магический метод `__ gt __` определяет, что происходит, когда мы сравниваем двух собак с помощью оператора `>`.
```python        
dog1 = Dog('rocky', 4)
dog2 = Dog('fifi', 2)

print(dog1 > dog2)      # True
```

## 5. *args и **kwargs
   
`*args` позволяют нашим функциям принимать любое количество позиционных аргументов (которые будут храниться в кортеже `args`).
```python     
def test(a, b, *args):
  print(f'{a=} {b=} {args=}')

test(1,2,3,4,5)  # a=1 b=2 args=(3,4,5)
```
    
`**kwargs` позволяют нашим функциям принимать любое количество аргументов ключевого слова (которые будут храниться в словаре `kwargs`).
```python
def test(a, b, **kwargs):
  print(f'{a=} {b=} {kwargs=}')

test(a=1, b=2, c=3, d=4)    # a=1 b=2 kwargs={'c': 3, 'd': 4}
```

## 6. Работа с несколькими .py файлами

Во время работы с проектами со множеством разных файлов, нужно обязательно заранее ознакомиться с тем, как импортировать функции из других файлов.
```python        
# helper.py
def test123():
  print('test123 is called')

# main.py
from helper import test123

test123()    # test123 is called
```
    
## 7. if __name__ == ‘__main__’
   
Строка `if __name__ == '__main__'` оценивается как `True` в файле `.py`, только если мы запустим файл `.py` файл напрямую. Мы используем эту строку, чтобы случайно не запустить строки кода, которые мы не собираемся запускать.
```python     
# helper.py
def test123():
  print('test123 is called')

if __name__ == '__main__':
  # this line only runs if we run helper.py DIRECTLY
  print('print statement from helper.py')

# main.py
from helper import *

test123()    # test123 is called
```
    
    

    
