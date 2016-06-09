# Request standard 
- parameters format `form-data`

ie. `[Object]parametr=value`
- applies `Types encoding standard`

### Language
- optional header contains country code (`ISO 3166-1 alpha-2`) that applies to user response message if available on server

**Example**

`language:pl`

# Response standard
- applies `Types encoding standard`
- returned format: `JSON` (except files and special cases)

## Default response

### Paging 

Pages are changed by adding parameter `page=<page_number>` to rest url. Default page is 1. 

```json
{
  "page": 1,
  "page_count": 1,
  "data": [

  ]
}
```

## Error response
- Response message for user to be shown
- optionally contains list of field in form that should be corrected
- HTTP code is related to response

```json
{
  "name": "name of error, helps identifying problem",
  "message": "Error message shown to used",
  "errors //optional for detailed error": { 
    "Suberror name": [
        "User friendly message"
    ],
    "Suberror 2 name": [
      {
        "sub sub error 1 name": [
          "User friendly message"
        ],
        "sub sub error 2 name": [
          "User friendly message"
        ]
      }
    ]
  }
}
```

# Types encoding standard

## `Boolean`, `Bool`
- values`true` and `false`
- values (`number > 0`) and `0` shouldn't be used

## Date
- represented as Unix time in seconds (`POSIX` standard)
- in some cases can be replaced by Date format in Additional information

# Additional information
- if could be easily done, parsers should interpret values other than `true` and `1` as false, this is optional and we shouldn't rely on it
- special cases are special, they shouldn't occur normally

## Date - optional format
- represented by `String` `"yyyy-MM-dd HH:mm:ss"`
- 24 hour format
- timezone and other are defined for specific project