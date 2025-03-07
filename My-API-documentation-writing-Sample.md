> Disclaimer: This is example software documentation and help content on GitHub Wiki for Mohideen's technical writing portfolio . This is for example purposes only. Content in this guide may be incorrect or outdated. For more info reach out to [mohideenhaji4786@gmail.com](mailto:mohideenhaji4786@gmail.com)

# Table of Contents
- [Sample Strive API Documentation](#Sample-Strive-API-Documentation)
- [Introduction](#Introduction)
- [How to connect to the strive API](#How-to-connect-to-the-strive-API)
- [How to authenticate to stripe API](#How-to-authenticate-to-strive-API)
- [Request and Responses](#Request-and-Responses)
- [Balance](#Balance)
  - [Request](#Request)
  - [Response](#Response)
  - [Parameters](#Parameters)
- [Price](#Price)
  - [Request](#Request)
  - [Response](#Response)
 
# Sample Strive API Documentation,

This is a postman collection covering the Strive API. See https://strive.com/docs/api for more details.

For API information on API see reference link attached below, 

<div align="left"> 
	<a href="https://www.youtube.com/watch?v=s7wmiS2mSXY"> 
		<img src="https://img.youtube.com/vi/s7wmiS2mSXY/0.jpg" style="width:100%;"> 
	</a> 
</div>

## Introduction  
-> What is stripe; What this strive API all about; This API is for time management .......
## How to connect to the strive API 
... To connect to the strive API, you need to use the https://api.strive.com base url
You also need to register for an account in stripe.com

## How to authenticate to stripe API
* Login to Stripe API
* Search `API Key` in the search dialogue box.
* Select the Developer > API Key.
* Select the secret key from the standard key list.
![image](https://github.com/user-attachments/assets/7fa577d9-ef1f-4fa7-ad6d-24b11c69deff)

## Authentication
Explain the type of authentication required for this task; 
Bearer token, give an example. 
![image](https://github.com/user-attachments/assets/24b069da-77ed-4429-87bf-15699bb15bce)

**Authentication:** **Bearer token:** sk_test_51QlT9GHhGCjAd5FiKGJJmabaIae92JshMADMd8fP69tlbmo0Gq4DXjjLKX8SlJsSQz4yoI9aZMQijlB9MJ2NOizc00e2Y85dSv:

## Request and Responses
What are the types of requests you can use?
What are the types of responses you can get?

| Status Code| Description |
| --- | ---|
| 200 | Ok |
| 400 | Bad request |
| 500 | Server error |

## Explain the functionalities of the particular API
List all the functionalities of the API

As a developer using the stripe API you can,
- check the balance in the credit card
- check the refunds

### Balance
You can use the balance request to find out the amount available in the credit card

#### Request

`GET` operation is only possible for this request!
End-point for this operation:

`{{baseUrl}}/v1/balance`

`GET` 'https://api.strive.com//v1/balance'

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

### Price

You can use this to search and create the price of the item.

`GET` and `POST` operations are possible for this request!

#### Request

'GET' 'https://api.strive.com//v1/prices/search?query=<string>'

End-point for this `GET` operation:

`{{baseUrl}}/v1/prices`

#### Response

Responses will return standard codes:

Response Code: `200: Ok`

`{`
    `"object": "list",`
    `"data": [],`
    `"has_more": false,`
    `"url": "/v1/prices"`
`}`

End-point for this `POST` operation:

`{{baseUrl}}/v1/prices`

#### Response

Responses will return standard codes:

Response Code: `400: Bad request`

`{`
    `"error": {`
        `"message": "Invalid currency: <string>. Stripe currently supports these currencies: usd, aed, afn, all, amd, ang, aoa, ars, aud, awg, azn, bam, bbd, bdt, bgn, bhd, bif, bmd, bnd, bob, brl, bsd, bwp, byn, bzd, cad, cdf, chf, clp, cny, cop, crc, cve, czk, djf, dkk, dop, dzd, egp, etb, eur, fjd, fkp, gbp, gel, gip, gmd, gnf, gtq, gyd, hkd, hnl, hrk, htg, huf, idr, ils, inr, isk, jmd, jod, jpy, kes, kgs, khr, kmf, krw, kwd, kyd, kzt, lak, lbp, lkr, lrd, lsl, mad, mdl, mga, mkd, mmk, mnt, mop, mur, mvr, mwk, mxn, myr, mzn, nad, ngn, nio, nok, npr, nzd, omr, pab, pen, pgk, php, pkr, pln, pyg, qar, ron, rsd, rub, rwf, sar, sbd, scr, sek, sgd, shp, sle, sos, srd, std, szl, thb, tjs, tnd, top, try, ttd, twd, tzs, uah, ugx, uyu, uzs, vnd, vuv, wst, xaf, xcd, xof, xpf, yer, zar, zmw, usdc, btn, ghs, eek, lvl, svc, vef, ltl, sll, mro",`
        `"param": "currency",`
        `"request_log_url": "https://dashboard.stripe.com/test/logs/req_ZxI7G6WvhaINvF?t=1737987272",`
        `"type": "invalid_request_error"`
    `}`
`}`







