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
    "terminal_station_id": "4020828086",
    "device_id": "Device 1",
    "pos_name": "POS 1",
    "pos_version": "POS V1",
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

The `terminal_station_id` field should be configurable on iOS settings so you can easily switch a payment terminal.

Sample Response:
```json
{
  "bill": {
    "id": 2,
    "status": "ACCEPTED",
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


### Check Bill Payment and Till Integration Status

* Method: GET
* Path: /bills/{bill_id}/status.json

Kiosk should call the status API immediately after submitting a bill to check payment status and till status. And should continue to do status check periodically until:
* response code is 200 and status is equal to 'PROCESSED' (Payment has been approved and bill has been accepted by the till)
* response code is 400 (Either payment has been cancelled/declined or till integration failed. See messages field for error details.)

There are three statuses to check if response code is 200:
* PROCESSING_PAYMENT (see Src field for payment status)
* PROCESSING_TILL
* PROCESSED

Sample response (PROCESSING_PAYMENT):
```json
{
  "status": "PROCESSING_PAYMENT",
  "Scr": {
    "TxnType": "Status",
    "TxnRef": [
      "T-907933347",
      "T-907933347"
    ],
    "StatusId": "3",
    "TxnStatusId": "2",
    "Complete": "0",
    "ReCo": null,
    "Tmo": "20",
    "DL1": " PRESENT\/INSERT",
    "DL2": " SWIPE CARD",
    "B1": {
      "en": "0"
    },
    "B2": "CANCEL"
  }
}
```

You can use the fields DL1 and DL2 to display the current status of the payment transaction. Or you can use custom messages based on TxnStatusId value.

List of TxnStatusId values:

* 1 - Idle
* 2 - Present Or Insert Card
* 3 - Select Account
* 4 - Select App
* 5 - Enter Pin
* 6 - Processing
* 7 - Verifying Signature
* 8 - Display Result


Sample response (PROCESSING_TILL):
```json
{
  "status": "PROCESSING_TILL"
}
```

Sample response (PROCESSED):
```json
{
  "status": "PROCESSED"
}
```


### References
* [PaymentExpress HIT Integration](https://trello-attachments.s3.amazonaws.com/58fa1abe8e81e9383561da12/58fa2b239bd2e113cf64d26a/2cc4b2760aae3c129cf7cab2baf9b58b/HIT_Intergration_Guide.pdf)