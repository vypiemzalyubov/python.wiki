## Знакомство с API

Аббревиатура [API](https://ru.wikipedia.org/wiki/API) соответствует английскому **application programming interface** — программный интерфейс приложения. По сути, API действует как коммуникационный уровень или интерфейс, который позволяет различным системам взаимодействовать друг с другом без необходимости точно понимать, что делает каждая из систем.

API-интерфейсы имеют разные формы. Это может быть API операционной системы, используемый для включения камеры и микрофона для присоединения к звонку Zoom. Или это могут быть веб-API, используемые для действий, ориентированных на веб, таких как лайки фотографий в Instagram или получение последних твитов.

Независимо от типа, все API-интерфейсы работают приблизительно одинаково. Обычно программа-клиент запрашивает информацию или данные, а API возвращает ответ в соответствии с тем, что мы запросили. Каждый раз, когда мы открываем Twitter или прокручиваем ленту Instagram, приложение делает запрос к API и просто отображает ответ с учетом дизайна программы.

Подробно остановимся на высокоуровневых веб-API, которые обмениваются информацией между сетями.

## SOAP vs REST vs GraphQL

В конце 1990-х и начале 2000-х годов две разные модели дизайна API стали нормой для публичного доступа к данным:
1. [SOAP](https://ru.wikipedia.org/wiki/SOAP) (Simple Object Access Protocol) ассоциируется с корпоративным миром, имеет строгую систему на основе «контрактов». Этот подход в основном связан скорее с обработкой действий, чем с данными.
2. [REST](https://ru.wikipedia.org/wiki/REST) (Representational State Transfer) используется для общедоступных API и идеально подходит для получения данных из интернета.

Сегодня распространение также получает [GraphQL](https://proglib.io/p/powerful-api) — созданный Facebook гибкий язык API-запросов. Хотя GraphQL находится на подъеме и внедряется крупными компаниями, включая [GitHub](https://docs.github.com/en/free-pro-team@latest/graphql) и [Shopify](https://shopify.dev/docs/admin-api/graphql/reference), большинство общедоступных API-интерфейсов это REST API. Поэтому ограничимся именно REST-подходом и тем, как взаимодействовать с такими API с помощью Python.

## requests и API

При использовании API с Python понадобится всего одна библиотека: [requests](https://realpython.com/python-requests/). С её помощью можно выполнять бо́льшую часть, если не все, действия, необходимые для использования любого общедоступного API.

Установите библиотеку можно с помощью **pip**:
```python
python3 -m pip install requests
```
    
Чтобы следовать примерам кода из руководства, следует убедиться, что используется Python не ниже 3.8 и версия библиотеки `requests` не ниже 2.22.0.

## Обращение к API с помощью Python

Вызовем популярный API для генерации случайных пользовательских данных. Единственное, что нужно знать для начала работы с API — по какому URL-адресу его вызывать. В этом примере это https://randomuser.me/api/, и вот самый простой вызов API:
```python
>>> import requests
>>> requests.get("https://randomuser.me/api/")
<Response [200]>
```
    
Импортируем библиотеку `requests`, а затем получаем данные от URL-адреса. Мы еще не видим возвращенных данных, лишь результат запроса `Response [200]`. В терминах API такой результат означает, что всё прошло нормально.

Чтобы увидеть фактические данные, нужно добавить к имени переменной атрибут `.text`:
><details><summary><b>Пример</b></summary>
><br>
>
>```python
>>>> response = requests.get("https://randomuser.me/api/")
>>>> response.text
>'{
>    "results": [
>    {
>        "gender": "female",
>        "name":
>        {
>            "title": "Mrs",
>            "first": "Britt",
>            "last": "Ludwig"
>        },
>        "location":
>        {
>            "street":
>            {
>                "number": 3409,
>                "name": "Fasanenweg"
>            },
>            "city": "Emden",
>            "state": "Mecklenburg-Vorpommern",
>            "country": "Germany",
>            "postcode": 81824,
>            "coordinates":
>            {
>                "latitude": "-47.3424",
>                "longitude": "28.1159"
>            },
>            "timezone":
>            {
>                "offset": "-12:00",
>                "description": "Eniwetok, Kwajalein"
>            }
>        },
>        "email": "britt.ludwig@example.com",
>        "login":
>        {
>            "uuid": "28605437-cc28-4f66-995d-7a4f0d5b4540",
>            "username": "smallkoala688",
>            "password": "edthom",
>            "salt": "VkG0ABwM",
>            "md5": "d14e0101caa53d74f6f96a0cdee22f66",
>            "sha1": "3abc70fe184d1ff5b41e96f6b4ae084658aedeea",
>            "sha256": "f1a6e7cb7190624fe59ec8edc590a1e7defeaeb061637416581af032cda32bdf"
>        },
>        "dob":
>        {
>            "date": "1960-07-19T23:08:49.001Z",
>            "age": 61
>        },
>        "registered":
>        {
>            "date": "2019-02-17T12:37:53.484Z",
>            "age": 2
>        },
>        "phone": "0837-2320219",
>        "cell": "0173-5245926",
>        "id":
>        {
>            "name": "",
>            "value": null
>        },
>        "picture":
>        {
>            "large": "https://randomuser.me/api/portraits/women/4.jpg",
>            "medium": "https://randomuser.me/api/portraits/med/women/4.jpg",
>            "thumbnail": "https://randomuser.me/api/portraits/thumb/women/4.jpg"
>        },
>        "nat": "DE"
>    }],
>    "info":
>    {
>        "seed": "03fb5e0d405fcad6",
>        "results": 1,
>        "page": 1,
>        "version": "1.3"
>    }
>}'
>```
