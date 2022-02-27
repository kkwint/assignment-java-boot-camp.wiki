# product_info_response
```json
[
    {
        "id": 1,
        "name": "adidas NMD V3 Retrieves The OG NMD Colorway",
        "description": "Curb & Gutter",
        "price": 100.0,
        "discount": 0.2,
        "fullPrice": 125.0,
        "shop": "Enewetak",
        "image": "http://dummyimage.com/186x100.png/5fa2dd/ffffff",
        "createdAt": "2022-02-27T14:24:50.626+00:00",
        "warranty": "2 Weeks",
        "promotionStart": "2022-02-27T14:24:50.626+00:00",
        "promotionEnd": "2022-03-27T14:24:50.626+00:00"
    },
    {
        "id": 2,
        "name": "adidas NMD_R1 BOBA FETT SPECTOO SHOES",
        "description": "Site Furnishings",
        "price": 200.0,
        "discount": 0.2,
        "fullPrice": 250.0,
        "shop": "Al Balyanā",
        "image": "http://dummyimage.com/245x100.png/dddddd/000000",
        "createdAt": "2022-02-27T14:24:50.629+00:00",
        "warranty": "2 Weeks",
        "promotionStart": "2022-02-27T14:24:50.629+00:00",
        "promotionEnd": "2022-03-27T14:24:50.629+00:00"
    },
    {
        "id": 3,
        "name": "Coffee adidas NMD Swiss Choc Almond",
        "description": "Structural & Misc Steel Erection",
        "price": 300.0,
        "discount": 0.2,
        "fullPrice": 375.0,
        "shop": "Urachiche",
        "image": "http://dummyimage.com/130x100.png/5fa2dd/ffffff",
        "createdAt": "2022-02-27T14:24:50.629+00:00",
        "warranty": "2 Weeks",
        "promotionStart": "2022-02-27T14:24:50.629+00:00",
        "promotionEnd": "2022-03-27T14:24:50.629+00:00"
    },
    {
        "id": 4,
        "name": "Marjoram adidas NMD Fresh",
        "description": "HVAC",
        "price": 400.0,
        "discount": 0.2,
        "fullPrice": 500.0,
        "shop": "Nador",
        "image": "http://dummyimage.com/230x100.png/5fa2dd/ffffff",
        "createdAt": "2022-02-27T14:24:50.630+00:00",
        "warranty": "2 Weeks",
        "promotionStart": "2022-02-27T14:24:50.630+00:00",
        "promotionEnd": "2022-03-27T14:24:50.630+00:00"
    },
    {
        "id": 5,
        "name": "Seaweed adidas NMD Green Sheets",
        "description": "Curb & Gutter",
        "price": 500.0,
        "discount": 0.2,
        "fullPrice": 625.0,
        "shop": "Shuishi",
        "image": "http://dummyimage.com/211x100.png/dddddd/000000",
        "createdAt": "2022-02-27T14:24:50.631+00:00",
        "warranty": "2 Weeks",
        "promotionStart": "2022-02-27T14:24:50.631+00:00",
        "promotionEnd": "2022-03-27T14:24:50.631+00:00"
    }
]
```

# product_detail_response
```json
{
    "id": 4,
    "name": "Marjoram adidas NMD Fresh",
    "description": "HVAC",
    "price": 400.0,
    "discount": 0.2,
    "fullPrice": 500.0,
    "shop": "Nador",
    "image": "http://dummyimage.com/230x100.png/5fa2dd/ffffff",
    "createdAt": "2022-02-27T16:00:51.878+00:00",
    "warranty": "2 Weeks",
    "promotionStart": "2022-02-27T16:00:51.878+00:00",
    "promotionEnd": "2022-03-27T16:00:51.878+00:00",
    "productAvailableList": [
        {
            "id": 7,
            "size": 35.0,
            "quantity": 13.0,
            "createdAt": "2022-02-27T16:00:51.886+00:00"
        }
    ],
    "brand": {
        "id": 1,
        "name": "ADIDAS",
        "description": "ADIDAS SHOES BRAND",
        "createdAt": "2022-02-27T16:00:51.860+00:00"
    }
}
```

# create_basket_response
```json
{
    "basketId": 1,
    "basketItems": [
        {
            "basketItemId": 1,
            "quantity": 3.0,
            "size": 38.0,
            "productDetail": {
                "productId": 4,
                "name": "Marjoram adidas NMD Fresh",
                "description": "HVAC",
                "price": 400.0,
                "discount": 0.2,
                "fullPrice": 500.0,
                "shop": "Nador",
                "image": "http://dummyimage.com/230x100.png/5fa2dd/ffffff",
                "createdAt": "2022-02-27T16:00:51.878+00:00",
                "warranty": "2 Weeks",
                "promotionStart": "2022-02-27T16:00:51.878+00:00",
                "promotionEnd": "2022-03-27T16:00:51.878+00:00"
            }
        }
    ],
    "total": 1200.0
}
```
# basket_detail_response
```json
[
    {
        "basketId": 1,
        "basketItems": [
            {
                "basketItemId": 1,
                "quantity": 3.0,
                "size": 38.0,
                "productDetail": {
                    "productId": 4,
                    "name": "Marjoram adidas NMD Fresh",
                    "description": "HVAC",
                    "price": 400.0,
                    "discount": 0.2,
                    "fullPrice": 500.0,
                    "shop": "Nador",
                    "image": "http://dummyimage.com/230x100.png/5fa2dd/ffffff",
                    "createdAt": "2022-02-27T16:00:51.878+00:00",
                    "warranty": "2 Weeks",
                    "promotionStart": "2022-02-27T16:00:51.878+00:00",
                    "promotionEnd": "2022-03-27T16:00:51.878+00:00"
                }
            }
        ],
        "total": 1200.0
    }
]
```
# default_user_address_response
```json
{
    "id": 1,
    "userName": "user1",
    "firstName": "FirstName",
    "lastName": "LastName",
    "phone": "+669979977",
    "email": "test@mail.com",
    "address": "111/222",
    "postCode": "10900",
    "district": "JKN",
    "province": "BANGKOK"
}
```

# default_user_payment_response
```json
{
    "id": 1,
    "paymentType": "DEBIT",
    "cardNo": "12200110044",
    "cardName": "UBI SOFT",
    "expiryDate": "12/12/2025",
    "cvv": "555"
}
```

# create_order_response
```json
{
    "id": 1,
    "invoice_no": "5354326535",
    "payer": "FirstName LastName",
    "transactionDate": "27/02/2022 23:13",
    "expiredDate": "01/03/2022 23:13",
    "payee": "www.lazada.co.th Tel: 020180000",
    "detail": "Lazada",
    "total": 1200.0
}
```
# order_detail_response
```json
{
    "id": 1,
    "invoice_no": "4573489249",
    "payer": "FirstName LastName",
    "transactionDate": "27/02/2022 23:13",
    "expiredDate": "01/03/2022 23:13",
    "payee": "www.lazada.co.th Tel: 020180000",
    "detail": "Lazada",
    "total": 1200.0
}
```








