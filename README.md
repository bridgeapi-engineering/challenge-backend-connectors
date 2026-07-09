# Bridge challenge backend connectors

You are an authorized app between banks and users (client of banks), you goal is to login as user using your application credentials (client id and secret, see below).

The bank API (mock) exposes accounts and transactions authenticated endpoints scoped by user.

This application must retrieve and aggregate accounts and transactions data as described below:

```json
[
  {
    "acc_number": "0000001",
    "amount": 25,
    "transactions": [
      {
        "label": "Label 1",
        "amount": 50,
        "currency": "EUR"
      },
      {
        "label": "Label 2",
        "amount": -25,
        "currency": "EUR"
      }
    ]
  },
  {
    "acc_number": "0000002",
    "amount": 50,
    "transactions": []
  }
]
```

Be careful there might be duplicated transactions in the bank API responses (mock), you have to remove the duplication.

---

## Requirements

Node.js 24 or newer is required.
Npm 11 or newer is required.

## Installing

```
npm install
```

## Start the mock server (bank API)

```
npm run start-server
```

The local server run on port 3000.

## Run the script

```
npm run start
```

## Tests

```
npm run test
```

## Typecheck

```
npm run typecheck
```

## Infos

| Credentials      | Value          | Owner <-> authentifier |
|------------------|----------------|------------------------|
| **login**        | BankinUser     | user <-> bank          |
| **password**     | 12345678       | user <-> bank          |
| **clientId**     | BankinClientId | app <-> bank           |
| **clientSecret** | secret         | app <-> bank           |

## Endpoints

- [Login](#Login)
- [Token](#Token)
- [Accounts](#Accounts)
- [Transactions](#Transactions)

---

### Login

Used to get a Refresh Token for a registered User.

**URL** : `/login`

**Method** : `POST`

**Auth required** : Authorization Basic credentials is composed of APP client_id and client_secret base 64 encoded

**Headers** : `Content-Type: application/json`

**Data constraints**

```json
{
  "user": "[valid login]",
  "password": "[password in plain text]"
}
```

#### Success Response

A token you need to refresh in order to get a working access token.

**Code** : `200 OK`

**Content example**

```json
{
  "refresh_token": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"
}
```

#### Error Response

**Condition** : Something get wrong with the request.

**Code** : `400 BAD REQUEST`

**Condition** : If 'login' and 'password' combination is wrong.

**Code** : `401 UNAUTHORIZED`


---

### Token

Used to get an Access Token from a Refresh Token.

**URL** : `/token`

**Method** : `POST`

**Auth required** : No

**Headers** : `Content-Type: application/json`

**Data constraints**

```json
{
  "grant_type": "refresh_token",
  "refresh_token": "to-be-replaced"
}
```

#### Success Response

A token to access accounts endpoints.

**Code** : `200 OK`

**Content example**

```json
{
  "access_token": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"
}
```

#### Error Response

**Condition** : Something get wrong with the request.

**Code** : `400 BAD REQUEST`

**Condition** : If your refresh token is wrong.

**Code** : `401 UNAUTHORIZED`


---

### Accounts

Get all user's accounts.

**URL** : `/accounts`

**Method** : `GET`

**Auth required** : Authorization header with Bearer token

#### Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "account": [
    {
      "acc_number": "000000001",
      "amount": "3000",
      "currency": "EUR"
    }
  ],
  "link": null
}
```

#### Error Response

**Condition** : If access token is wrong.

**Code** : `401 UNAUTHORIZED`

---

### Transactions

Get an account's transactions, by account number

**URL** : `/accounts/<acc_number>/transactions`

**Method** : `GET`

**Auth required** : Bearer token

#### Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "transactions": [
    {
      "id": 1,
      "label": "label 1",
      "sign": "DBT",
      "amount": "30",
      "currency": "EUR"
    }
  ],
  "link": null
}
```

_Sign references_

| Sign label | Meaning            |
|------------|--------------------|
| DBT        | Debit transaction  |
| CDT        | Credit transaction |

#### Error Response

**Condition** : If access token is wrong.

**Code** : `401 UNAUTHORIZED`
