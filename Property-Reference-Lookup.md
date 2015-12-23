**Request Url: /apis/properties/reflookup**

* You can set `If-Modified-Since` in the request headers. This should be UTC date time.
If the data is not modified since that date, we will return status code 304 (NotModified) and empty body.

_Response:_

```json
[{
	"PropertyId": 6921,
	"PropertyReference": 1
}, {
	"PropertyId": 6931,
	"PropertyReference": 2
}]
```