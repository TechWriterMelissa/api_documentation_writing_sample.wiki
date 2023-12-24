# Sample Stripe API Documentation
## Introduction
-> what is Stripe; What's this API all about; use this API for.......
## How to Connect to the Stripe API
... to connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access

## How to Authenticate to the Stripe API
go there.....do that....obtain the API key
Stripe API supports the following types of authentication:
- bearer token
give an example of what it might look like
"Authorization bearer sk_test_Hrs6SAopgFPF0bZXSN3f6ELN"

## Request and Responses of the Stripe API

what are the requests you can use.....
what can you expect as a response..

## Functionality (Core Resources)
What can one do using the Stripe API?

As a developer using the Stripe API, you can:
- Check balance on a credit card
- ...(pick a few examples if you want, but one functionality is enough for now)

### Balance
You can use the balance request to find out what's the amount available on a credit card. 

`GET` operation is possible only for this request!  
Endpoint for this operation: 

 **`{{baseUrl}}/v1/balance`**

#### Responses

Responses will return standard codes.

Response Code `200: OK`

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }
        }
    ],
    "connect_reserved": [
        {
            "amount": 0,
            "currency": "cad"
        }
    ],
    "livemode": true,
    "pending": [
        {
            "amount": 0,
            "currency": "cad",
            "source_types": {
                "card": 0
            }
        }
    ]
}

#### Parameters

'parameter1' - this is when you should use it; type, optional/mandatory; do we have prefixed values; enter an example.... (this is the information in tables about key value pairs)

