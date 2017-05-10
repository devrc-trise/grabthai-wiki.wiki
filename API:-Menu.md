### Fetch Menu

* Method: GET
* Path: /menu.json?venue_id={venue_id}

Field notes:
* `menu.categories.products.price` = the product's base price
* `menu.categories.products.default_price` = the product's base price + mandatory options' prices
* `menu.categories.products.options.override_price` = indicates whether the modifier override the product price or not, usually false

Sample response:
```json
{
  "menu": {
    "categories": [
      {
        "id": 1,
        "name": "Snacks",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
        "sort": 1,
        "image_url": null,
        "products": [
          {
            "id": 1,
            "name": "Brown Rice (Side)",
            "description": "Green Curry Chicken Cooked in coconut milk with bamboo shoots, courgettes, bell peppers, garnished with fresh basil leaves and red chilli",
            "sort": 1,
            "price": 3,
            "default_price": 4,
            "image_url": "https:\/\/village-dev-paperclip.s3.amazonaws.com\/products\/images\/000\/000\/001\/original\/data?1492431822",
            "nutritional_facts": [
              
            ],
            "options": [
              {
                "id": 4,
                "name": "Flavors",
                "mandatory": true,
                "multiselect": false,
                "override_price": false,
                "sort": 1,
                "values": [
                  {
                    "id": 7,
                    "name": "Vanilla",
                    "sort": 1,
                    "image_url": null,
                    "price": 1
                  },
                  {
                    "id": 8,
                    "name": "Strawberry",
                    "sort": 2,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 9,
                    "name": "Chocolate",
                    "sort": 3,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 10,
                    "name": "Coffee",
                    "sort": 4,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 11,
                    "name": "Caramel",
                    "sort": 5,
                    "image_url": null,
                    "price": 0
                  }
                ]
              },
              {
                "id": 5,
                "name": "Egg cooking",
                "mandatory": true,
                "multiselect": false,
                "override_price": false,
                "sort": 2,
                "values": [
                  {
                    "id": 12,
                    "name": "Sunny Side",
                    "sort": 1,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 13,
                    "name": "Over Easy",
                    "sort": 2,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 14,
                    "name": "Hard",
                    "sort": 3,
                    "image_url": null,
                    "price": 0
                  },
                  {
                    "id": 15,
                    "name": "Scrambled",
                    "sort": 4,
                    "image_url": null,
                    "price": 0
                  }
                ]
              },
              {
                "id": 6,
                "name": "Extra",
                "mandatory": false,
                "multiselect": true,
                "override_price": false,
                "sort": 3,
                "values": [
                  {
                    "id": 16,
                    "name": "Rice",
                    "sort": 1,
                    "image_url": null,
                    "price": 1
                  },
                  {
                    "id": 17,
                    "name": "Soup",
                    "sort": 2,
                    "image_url": null,
                    "price": 0
                  }
                ]
              },
              {
                "id": 7,
                "name": "Size",
                "mandatory": false,
                "multiselect": false,
                "override_price": true,
                "sort": 4,
                "values": [
                  {
                    "id": 18,
                    "name": "Small",
                    "sort": 1,
                    "image_url": null,
                    "price": 2.5
                  },
                  {
                    "id": 19,
                    "name": "Medium",
                    "sort": 2,
                    "image_url": null,
                    "price": 3
                  },
                  {
                    "id": 20,
                    "name": "Large",
                    "sort": 3,
                    "image_url": null,
                    "price": 3.5
                  }
                ]
              }
            ]
          },
          {
            "id": 2,
            "name": "White Rice (Side)",
            "description": "",
            "sort": 2,
            "price": 2.5,
            "default_price": 2.5,
            "image_url": null,
            "nutritional_facts": [
              
            ],
            "options": [
              
            ]
          }
        ],
        "subcategories": [
          
        ]
      },
      {
        "id": 2,
        "name": "Cold Drinks",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
        "sort": 2,
        "image_url": null,
        "products": [
          {
            "id": 3,
            "name": "Diet Coke",
            "description": "",
            "sort": 1,
            "price": 1,
            "default_price": 1,
            "image_url": null,
            "nutritional_facts": [
              
            ],
            "options": [
              
            ]
          }
        ],
        "subcategories": [
          
        ]
      }
    ]
  }
}
```


### Fetch venue details with menu

* Method: GET
* Path: /venues/{venue_id}.json?include_menu=1

Sample response:
```json
{
  "venue": {
    "id": 1,
    "name": "Mango",
    "street": "68 Queen Victoria Street",
    "city": "London",
    "postcode": "EC4N 4SJ",
    "country": "United Kingdom",
    "phone_number": "02032539481",
    "image_url": "https:\/\/village-dev-paperclip.s3.amazonaws.com\/venues\/images\/000\/000\/001\/original\/data?1491907509",
    "web_ordering_enabled": true,
    "kiosk_enabled": true,
    "latitude": 51.512705,
    "longitude": -0.092794,
    "menu": {
      "categories": [
        {
          "id": 1,
          "name": "Snacks",
          "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
          "sort": 1,
          "image_url": null,
          "products": [
            {
              "id": 1,
              "name": "Brown Rice (Side)",
              "description": "Green Curry Chicken Cooked in coconut milk with bamboo shoots, courgettes, bell peppers, garnished with fresh basil leaves and red chilli",
              "sort": 1,
              "price": 3,
              "default_price": 4,
              "image_url": "https:\/\/village-dev-paperclip.s3.amazonaws.com\/products\/images\/000\/000\/001\/original\/data?1492431822",
              "nutritional_facts": [
                
              ],
              "options": [
                {
                  "id": 4,
                  "name": "Flavors",
                  "mandatory": true,
                  "multiselect": false,
                  "override_price": false,
                  "sort": 1,
                  "values": [
                    {
                      "id": 7,
                      "name": "Vanilla",
                      "sort": 1,
                      "image_url": null,
                      "price": 1
                    },
                    {
                      "id": 8,
                      "name": "Strawberry",
                      "sort": 2,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 9,
                      "name": "Chocolate",
                      "sort": 3,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 10,
                      "name": "Coffee",
                      "sort": 4,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 11,
                      "name": "Caramel",
                      "sort": 5,
                      "image_url": null,
                      "price": 0
                    }
                  ]
                },
                {
                  "id": 5,
                  "name": "Egg cooking",
                  "mandatory": true,
                  "multiselect": false,
                  "override_price": false,
                  "sort": 2,
                  "values": [
                    {
                      "id": 12,
                      "name": "Sunny Side",
                      "sort": 1,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 13,
                      "name": "Over Easy",
                      "sort": 2,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 14,
                      "name": "Hard",
                      "sort": 3,
                      "image_url": null,
                      "price": 0
                    },
                    {
                      "id": 15,
                      "name": "Scrambled",
                      "sort": 4,
                      "image_url": null,
                      "price": 0
                    }
                  ]
                },
                {
                  "id": 6,
                  "name": "Extra",
                  "mandatory": false,
                  "multiselect": true,
                  "override_price": false,
                  "sort": 3,
                  "values": [
                    {
                      "id": 16,
                      "name": "Rice",
                      "sort": 1,
                      "image_url": null,
                      "price": 1
                    },
                    {
                      "id": 17,
                      "name": "Soup",
                      "sort": 2,
                      "image_url": null,
                      "price": 0
                    }
                  ]
                },
                {
                  "id": 7,
                  "name": "Size",
                  "mandatory": false,
                  "multiselect": false,
                  "override_price": true,
                  "sort": 4,
                  "values": [
                    {
                      "id": 18,
                      "name": "Small",
                      "sort": 1,
                      "image_url": null,
                      "price": 2.5
                    },
                    {
                      "id": 19,
                      "name": "Medium",
                      "sort": 2,
                      "image_url": null,
                      "price": 3
                    },
                    {
                      "id": 20,
                      "name": "Large",
                      "sort": 3,
                      "image_url": null,
                      "price": 3.5
                    }
                  ]
                }
              ]
            },
            {
              "id": 2,
              "name": "White Rice (Side)",
              "description": "",
              "sort": 2,
              "price": 2.5,
              "default_price": 2.5,
              "image_url": null,
              "nutritional_facts": [
                
              ],
              "options": [
                
              ]
            }
          ],
          "subcategories": [
            
          ]
        },
        {
          "id": 2,
          "name": "Cold Drinks",
          "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
          "sort": 2,
          "image_url": null,
          "products": [
            {
              "id": 3,
              "name": "Diet Coke",
              "description": "",
              "sort": 1,
              "price": 1,
              "default_price": 1,
              "image_url": null,
              "nutritional_facts": [
                
              ],
              "options": [
                
              ]
            }
          ],
          "subcategories": [
            
          ]
        }
      ]
    }
  }
}
```