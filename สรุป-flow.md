กำหนดให้ user ที่ใช้ใน flow นี้ผ่านการเข้าสู่ระบบมาแล้ว user name: user1

1. ค้นหาชื่อ product ด้วยคีย์เวิร์ด: adidas ระบบจะแสดงข้อมูล 5 product

| Id| Name       |
| - |:-------------:|
| 1 | adidas NMD V3 Retrieves The OG NMD Colorway | 
| 2 | adidas NMD_R1 BOBA FETT SPECTOO SHOES|
| 3 | Coffee adidas NMD Swiss Choc Almond      |
| 4 | Marjoram adidas NMD Fresh      |
| 5 | Seaweed adidas NMD Green Sheets      |

2. เลือก product ชิ้นที่ 4 เพื่อดูรายละเอียดสินค้า
3. เพิ่มสินค้าลงในตะกร้า 1 ชิ้น
4. ระบบแสดงรายละเอียดสินค้าที่ถูกใส่ลงตะกร้า
5. กด checkout ระบบจะแสดงที่อยู่จัดส่งของ user ที่อยู่ในระบบมาแสดง (default address)
6. กด ดำเนินการต่อ ระบบจะแสดงตัวเลือกการชำระเงินของ user ที่อยู่ในระบบมาแสดง (default payment)
7. กด สั่งซื้อสินค้า ระบบจะสรุปรายละเอียดการชำระเงิน

### APIs
Method| Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
--- | --- | --- | --- |--- |
Get | /api/products | get product info | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/product_info_request#product_info_request) | [JSON](#product_info_response) | 
Get | /api/products/{id} | get product detail | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/product_detail_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/product_detail_response) |  
Post | /api/basket/create | create basket | JSON | JSON | 
Post | /api/basket/enquiry | get basket detail | JSON | JSON | 
Get | /api/shipping/user-address | get default user address| JSON | JSON | 
Get | /api/payment/user-payment | get default user payment | JSON | JSON | 
Post | /api/order/confirm-order | create order | JSON | JSON | 
Get | /api/order/enquiry | get order detail | JSON | JSON | 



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
