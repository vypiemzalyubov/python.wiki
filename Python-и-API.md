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

## Конечные точки и ресурсы

Как мы видели выше, первое, что нужно знать для использования API, — это базовый URL-адрес API. Вот так выглядят базовые URL-адреса нескольких известных провайдеров API:
- https://api.twitter.com/
- https://api.github.com/
- https://api.stripe.com/

Как видите, перечисленные URL начинаются с `https:// api`. Не существует определенного стандарта, но чаще всего базовый URL следует этому шаблону.

Попытавшись открыть любую из приведенных ссылок, вы заметите, что большинство из них возвращает ошибку или запрашивает учетные данные. Многие API-интерфейсы требуют аутентификации для определения прав доступа.

Сделаем запрос к интерфейсу TheDogAPI, аналогичный приведенному выше:
```python
>>> response = requests.get("https://api.thedogapi.com/")
>>> response.text
'{"message":"The Dog API"}'
```
    
При вызове базового URL-адреса мы получаем сообщение, в котором говорится, что мы обратились к Dog API. Базовый URL здесь используется для получения информации об API, а не реальных данных.

Конечная точка (**endpoint**) — это часть URL-адреса, указывающая, какой ресурс мы хотим получить. Хорошо документированные API-интерфейсы содержат справочник по API, описывающий конечные точки и ресурсы API, а также способы их использования.

Есть такой [справочник и у TheDogAPI](https://docs.thedogapi.com/api-reference). Обратимся к конечной точке, предоставляющей характеристики пород. В итоге мы получим список пород:
```python
>>> response = requests.get("https://api.thedogapi.com/v1/breeds")
>>> response.text
'[{"weight":{"imperial":"6 - 13","metric":"3 - 6"},
"height":{"imperial":"9 - 11.5","metric":"23 - 29"},
"id":1,"name":"Affenpinscher","bred_for":"Small
rodent hunting, lapdog","breed_group":"Toy",
"life_span":"10 - 12 years","temperament":"Stubborn,
Curious, Playful, Adventurous, Active, Fun-loving",
"origin":"Germany, France","reference_image_id":
"BJa4kxc4X","image":{"id":"BJa4kxc4X","width":1600,
"height":1199,"url":
"https://cdn2.thedogapi.com/images/BJa4kxc4X.jpg"}},
{"weight": ...
```

Аналогичный API есть и для мурлыкающих питомцев:
```python
>>> response = requests.get("https://api.thecatapi.com/v1/breeds")
>>> response.text
```

## Request и Response

Все взаимодействия между клиентом (в нашем случае консолью Python) и API разделены на запрос (`request`) и ответ (`response`):
- `request` содержит данные запроса API: базовый URL, конечную точку, используемый метод, заголовки и т.д.
- `response` содержит соответствующие данные, возвращаемые сервером, в том числе контент, код состояния и заголовки.

Снова обратившись к TheDogAPI, можно немного подробнее рассмотреть, что именно находится внутри объектов `request` и `response`. В приведенном примере показаны некоторые из наиболее важных атрибутов, доступных для объектов запроса и ответа. 
```python
>>> response = requests.get("https://api.thedogapi.com/v1/breeds")
>>> response
<Response [200]>

>>> request = response.request
>>> request
<PreparedRequest [GET]>

>>> request.url
'https://api.thedogapi.com/v1/breeds'

>>> request.path_url
'/v1/breeds'

>>> request.method
'GET'

>>> request.headers
{'User-Agent': 'python-requests/2.22.0',
'Accept-Encoding': 'gzip, deflate',
'Accept': '*/*', 'Connection': 'keep-alive'}

>>> response
<Response [200]>

>>> response.text
'[{"weight":{"imperial":"6 - 13","metric":"3 - 6"} ...
>>> response.status_code
200

>>> response.headers
{'Access-Control-Expose-Headers': ...
```
    
## Коды состояний HTTP

[Код состояния](https://ru.wikipedia.org/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA_%D0%BA%D0%BE%D0%B4%D0%BE%D0%B2_%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D1%8F_HTTP) — одна из наиболее важных частей ответа API, которая сообщает, закончился ли запрос успешно, были ли найдены данные, нужна ли информация об учетной записи и т.д.

Список наиболее распространенных:
Код состояния | Описание
-- | --
`200 OK` | Запрос успешно выполнен.
`201 Created` | Запрос принят и создан ресурс.
`400 Bad Request` | Запрос неверен или отсутствует некоторая информация.
`401 Unauthorized` | Запрос требует дополнительных прав.
`404 Not Found` | Запрошенный ресурс не существует.
`405 Method Not Allowed` | Конечная точка не поддерживает этот метод HTTP.
`500 Internal Server Error` | Ошибка на стороне сервера.

Статус ответа можно проверить, используя `.status_code` и `.reason`. Библиотека `requests` также выводит код состояния в представлении `Response`-объекта:
```python
>>> response = requests.get("https://api.thedogapi.com/v1/breeds")
>>> response
<Response [200]>

>>> response.status_code
200

>>> response.reason
'OK'
```
    
Теперь отправим запрос, содержащий в пути намеренно сделанную ошибку:
```python   
>>> response = requests.get("https://api.thedogapi.com/v1/breedz")
>>> response
<Response [404]>
>>> response.status_code
404
>>> response.reason
'Not Found'
```
    
Очевидно, конечной точки `/breedz` не существует, поэтому API возвращает код состояния `404 Not Found`.

## Заголовки HTTP

HTTP-заголовки (headers) используются для определения нескольких параметров, управляющих запросами и ответами:
HTTP Header | Описание
-- | --
`Accept` | Какой тип контента может принять клиент
`Content-Type` | Какой тип контента в ответе сервера
`User-Agent` | Какое программное обеспечение клиент использует для связи с сервером
`Server` | Какое программное обеспечение сервер использует для связи с клиентом
`Authentication` | Кто вызывает API и с какими учетными данными

Чтобы проверить заголовки ответа, можно использовать `response.headers`:
```python
>>> response = requests.get("https://api.thedogapi.com/v1/breeds/1")
>>> response.headers
{'Content-Encoding': 'gzip', 'Content-Type': 'application/json;
charset=utf-8', 'Date': 'Thu, 25 Feb 2021 05:17:40 GMT', 'Server':
'Apache/2.4.43 (Amazon)', 'Strict-Transport-Security':
'max-age=15552000; includeSubDomains', 'Vary':
'Origin,Accept-Encoding', 'X-Content-Type-Options':
'nosniff', 'X-DNS-Prefetch-Control': 'off', 'X-Download-Options':
'noopen', 'X-Frame-Options': 'SAMEORIGIN', 'X-Response-Time':
'1ms', 'X-XSS-Protection': '1; mode=block', 'Content-Length':
'265', 'Connection': 'keep-alive'}
```
    
Чтобы сделать то же самое с заголовками запроса, вы можно использовать `response.request.headers`, поскольку запрос является атрибутом объекта `Response`:
```python   
>>> response = requests.get("https://api.thedogapi.com/v1/breeds/1")
>>> response.request.headers
{'User-Agent': 'python-requests/2.22.0', 'Accept-Encoding': 'gzip,
deflate', 'Accept': '*/*', 'Connection': 'keep-alive'}
```
    
В этом случае мы не определяем какие-либо конкретные заголовки при отправке запроса, поэтому возвращаются заголовки по умолчанию.

