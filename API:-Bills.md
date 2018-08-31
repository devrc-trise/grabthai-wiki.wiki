### Create a Bill with Kiosk

* Method: POST
* Path: /bills.json

Sample request:
```json
{
  "bill": {
    "venue_id": 1,
    "customer_id": 1,
    "service_type": "KioskTakeAway",
    "terminal_station_id": "4020828086",
    "device_id": "Device 1",
    "pos_name": "POS 1",
    "pos_version": "POS V1",
    "orders_attributes": [{
      "note": "Well done eggs!",
      "line_items_attributes": [{
        "quantity": 1,
        "product_id": 67,
        "options": [171, 173]
      }]
    }]
  }
}
```

`service_type` valid values are: KioskTakeAway and KioskEatIn

The `terminal_station_id` field should be configurable on iOS settings so you can easily switch a payment terminal.

For guest users, replace customer_id field with guest_user (i.e. "guest_user": "John Doe")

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


***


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

#### Payment API Documentation
* [PaymentExpress HIT Integration](https://trello-attachments.s3.amazonaws.com/58fa1abe8e81e9383561da12/58fa2b239bd2e113cf64d26a/2cc4b2760aae3c129cf7cab2baf9b58b/HIT_Intergration_Guide.pdf)


***


### Send Receipt

* Method: POST
* Path: /bills/{bill_id}/receipt.json

Sample request:
```json
{
  "email": "nil@todo.nu"
}
```


***


## Pay with iZettle

Same flow with payment express but transaction is done on ios side and there's an additional step for updating the bill's payment status. Kiosk should still be polling status endpoint. Kiosk will know what payment method to use by checking venue details endpoint, look for `kiosk_payment` field, value should either be payment_express or izettle.

### Notify server that a payment has been made

* Method: POST
* Path: /bills/payment_notifications.json

Sample request:
```json
{
  "bill_id": 396,
  "status": "PAID",
  "info": { "referenceNumber": 123, "cardBrand": "Visa", "amount": 5.55 }
}
```

`bill_id` - required  
`status` - required; valid values are "PAID" and "REFUNDED"  
`info`   - required; izettle payment info see https://github.com/iZettle/sdk-ios#izettleoperationcompletion


***


## Refund with iZettle

Refund will also take place on ios side. To do this: 
1. we need to mark bills for refund on CMS
2. kiosk will fetch all bills marked for refund (scoped by venue)
3. kiosk will refund the bill with iZettle refund SDK (https://github.com/iZettle/sdk-ios#refunding)
4. notify server about the refund

### Fetch bills marked for refund

* Method: GET
* Path: /bills/refund_requests.json?venue_id={venue_id}

Sample response:
```json
{
  "bills": [
    {
      "id": 396,
      "uuid": "8f13933c-c88f-45d0-991b-ed8bfaa7c33a",
      "payment": {
        "id": 389,
        "amount": 5.55,
        "provider": "izettle",
        "payment_method": "Visa",
        "remote_id": "123",
        "provider_payment_response": "{\"referenceNumber\":123,\"cardBrand\":\"Visa\"}"
      }
    }
  ]
}
```

### Notify server that a refund has been made

* Method: POST
* Path: /bills/payment_notifications.json

Sample request:
```json
{
  "bill_id": 396,
  "status": "REFUNDED",
  "info": { "referenceNumber": 123, "refundReferenceNumber": 234, "cardBrand": "Visa", "amount": 5.55 }
}
```

`bill_id` - required  
`status` - required; valid values are "PAID" and "REFUNDED"  
`info`   - required; izettle refund info