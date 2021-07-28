# Reference Documentation

### General Notes

All requests' headers are expected to contain 
```json
{
'Content-Type' : 'application/json'
'Accept' : 'application/json'
}
```

If the request has an authentication token it should be presented in header as
```json
{ 'Authorization' : 'token's_value' }
```
