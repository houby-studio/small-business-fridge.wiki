# API

This project also uses IoT keypad, which is part of the fridge and allows customers to order a product directly at fridge as they are taking their chosen product. The keypad is simple Arduino-like device, which communicates with our website via this API.

# API Protection

Due to the fact, that this API is used by simple board, which runs compiled static code, we don't use OAuth or other token based access system. It is simply HTTPS and pre-shared API secret key, which is sent in header with each request. All APIs in **small-business-fridge** are currently protected in this manner as there are no public functions.

## Custom header

By default, each request has to contain header called 'sbf-API-secret' and value of the secret key, which is supplied in config.js file.  
If the secret key is wrong or not sent at all, API returns `Status code: 400 Bad Request` and JSON object with error and link to this documentation.

> Custom Header example  
> `sbf-API-secret: vErYs3cR3tK3yPr3fEr4bLyR4nD0mH4sh`

# API functions

* [customerName](#customerName)

# customerName

Find user's display name via keypad Id.

`GET /api/customerName`

## Considerations for user display name search

Very straightforward function. Supply customer's **keypadId** (Number). If supplied keypadId is found in the database, API returns JSON with string containing customer's display name. If supplied keypadId does not exist in the database, API returns `Status code: 404 Not Found` and JSON with string `"NOT_FOUND"`. If supplied keypadId is not a natural number, API returns `Status code: 400 Bad Request` and JSON object with error and link to this documentation.

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `customer` | `string` | **Required**. The query contains number which represents customer's keypadId. |

## Example

Suppose you want to find **display name** for customer with keypadId 3.

### Request

`curl -H "sbf-API-secret: secret_key" https://example.com/api/customerName?customer=3`

### Results

```headers
Status: 200 OK
```
```json
"John Smith"
```
