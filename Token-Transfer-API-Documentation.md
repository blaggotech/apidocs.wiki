# Token Transfer API Documentation

## Getting Started

This API for uploading bills requires a minimum of two steps for completion, and the detailed documentation for these steps is outlined below.

1. Authentication and Authorization

    **OAuth2 API** _v1.10.8_

    This API will generate JWT needed for the authorization of other API calls.

    **URLs**

    - __Staging:__ `https://authstage.nexitydev.com/oauth2/token/`
    - __Production:__ `https://auth.blaggo.io/oauth2/token/`

    Request Parameters:

    - `client_id` - API Client ID
    - `client_secret` - API Client Secret Key
    - `grant_type` - Grant type. For now it only accepts `client_credentials` grant type.

    **Note:**

    All parameters are required.
    The `client_id` and `client_secret` will be sent securely in a separate communication channel.

    Sample cURL request for _Staging_:

    ```bash
    curl -X POST \
      -H "Content-Type: application/x-www-form-urlencoded" \
      -d "grant_type=client_credentials&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}" \
      https://authstage.nexitydev.com/oauth2/token/
    ```

    **Response Structure**

    _Success:_

    ```json
    {
      "access_token": "string",
      "expires_in": 0,
      "refresh_token": "string",
      "scope": "string",
      "token_type": "string"
    }
    ```

    The JWT is the value of `access_token` property. The token will expiry in 1 hour.

    _Error:_

    ```json
    {
      "error": "string",
      "error_code": 0,
      "error_description": "string",
      "error_uri": "string"
    }
    ```

2. Token Transfer

    **Fund Transfer API** _v1.19.9_

    The fund transfer API requires authorization attached in the HTTP request.
    Use the JWT generated in step 1.

    **URLs**

    - __Staging:__ `https://fundtransferstage.nexitydev.com/fundtransfer/`
    - __Production:__ `https://fundtransfer.blaggo.io/fundtransfer/`

    Request Parameters:

    - `request_id` - A 26-character `Request ID` (or reference number) provided by 8Nexity to initiate a transaction.
    - `amount` - Amount of tokens purchased.
    - `phone_number` - Phone number of the customer.
    - `reference_id` - Fund transfer reference ID from the bank.

    _Note:_ All parameters are required.

    Sample cURL request for _Staging_:

    ```bash
    curl -X POST \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer ${JWT}" \
      -d '{"request_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV", "phone_number": "09123456789", "amount": 100, "reference_id": "UB967324"}' \
      https://fundtransferstage.nexitydev.com/fundtransfer/
    ```

    **Response Structure**

    _Success:_

    ```json
    {
      "id": "string"
    }
    ```

    _Error:_

    ```json
    {
      "err": "string"
    }
    ```