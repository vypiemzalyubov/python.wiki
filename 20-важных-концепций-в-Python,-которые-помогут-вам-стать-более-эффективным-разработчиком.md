## 1. Распаковка кортежа + Распаковка кортежа с *

```python
person = ['bob', 30, 'male']

name, age, gender = person

# name='bob, age=30, gender='male'
```

Мы можем использовать распаковку кортежей для одновременного назначения нескольких переменных.
```python
fruits = ['apple', 'orange', 'pear', 'pineapple', 'durian', 'banana']

first, second, *others = fruits

# first='apple', second='orange'
# others = ['pear', 'pineapple', 'durian', 'banana']
```
    
Мы можем добавить `*` перед переменными, чтобы распаковать все остальное в эту переменную.