This is the API technical writing portfolio of Mohideen,

# Sample Stripe API Documentation,
## Introduction  
-> What is stripe; What this stripe API all about; This is API for finance management .......
## How to connect to the stripe API 
... To connect to the stripe API, you need to use the https://api.stripe.com base url
You also need to register for an account in stripe.com

## How to authenticate to stripe API
Get the key > secret key
Type of authentication; 
Bearer token, give an example. 
Authentication: Bearer token: sk_test_51QlT9GHhGCjAd5FiKGJJmabaIae92JshMADMd8fP69tlbmo0Gq4DXjjLKX8SlJsSQz4yoI9aZMQijlB9MJ2NOizc00e2Y85dSv:

## Request and Responses
What are the types of requests you can use?
What are the types of responses you can get?
200:Ok
400 Bad request

## Explain the functionalities of the particular API
List all the functionalities of the API

As a developer using the stripe API you can,
- check the balance in the credit card
- check the refunds

### Balance
You can use the balance request to find out the amount available in the credit card

`GET` operation is only possible for this request!
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses

Responses will return standard codes:

Response Code: `200: Ok`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters

Parameter1 - This is when you use it; type (array, integer, string); optional/mandatory; enter example

Response code: `400 Bad request`

`{`
    `"error": {`
        `"code": "parameter_unknown",`
        `"doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",`
        `"message": "Received unknown parameter: parameter1",`
        `"param": "parameter1",`
        `"request_log_url": "https://dashboard.stripe.com/test/logs/req_se4DWEe9tiZNq6?t=1737893930",`
        `"type": "invalid_request_error"`
    `}`
`}`






