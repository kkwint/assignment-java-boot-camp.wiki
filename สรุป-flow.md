กำหนดให้ user ที่ใช้ใน flow นี้ผ่านการเข้าสู่ระบบมาแล้ว user name: user1

1. ค้นหาชื่อ product ด้วยคีย์เวิร์ด: adidas ระบบจะแสดงข้อมูล 5 product [Endpoint: /api/products]

| Id| Name       |
| - |:-------------:|
| 1 | adidas NMD V3 Retrieves The OG NMD Colorway | 
| 2 | adidas NMD_R1 BOBA FETT SPECTOO SHOES|
| 3 | Coffee adidas NMD Swiss Choc Almond      |
| 4 | Marjoram adidas NMD Fresh      |
| 5 | Seaweed adidas NMD Green Sheets      |

2. เลือก product ชิ้นที่ 4 เพื่อดูรายละเอียดสินค้า [Endpoint: /api/products/{id}]
3. เพิ่มสินค้าลงในตะกร้า 1 ชิ้น [Endpoint: /api/basket/create]
4. ระบบแสดงรายละเอียดสินค้าที่ถูกใส่ลงตะกร้า [Endpoint: /api/basket/enquiry]
5. กด checkout ระบบจะแสดงที่อยู่จัดส่งของ user ที่อยู่ในระบบมาแสดง (default address) [Endpoint: /api/shipping/user-address]
6. กด ดำเนินการต่อ ระบบจะแสดงตัวเลือกการชำระเงินของ user ที่อยู่ในระบบมาแสดง (default payment) [Endpoint: /api/payment/user-payment]
7. กด สั่งซื้อสินค้า ระบบจะสรุปรายละเอียดการชำระเงิน [Endpoint: /api/order/confirm-order]

### APIs
Method| Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
--- | --- | --- | --- |--- |
Get | /api/products | get product info | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#product_info_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#product_info_response) | 
Get | /api/products/{id} | get product detail | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#product_detail_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#product_detail_response) |  
Post | /api/basket/create | create basket | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#create_basket_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#create_basket_response)| 
Post | /api/basket/enquiry | get basket detail | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#basket_detail_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#basket_detail_response)| 
Get | /api/shipping/user-address | get default user address| [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#default_user_address_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#default_user_address_response)| 
Get | /api/payment/user-payment | get default user payment | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#default_user_payment_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#default_user_payment_response) | 
Post | /api/order/confirm-order | create order | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#create_order_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#create_order_response)| 
Get | /api/order/enquiry | get order detail | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_request#order_detail_request) | [JSON](https://github.com/kkwint/assignment-java-boot-camp/wiki/sample_response#order_detail_response) | 

