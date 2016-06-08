Version 0.9.1 

# Request standard 
- parameters format `form-data`

ie. `[Object]parametr=value`
- applies `Types encoding standard`

# Response standard
- applies `Types encoding standard`
- returned format: `JSON` (except files and special cases)

## Default response header
- optionally contains data related to paging
- optionally contains language that response is written in

### **TODO** Response example



### **TODO** Paging

## Error response
- contains country code (`ISO 3166-1 alpha-2`) that applies to user response message
- Response message for user to be shown
- optionally contains list of field in form that should be corrected
- HTTP code is related to response


### **TODO** Example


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

#Changelog
##08-06-16
- created standard (Mikołaj pretended to be smart)
- translated to English