**OrderHeader**


There are multiple types of order
* SO -> [Sales Orders]
* PO -> [Purchase Order]

```JSON
[{
   "orderId": "ORD10000",
   "orderTypeId": "PURCHASE_ORDER",
   "salesChannelEnumId": "UNKNWN_SALES_CHANNEL",
   "statusId": "ORDER_APPROVED",
   "currencyUom": "USD",
   "remainingSubTotal": "58",
   "grandTotal": "58"
},
{
   "orderId": "ORD10001",
   "orderTypeId": "PURCHASE_ORDER",
   "salesChannelEnumId": "UNKNWN_SALES_CHANNEL",
   "statusId": "ORDER_APPROVED",
   "currencyUom": "USD",
   "remainingSubTotal": "110",
   "grandTotal": "110"
},
{
   "orderId": "ORD10002",
   "orderTypeId": "PURCHASE_ORDER",
   "salesChannelEnumId": "UNKNWN_SALES_CHANNEL",
   "statusId": "ORDER_APPROVED",
   "currencyUom": "USD",
   "remainingSubTotal": "100",
   "grandTotal": "100"
}]
```
**OrderItem**
```JSON
[{
    "orderId": "ORD10000",
    "orderItemSeqId": "10000",
    "orderItemTypeId": "PRODUCT_ORDER_ITEM",
    "productId": "PRO10000",
    "supplierProductId": "PRO10000",
    "quantity": "1",
    "unitPrice": "100",
    "statusId": "ITEM_APPROVED"
},
{
    "orderId": "ORD10000",
    "orderItemSeqId": "10001",
    "orderItemTypeId": "PRODUCT_ORDER_ITEM",
    "productId": "PRO10001",
    "supplierProductId": "PRO10001",
    "quantity": "1",
    "unitPrice": "100",
    "statusId": "ITEM_APPROVED"
},
{
    "orderId": "ORD10000",
    "orderItemSeqId": "10002",
    "orderItemTypeId": "PRODUCT_ORDER_ITEM",
    "productId": "PRO10002",
    "supplierProductId": "PRO10002",
    "quantity": "1",
    "unitPrice": "100",
    "statusId": "ITEM_APPROVED"
}]
```