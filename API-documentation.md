# API

All APIs in **small-business-fridge** are protected by secret, which is supplied in custom header.  
Otherwise API returns `Status code: 400 Bad Request` and link to this documentation.

> Custom header  
> `sbf-API-secret: vErYs3cR3tK3yPr3fEr4bLyR4nD0mH4sh`

## API functions

* [customerName](#customerName)

# customerName

Find user's display name via keypad Id.

`GET /api/customerName`

## Considerations for user display name search

Very simple API. Supply customer's **keypadId** (Number). If you supply existing keypadId, API returns JSON with string containing customer's display name. If supplied keypadId does not exist in the database, API returns `Status code: 404 Not Found` and JSON with string `"NOT_FOUND"`.

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `customer` | `string` | **Required**. The query contains number which represents customer's keypadId. |

## Example

Suppose you want to find **display name** for customer with keypadId 3.

### Request

`curl --header "sbf-API-secret: secret_key" https://example.com/api/customerName?customer=3`

### Results

```headers
Status: 200 OK
```
```json
"John Smith"
```

