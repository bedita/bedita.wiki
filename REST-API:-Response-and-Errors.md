# Response

Usually the response of API query has the structure

```json
{
    "api": "objects",
    "data": {},
    "method": "get",
    "params": [],
    "url": "api/v1/objects/1"
}
```

where:

* `api` is the endpoint called
* `data` is an object containing all data requested
* `method` is the HTTP verb used in the request
* `params` contains all query url params used in the request
* `url` is the complete url requested (basepath + endpoint + other)

Other meta data can be placed inside response object, for example `paging` useful to paginate results:

```json
{
    "api": "objects",
    "data": {...},
    "method": "get",
    "paging": {
        "page": 1,
        "total_pages": 100,
        "total": 995,
        "limit": 10
    },
    "params": [],
    "url": "api/v1/objects/1/children"
}
```

where:

* `page` is the current page
* `total_pages` is the total pages available
* `total` if the count of all items
* `limit` is the page limit

# Errors

Every time the API thrown an error the response will be similar to

```json
{
    "error": {
        "status": 405,
        "code": null,
        "message": "Method Not Allowed",
        "details": "Method Not Allowed",
        "moreInfo": null,
        "url": "/api/v1/foobar"
    }
}
```

where:

* `status` is the HTTP status code
* `code` is the API code error (not implemented)
* `message` is the error message
* `details` is the error detail
* `moreInfo` is the url to error documentation (not implemented)
* `url` is the url that has responded with the error

