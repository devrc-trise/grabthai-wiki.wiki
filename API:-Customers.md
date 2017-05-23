### Sign-in Customer using phone number

* Method: POST
* Path: /customers/phone_signin.json

Sample request:
```json
{ "customer": {"phone_number": "123456789"} }
```

Sample Response for valid number (status 200):
```json
{
  "customer": {
    "id": 12,
    "firstname": "Steven",
    "lastname": "Avery",
    "phone_number": "8592316191",
    "email": "steven@gmail.com",
    "street": null,
    "city": null,
    "postcode": null,
    "country": null,
    "fullname": "Romel Campos",
    "api_client": {
      "id": 15,
      "name": "12-steven",
      "token": "53e4a90525ac75106459f4dea66c364c4ff4034x"
    }
  }
}
```

Sample response for invalid number (status 400):
```json
{ "messages": ["Invalid phone number."] }
```


### Checking if customer exists

* Method: POST
* Path: /customers/check_existence.json

Request body:
```json
{ "customer": {"email": "steven@todo.nu"} }
```

Sample response if doesn't exist:
```json
{ "customer_exists": false, "firstname": null }
```

Sample response if exist:
```json
{ "customer_exists": true, "firstname": "Steven" }
```


### Sign-in Customer

* Method: POST
* Path: /customers/signin.json

Sample request:
```json
{ 
  "customer": { 
    "email": "steven@gmail.com",
    "password": "123qwe"
  } 
}
```

Sample response:
```json
{
  "customer": {
    "id": 12,
    "firstname": "Steven",
    "lastname": "Avery",
    "phone_number": "8592316191",
    "email": "steven@gmail.com",
    "street": null,
    "city": null,
    "postcode": null,
    "country": null,
    "fullname": "Romel Campos",
    "api_client": {
      "id": 15,
      "name": "12-steven",
      "token": "53e4a90525ac75106459f4dea66c364c4ff4034x"
    }
  }
}
```


### Create a customer

* Method: POST (PUT for update)
* Path: /customers.json

Sample request:
```json
{ 
  "customer": {
    "firstname": "Mel",
    "lastname": "Tamel",
    "fullname": "Mel Tamel", //note: you can either use fullname or firstname-lastname fields
    "phone_number": "(541) 754-3011",
    "email": "romel@bpl-digital.com",
    "password": "123qwe",
    "password_confirmation": "123qwe",
    "street": "",
    "postcode": "",
    "city": "",
    "country": ""
  } 
}
```


### Get Customer

* Method: GET
* Path: /customers/{customer_id}.json

Sample response:
```json
{
  "customer": {
    "id": 1,
    "firstname": "Romel",
    "lastname": "Campos",
    "phone_number": "123",
    "email": "romel@bpl-digital.com",
    "street": null,
    "city": null,
    "postcode": null,
    "country": null
  }
}
```


### Get Past Order Items

* Method: GET
* Path: /customers/{customer_id}/ordered_items.json?venue_id={venue_id}

Sample response:
```json
{
  "items": [
    {
      "product": 80,
      "options": [
        280,
        274
      ] //note: these are option value ids
    },
    {
      "product": 82,
      "options": [
        
      ]
    },
    {
      "product": 80,
      "options": [
        279,
        280,
        274
      ]
    }
  ]
}
```