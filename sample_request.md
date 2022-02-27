# product_info_request
/api/products/?productName=adidas

# product_detail_request
/api/products/4

# create_basket_request
```json
{
    "userName": "user1",
    "productList": [
        {
            "productId": 4,
            "quantity": 3,
            "size": 38.0
        }
    ]
}
```
# basket_detail_request
```json
{
    "userName": "user1",
    "basketList": [
        {
            "basketId": 1
        }
    ]
}
```
# default_user_address_request
/api/shipping/user-address?userName=user1

# default_user_payment_request
/api/payment/user-payment?userName=user1

# create_order_request
```json
{
    "userName": "user1",
    "basketItemList": [
        {
            "basketItemId": 1
        }
    ]
}
```
# order_detail_request
/api/order/enquiry?userName=user1








