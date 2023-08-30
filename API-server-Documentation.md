# Универсальный API-сервер
**Сервер предоставляет API для работы с данными через HTTP-запросы, обрабатывает и возвращает ответы в формате JSON.**

# Аутентификация

_Для доступа к API требуется аутентификация по ключу. Необходимо передавать API-ключ в заголовке запроса._

_Пример заголовка:_ `api-key: your_api_key_here`

# Основные методы API

## Получение списка данных

**Method:** `GET`

**Path:** `/data`

**Описание:** _Получение списка всех данных из базы данных._

**Response** `200`:
```json
[
  {
    "id": 1,
    "content": "123"
  },
  {
    "id": 2,
    "content": "123"
  }
]
```
**Response** `500`: `Internal Server Error`

**Response** `404`: `No data found`

## Добавление нового элемента данных

**Method:** `POST`

**Path:** `/data`

**Описание:** _Добавление нового элемента данных в базу._

`Response body`:
```json
{
  "content": "123"
}
```

**Response** `201`:
```json
{
  "message": "Data inserted successfully"
}
```

**Response** `400`: `Content is required`

**Response** `500`: `Internal Server Error`

## Обновление существующего элемента

**Method:** `PUT`

**Path:** `/data/{id}`

**Описание:** _Обновление существующего элемента по его ID._

**Params:**
```
id: ID элемента для обновления.
```

`Response Body`:
```json
{
  "content": "123123"
}
```

**Response** `200`:
```json
{
  "message": "Data updated successfully"
}
```
**Response** `400`: `Content is required`

**Response** `500`: `Internal Server Error`

## Удаление элемента

**Method:** `DELETE`

**Path:** `/data/{id}`

**Описание:** _Удаление элемента по его ID._
**Params:**
```
id: ID элемента для удаления.
```
**Response** `200`:
```json
{
  "message": "Data deleted successfully"
}
```
**Response** `500`: `Internal Server Error`