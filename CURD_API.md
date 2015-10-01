All the results are in JSON format.

Get Documents
-----

```
GET /api/:collection
```

### Parameters

- `Header` **X-Limit** Limits the resulting documents. Defaults to 20.
- `Header` **X-Page** Set the current page. Starting from 1. Defaults to 1.

### Example

```
❯ http http://127.0.0.1:3000/api/hi X-Page:1 X-Limit:5
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: *
Access-Control-Allow-Headers: X-Requested-With, X-HTTP-Method-Override, Content-Type, Accept
Access-Control-Allow-Methods: GET,PUT,POST,DELETE
Access-Control-Allow-Origin: undefined
Connection: keep-alive
Content-Length: 256
Content-Type: application/json; charset=utf-8
Date: Thu, 01 Oct 2015 12:09:57 GMT
ETag: W/"100-eTQhXFB6jpVeoPZQ65LRcQ"
X-Powered-By: Express

[
    {
        "_id": "560d13242117f402cce877ec",
        "foo": "bar"
    },
    {
        "_id": "560d13342117f402cce877ed",
        "fuck": "you",
        "hello": "world"
    },
    {
        "_id": "560d14140e227b413f2a06ba",
        "fox": "xiao"
    },
    {
        "_id": "560d141f0e227b413f2a06bb",
        "fox": "xiao"
    },
    {
        "_id": "560d141f0e227b413f2a06bc",
        "fox": "xiao"
    }
]
```

Insert Document
-----

```
POST /api/:collection
```

### Parameters

- `Request Body` The request body should be the document to be inserted. Either JSON or form can be parsed.

### Result

- `Header` **Location** Location to the inserted document.
- `Response Body` The inserted document.

### Example

```
❯ http POST http://127.0.0.1:3000/api/hi user\=hi
HTTP/1.1 201 Created
Access-Control-Allow-Credentials: *
Access-Control-Allow-Headers: X-Requested-With, X-HTTP-Method-Override, Content-Type, Accept
Access-Control-Allow-Methods: GET,PUT,POST,DELETE
Access-Control-Allow-Origin: undefined
Connection: keep-alive
Content-Length: 46
Content-Type: application/json; charset=utf-8
Date: Thu, 01 Oct 2015 12:12:16 GMT
ETag: W/"2e-daT2S8uxAyhO/H53n5Lfhw"
Location: /api/hi/560d2320e3d21fc25370a1ca
X-Powered-By: Express

{
    "_id": "560d2320e3d21fc25370a1ca",
    "user": "hi"
}
```

Get Document
-----

```
GET /api/:collection/:id
```

### Example

```
❯ http http://127.0.0.1:3000/api/hi/560d2320e3d21fc25370a1ca
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: *
Access-Control-Allow-Headers: X-Requested-With, X-HTTP-Method-Override, Content-Type, Accept
Access-Control-Allow-Methods: GET,PUT,POST,DELETE
Access-Control-Allow-Origin: undefined
Connection: keep-alive
Content-Length: 46
Content-Type: application/json; charset=utf-8
Date: Thu, 01 Oct 2015 12:14:37 GMT
ETag: W/"2e-v/t9KaNLgdJGN+/WmFWqhQ"
X-Powered-By: Express

{
    "_id": "560d2320e3d21fc25370a1ca", 
    "user": "hi"
}
```

Update Document
-----

```
PUT /api/:collection/:id
```

### Parameters

- `Request Body` The new document. Either JSON or form is ok.

### Example

```
❯ http PUT http://127.0.0.1:3000/api/hi/560d2320e3d21fc25370a1ca pass\=fuck
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: *
Access-Control-Allow-Headers: X-Requested-With, X-HTTP-Method-Override, Content-Type, Accept
Access-Control-Allow-Methods: GET,PUT,POST,DELETE
Access-Control-Allow-Origin: undefined
Connection: keep-alive
Content-Length: 112
Content-Type: application/json; charset=utf-8
Date: Thu, 01 Oct 2015 12:15:52 GMT
ETag: W/"70-7Pg/VicFus0nTuLJ+2L2AA"
X-Powered-By: Express

{
    "lastErrorObject": {
        "n": 1, 
        "updatedExisting": true
    }, 
    "ok": 1, 
    "value": {
        "_id": "560d2320e3d21fc25370a1ca", 
        "user": "hi"
    }
}
```

Delete Document
-----

```
DELETE /api/:collection/:id
```

### Example

```
❯ http DELETE http://127.0.0.1:3000/api/hi/560d2320e3d21fc25370a1ca
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: *
Access-Control-Allow-Headers: X-Requested-With, X-HTTP-Method-Override, Content-Type, Accept
Access-Control-Allow-Methods: GET,PUT,POST,DELETE
Access-Control-Allow-Origin: undefined
Connection: keep-alive
Content-Length: 91
Content-Type: application/json; charset=utf-8
Date: Thu, 01 Oct 2015 12:16:37 GMT
ETag: W/"5b-SnaHDat4DjcrStZOPRP3HA"
X-Powered-By: Express

{
    "lastErrorObject": {
        "n": 1
    }, 
    "ok": 1, 
    "value": {
        "_id": "560d2320e3d21fc25370a1ca", 
        "pass": "fuck"
    }
}
```

Error
-----

Simply http response codes explains errors, with response body also giving data in JSON format.

### 404 Not Found

When you perform requests on a not-existing document, you will get this error code.