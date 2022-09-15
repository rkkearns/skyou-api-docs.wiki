# Definitions

|Term|Description|
|---|---|
|Product|A product is an item for sale.|
|Product Variant|A product variant is a specific version of a product, such as different sizes.|

# Getting Started
The base endpoint URL is `https://api.skyou.com`.

The sandbox base endpoint URL is `https://qa-api.skyou.com`.

The development base endpoint URL is `https://skyou-cs.dev-lk.mx/cs-api`.

# API Basics
* SKYOU API is RESTful.
* All request must be made over HTTPS.
* API supports JSON only.
* Set headers. `Authorization: ACCESS_TOKEN` and `Content-Type: application/json`.

# Authentication
Access tokens are used to authenticate your requests by setting header `Authorization: ACCESS_TOKEN`. Tokens are provided by SKYOU.

# API Call Limit
The API call limit operates using a "leaky bucket" algorithm [Not implemented yet]

# Status codes
* 2xx - success
* 4xx - client error
* 5xx - SKYOU error

# Setup SKYOU Products
SKYOU variant IDs of products designed in CS should be obtained from the product page:

[[images/product_page_api_settings.png]]

[[images/product_page_api_settings_popup.png]]

# Setup Product patterns
To create a pattern we need to access the design tool for that product then choose "Add pattern fill"
![create-product-pattern-1](https://user-images.githubusercontent.com/97114867/186575574-71e68e20-9952-4313-b6e8-cd70a522bbc3.png)

Select an artwork
![create-product-pattern-2](https://user-images.githubusercontent.com/97114867/186575607-04436527-d8b5-4f0f-9891-aaa52aa573e3.png)

Click on the cog icon next to the selected arwork layer
![create-product-pattern-3](https://user-images.githubusercontent.com/97114867/186575637-c2d6aa57-9e57-41cd-bc1d-6e5e3a1012d2.png)

Adjust the patterns parameters then click on "Save"
![create-product-pattern-4](https://user-images.githubusercontent.com/97114867/186575680-43067363-3dc5-40bc-b2a0-6258542c0b9f.png)

Finally choose a name for the created pattern.
![create-product-pattern-5](https://user-images.githubusercontent.com/97114867/186575703-fe5b1223-08db-4ae8-96bc-cae71a062d03.png)

# Setup third-party products
Use `products` resource to setup your products in CS and obtain SKYOU variant IDs from the response. See `products` resource for details.
For these products, you should pass the print file for the line item. See `orders` resource for details.

## Magento Store Product Setup
Where to associate your Magento product with SKYOU product variant ID to make it identifiable by API.

# Resources

## Products (Beta)
```
POST /products
```
Create a new product
```json
{
  "product": {
    "id": "688e0275-7f52-45c1-a9de-9c06cf756ccd",
    "type": "DFHH",
    "name": "Leggins",
    "description": "Leggins description",
    "price": "60.99",
    "owner": "janesmith@skyou.com",
    "variants": [
      {
        "size": "XS",
        "price": "60.99"
      },
      {
        "size": "S",
        "price": "60.99"
      },
      {
        "size": "M",
        "price": "60.99"
      },
      {
        "size": "L",
        "price": "60.99"
      },
      {
        "size": "XL",
        "price": "60.99"
      },
      {
        "size": "XXL",
        "price": "60.99"
      },
      {
        "size": "XXXL",
        "price": "60.99"
      }
    ],
    "images": [
      {
        "src": "https://your.cdn/product/leggins1.png"
      },
      {
        "src": "https://your.cdn/product/leggins2.png"
      },
      {
        "src": "https://your.cdn/product/leggins3.png"
      },
      {
        "src": "https://your.cdn/product/leggins4.png"
      },
      {
        "src": "https://your.cdn/product/leggins5.png"
      }
    ]
  }
}
```
Response:
201 Created
```json
{
    "product": {
        "id": "1bbd69a0-d97a-4976-bde1-3291d485acd4",
        "type": "DFHH",
        "name": "Leggins",
        "description": "Leggins description",
        "price": 60.99,
        "owner": "janesmith@skyou.com",
        "variants": [
            {
                "id": "43cd16f5-7eb9-457d-963f-6c343fc27b68",
                "size": "XXL",
                "price": 60.99
            },
            {
                "id": "78c4fa63-190e-47ea-80ef-540d0bc164ee",
                "size": "XS",
                "price": 60.99
            },
            {
                "id": "0ef1d9a3-041e-4197-b25e-b19de641a199",
                "size": "XL",
                "price": 60.99
            },
            {
                "id": "8e50e08e-382d-46cf-b49a-e2b6bed5cd17",
                "size": "M",
                "price": 60.99
            },
            {
                "id": "7cb0e0cd-8ef3-439e-afa5-6cf6a7db1d49",
                "size": "L",
                "price": 60.99
            },
            {
                "id": "521d4823-d0fe-46cb-bcdd-08ac870c28cc",
                "size": "XXXL",
                "price": 60.99
            },
            {
                "id": "9d890b1a-90ab-4a56-9bf4-485abc929f9e",
                "size": "S",
                "price": 60.99
            }
        ]
    }
}
```

|Property|Type|Description|
|---|---|---|
|type|string|Required. Product type code. Available codes: https://github.com/triebwad/skyou-api-docs/wiki/SKYOU-API#product-types-beta |
|name|string|Required. Product name|
|description|string|Required. Product description|
|price|string|Required. A base price of a product|
|owner|string|Required. Email of CS artist account in name of which product will be created|
|Variant|object|Product variant object|
|variant.size|string|Required. SKYOU Size name [TBD] list of sizes |
|variant.price|string|Required. Price of a variant|

```
GET /products/{skyou_product_id}
```

Fetch specific product

Response: 200 OK
```json
{
  "product": {
    "id": "688e0275-7f52-45c1-a9de-9c06cf756ccd",
    "type": "DFHH",
    "name": "Leggins",
    "description": "Leggins description",
    "price": "60.99",
    "owner": "janesmith@skyou.com",
    "variants": [
      {
        "id": "985fb60a-064f-42ae-aa6b-f55734bda75b",
        "size": "XS",
        "price": "60.99"
      },
      {
        "id": "7a86d20c-dbfa-4989-b6d5-88d0543b4190",
        "size": "S",
        "price": "60.99"
      },
      {
        "id": "c2239898-452b-456f-a2c3-b8a3f7b9c672",
        "size": "M",
        "price": "60.99"
      },
      {
        "id": "801f3f4f-2633-4832-abc3-4478a398c15d",
        "size": "L",
        "price": "60.99"
      },
      {
        "id": "149f226a-dda8-4f06-8f9c-24d6efa33a89",
        "size": "XL",
        "price": "60.99"
      },
      {
        "id": "e90d32ca-27cc-4c77-95c0-6d8d6a2e6410",
        "size": "XXL",
        "price": "60.99"
      },
      {
        "id": "e90d32ca-27cc-4c77-95c0-6d8d6a2e6410",
        "size": "XXXL",
        "price": "60.99"
      }
    ],
    "images": [
      {
        "src": "https://skyou.cdn/product/leggins1.png"
      },
      {
        "src": "https://skyou.cdn/product/leggins2.png"
      },
      {
        "src": "https://skyou.cdn/product/leggins3.png"
      },
      {
        "src": "https://skyou.cdn/product/leggins4.png"
      },
      {
        "src": "https://skyou.cdn/product/leggins5.png"
      }
    ]
  }
}
```

### Product types (Beta)
Product type codes can be found by this URL https://docs.google.com/spreadsheets/d/1SF90-ZKf-sHgucSajhEF-UdH5YPIzMyNrAObVGG9_EI/edit?usp=sharing In the meanwhile, we will provide soon an endpoint `/products/types` to get this data. Currently, it is available on dev environment only https://api.skyou.com/products/types. Size codes can be changed a little. We are working to use a single convention for them, because now there are codes XXL, 2XL, XXXL, 3XL, etc.

## Orders

```
POST /orders
```

Create a new order
```json
{
  "order": {
    "customer": {
      "email": "john.smith@skyou.com",
      "firstName": "John",
      "lastName": "Smith"
    },
    "shippingAddress": {
      "address1": "123 Some St",
      "address2": "",
      "firstName": "John",
      "lastName": "Smith",
      "country": "US",
      "province": "CA",
      "city": "Los Angeles",
      "zip": "90001",
      "phone": "111111111111"
    },
    "lineItems": [
      {
        "variantId": "08d153cd-542d-4ca2-8d29-2a7b1f5f6a87",
        "price": "25",
        "quantity": 2,
        "printFileUrl": "https://your.cdn/printfile/empty-DFHH-L.png",
        "previewUrl": "https://your.cdn/product/leggins1.png",
        "properties": [
          {
            "name": "color",
            "value": "#536cff"
          },
          {
            "name": "threadColor",
            "value": "#000000"
          }
         ]
      }
    ],
    "packingSlipUrl": "https://your.cdn/PackingSlip.pdf",
    "poNumber": "15674",
    "omsPriority": "Priority_6"
  }
}
```

|Property|Type|Description|
|---|---|---|
|Customer|object|Customer details object|
|customer.email|string||
|customer.firstName|string||
|customer.lastName|string||
|Shipping Address|object|Shipping address object|
|shippingAddress.address1|string|Required|
|shippingAddress.address2|string||
|shippingAddress.firstName|string|Required|
|shippingAddress.lastName|string|Required|
|shippingAddress.country|string|Required|
|shippingAddress.city|string|Required|
|shippingAddress.zip|string|Required|
|shippingAddress.phone|string||
|shippingAddress.province|string|The name of the state or province of the shipping address|
|Line Items|object[]|Array of line items|
|lineItems[].variantId|uuid|Required. SKYOU variant ID|
|lineItems[].price|string|Required. Price of item, e.g. "39.95"|
|lineItems[].quantity|integer|Required. Number of products purchased|
|lineItems[].printFileUrl|string|Required for third-party products. URL to print file. Contact SKYOU for details|
|lineItems[].previewUrl|string|Required for third-party products. Purchased product image|
|lineItems[].properties[]|object[]|Array of line item properties|
|lineItems[].properties[].name|string|Property name. E.g. color, threadColor|
|lineItems[].properties[].value|string|Property value. E.g. #FFFFFF|
|packingSlipUrl|string|Packing slip URL|
|poNumber|string|An identifier to be used as external order id|
|omsPriority|string|Oms priority for this order. Available priorities are: normal, SMU, Priority_1, Priority_2, Priority_3, Priority_4, Priority_5, Priority_6, Priority_7, Priority_8, Priority_9, VIP. Defaults to normal.|


### Order with Artwork patterns
To create an order with artwork patterns applied it's necessary to incluide the `patternImages` element within our `lineItems`, it must contain the name of the pattern as key and a URL to the PNG image as its value.

```json
  
    "lineItems": [
      {
        "variantId": "08d153cd-542d-4ca2-8d29-2a7b1f5f6a87",
        "price": "25",
        "quantity": 2,
        "patternImages": {
          "tilted-pattern": "https://your.cdn/pattern-image.png"
        }
      }
    ],
  
```

|Property|Type|Description|
|---|---|---|
|lineItems[].patternImages.key|string|Pattern name for the image pattern|
|lineItems[].patternImages.value|string|Image URL for the pattern|

NOTE: If the order is created with an applied pattern, it will NOT support non-SKYOU products.


### Order non SKYOU products
Required properties for third-party products:
* printFileUrl
* previewUrl
* properties (color, threadColor)

### Line item properties
|Name|Value|Description|
|---|---|---|
|color|#FFFFFF|Background color of ordered product|
|threadColor|#FFFFFF|Thread color of ordered product. We support such thread colors: #000000, #FFFFFF, #BABCBC|

Response:
201 Created
```json
{
  "order": {
    "id": "31356d0e-d7b3-4e0d-9aae-985bca08ebb1",
    "customer": {
      "email": "john.smith@skyou.com",
      "firstName": "John",
      "lastName": "Smith"
    },
    "shippingAddress": {
      "address1": "123 Some St",
      "address2": "",
      "country": "US",
      "city": "Los Angeles",
      "zip": "90001",
      "phone": "111111111111",
      "province": "CA"
    },
    "lineItems": [
      {
        "id": "771052f6-8a84-4c6e-b9ea-79e93a5c85c5",
        "productId": "398320f5-575e-4cb7-87a3-64ac9143339a",
        "variantId": "08d153cd-542d-4ca2-8d29-2a7b1f5f6a84",
        "price": 25,
        "quantity": 2,
        "previewUrl": "https://skyou.cdn/c8a250c6-0784-4209-99e7-0d086447be1a.png",
        "printFileUrl": "https://skyou.cdn/05_21/3a2f7f7a-4adc-4c5d-98f8-f5ffe294feb7.png",
        "omsStatus": "NEW"
      }
    ],
    "packingSlipUrl": "https://skyou.cdn/9309c63d-7c72-43c4-8d0d-3be8bc53c33a.pdf",
    "poNumber": "15674",
    "status": "NEW",
    "omsPriority": "VIP"
  }
}
```

The order is not created if incoming order doesn’t have SKYOU products and status code 200 returned with message:
```json
{
  "message": "SKYOU products not found"
}
```

```
GET /orders/{skyou_order_id}
```

Fetch specific order

Response: 200 OK
```json
{
  "order": {
    "id": "31356d0e-d7b3-4e0d-9aae-985bca08ebb1",
    "customer": {
      "email": "john.smith@skyou.com",
      "firstName": "John",
      "lastName": "Smith"
    },
    "shippingAddress": {
      "address1": "123 Some St",
      "address2": "",
      "country": "US",
      "city": "Los Angeles",
      "zip": "90001",
      "phone": "111111111111",
      "province": "CA"
    },
    "lineItems": [
      {
        "id": "771052f6-8a84-4c6e-b9ea-79e93a5c85c5",
        "productId": "398320f5-575e-4cb7-87a3-64ac9143339a",
        "variantId": "08d153cd-542d-4ca2-8d29-2a7b1f5f6a84",
        "price": 25,
        "quantity": 2,
        "omsStatus": "VERIFIED-2"
      }
    ],
    "poNumber": "15674",
    "status": "IN_PROCESS",
    "omsPriority": "VIP"
  }
}
```

### Order properties
|Property|Type|Description|
|---|---|---|
|id|uuid|SKYOU order id|
|totalPrice|string|Total order price, e.g. "39.95"|
|Customer|object|Customer details object|
|customer.email|string||
|customer.firstName|string||
|customer.lastName|string||
|Shipping Address|object|Shipping address object|
|shippingAddress.address1|string||
|shippingAddress.address2|string||
|shippingAddress.firstName|string||
|shippingAddress.lastName|string||
|shippingAddress.country|string||
|shippingAddress.city|string||
|shippingAddress.zip|string||
|shippingAddress.phone|string||
|shippingAddress.province|string|The name of the state or province of the shipping address|
|Line Items|object[]|Array of line items|
|lineItems[].id|uuid|SKYOU line item id|
|lineItems[].productId|uuid|SKYOU product ID|
|lineItems[].variantId|uuid|SKYOU variant ID|
|lineItems[].price|string|Price of item, e.g. "39.95"|
|lineItems[].quantity|integer|Number of products purchased|
|lineItems[].properties|object[]|Array with custom information for the item [Not implemented yet]|
|lineItems[].omsStatus|string|The current oms status for the item|
|poNumber|string|An identifier to be used as external order id|
|status|string|The current oms status for the order|
|omsPriority|string|The oms priority for the order|

## Fulfillment

### Fulfillment properties
|Property|Type|Description|
|---|---|---|
|id|uuid|SKYOU id|
|trackingNumber|string||
|trackingCompany|string|dhl, fedex, ups, usps, hk post, china post|
|trackingUrl|string||
|orderId|uuid|SKYOU order ID|
|Line Items|object[]|Array of line items|
|lineItems[].id|uuid|SKYOU line item ID|
|lineItems[].quantity|int|The number of items in the fulfillment|

 ## Webhook
Registers endpoints to send HTTP requests from SKYOU CS for specific events. A partner should provide a URL (POST) to let SKYOU register the webhook in CS.

Your webhook acknowledges that it received data by sending a 200 OK response.  Any response outside of the 200 range will let SKYOU know that you did not receive your webhook. A webhook notification will not be sent after 10 consecutive failures.

### Events
|Event|Description|
|---|---|
|fulfillment/create|Shipment of one or more items in the order|


### Verify webhook
Webhooks can be verified by calculating a digital signature. 

Each Webhook request includes a `X-Skyou-Content-sha256` header which is generated using the API secret, along with the data sent in the request.

To verify that the request came from SKYOU API, compute the HMAC SHA256 digest according to the algorithm below and compare it to the value of the `X-Skyou-Content-sha256` header. If they match then request is correct.

Webhook request includes the `X-Skyou-Event` header with event type that corresponds to the webhook, e.g. `fulfillment/create`.

PHP:
```php
<?php
define('API_SECRET', 'your_secret');
function verify_webhook($data, $hmac_header)
{
  $calculated_hmac = base64_encode(hash_hmac('sha256', $data, API_SECRET, true));
  return ($hmac_header == $calculated_hmac);
}

$hmac_header = $_SERVER['X-Skyou-Content-sha256'];
$data = file_get_contents('php://input');
$verified = verify_webhook($data, $hmac_header);
?>
```

Java:
```java
private void assertIfHashIsCorrect(String appKey, String data, String hash) throws Exception {
    Mac sha256HMAC = Mac.getInstance("HmacSHA256");
    sha256HMAC.init(new SecretKeySpec(appKey.getBytes(), "HmacSHA256"));
    final byte[] dataBytes = sha256HMAC.doFinal(data.getBytes());
    final String hash1 = Base64.encodeBase64String(dataBytes).trim();
    Assert.assertEquals(hash, hash1);
}
```
