# Summary
○○のAPI仕様書です。
○○ api

# Environment

## development
**domain**
[api.dev.example.com](https://api.dev.example.com)

## production: 
**domain**
api.example.com

# APIs

## NameSpace
`/v1`

## Endpoints

## Top  `GET /top` 

### Request

### URI

`https://api.example.com/v1/top`

### Response

#### Success

```json

```

#### Failure

| Error | Possible Causes |
| -------- | -------- |
| [Internal Server Error](https://github.com/yanap/til/wiki/API-Error-Format#internal-server-error) | File input and output error  |


##  記事詳細取得  `GET /v1/articles/:id`

### Request

### URI

### Request
#### Path Parameters
| Attributes | Type | Description |
| --- | --- | --- |
| id | int | なんとかID |

#### Headers

| Attributes | Type | Description |
| --- | --- | --- |
| Content-Type |  string  | application/json; charset=UTF-8  |
| Cookie | string  |  |

### Response

#### Success

```json
```

#### Failure

| Error | Possible Causes |
| -------- | -------- |
| [Bad Request](https://github.com/yanap/til/wiki/API-Error-Format) |  query parameters are missing Error |
| [Record Not Found Error](https://github.com/yanap/til/wiki/API-Error-Format) | Episode could not be found |
| [Internal Server Error](https://github.com/yanap/til/wiki/API-Error-Format) | File Input Error |

## 〇〇作成 `POST /v1/articles`

### Request

### URI

`https://api.dev2.smash-zap.com/v1/episode-gv`

### Request
| Attributes | Type | Description |
| --- | --- | --- |
| id | int |   |
| title |  string |  タイトル  |
| description | string  | 説明  |

```json
```

#### Headers

| Attributes | Type | Description |
| --- | --- | --- |
| Content-Type |  string  | application/json; charset=UTF-8  |
| Cookie | string  | |
| X-Requested-With |string  |XMLHttpRequest  |

### Response

#### Success

```json
{
    "status": "ok"
}
```

#### Failure

| Error | Possible Causes |
| -------- | -------- |
| [Bad Request](https://github.com/yanap/til/wiki/API-Error-Format) |  query parameters are missing Error |
| [Record Not Found Error](https://github.com/yanap/til/wiki/API-Error-Format) | Episode could not be found |
| [Internal Server Error](https://github.com/yanap/til/wiki/API-Error-Format) | File Input Error |



##  記事削除  `DELETE /v1/articles/:id`

### Request

### URI

### Request
#### Path Parameters
| Attributes | Type | Description |
| --- | --- | --- |
| id | int | なんとかID |

#### Headers

| Attributes | Type | Description |
| --- | --- | --- |
| Content-Type |  string  | application/json; charset=UTF-8  |
| Cookie | string  |  |

### Response

#### Success

```json
{
    "status": "ok"
}
```

#### Failure

| Error | Possible Causes |
| -------- | -------- |
| [Bad Request](https://github.com/yanap/til/wiki/API-Error-Format) |  query parameters are missing Error |
| [Record Not Found Error](https://github.com/yanap/til/wiki/API-Error-Format) | Episode could not be found |
| [Internal Server Error](https://github.com/yanap/til/wiki/API-Error-Format) | File Input Error |


## Referenced book

https://www.oreilly.co.jp/books/9784873116860/