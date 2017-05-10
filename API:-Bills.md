### Bill Status

* `ACCEPTED`: Initial bill status. The bill is saved locally with no payment and integrations yet.
* `PAID`: Braintree payment successful
* `SUBMITTED_TO_DELIVERY`: The bill is submitted to the integrated delivery successfully.
* `SUBMITTED_TO_TILL`: The bill is submitted to the integrated till successfully.
* `FAILED`: the order failed. Check https://grabthai.vhord.co.uk/admin#/venues/<venue_id>/bills/<bill_id> for error details.
* `REFUNDED`: Payment refunded.
* `VOIDED`: Payment voided. The system will automatically void the payment when there are errors on integrations. Check https://grabthai.vhord.co.uk/admin#/venues/<venue_id>/bills/<bill_id> for error details.
* `DECLINED`: Payment declined, check payment's provider_payment_response for more info.


### Create a Bill with Kiosk

* Method: POST
* Path: /bills.json

Sample request:
```json
{
  "bill": {
    "venue_id": 1,
    "customer_id": 1,
    "service_type": "Kiosk",
    "orders_attributes": [{
      "note": "Well done eggs!",
      "line_items_attributes": [{
        "quantity": 1,
        "product_id": 67,
        "options": [171, 173] //note: these are option value ids
      }]
    }]
  }
}
```

Sample Response:
```json
{
  "bill": {
    "id": 2,
    "status": "SUBMITTED_TO_TILL",
    "created_at": "2017-03-23T20:22:32.454-07:00",
    "updated_at": "2017-03-23T20:22:34.268-07:00",
    "customer_id": 1,
    "venue_id": 1,
    "sub_total": 5.5,
    "vat_amount": 0.92,
    "total": 5.5,
    "line_items_attributes": [
      {
        "product_id": 67,
        "quantity": 1,
        "options": [
          171,
          173
        ],
        "product": {
          "name": "Reg Chocolate Frosty"
        },
        "modifiers": [
          {
            "id": 171,
            "name": "Sub SOY Choc (+2 oz liq)"
          },
          {
            "id": 173,
            "name": "Extra Chocolate Protein"
          }
        ],
        "sub_total": 5.5,
        "total": 5.5
      }
    ]
  }
}
```