# Product

A product is an item offered for sale. A product can be a service or an item. It can be physical or in virtual or cyber form. Every product is made at a cost and sold at a price. The price that can be charged depends on the market, the quality, the marketing and the segment that is targeted.

# EXAMPLE DATA
```JSON
[{
    "productId":"123212",
    "productName":"Demo Product",
    "price":"100.00",
    "catalog":"My Catalog",
    "category":"Fashion"
}]
```
# Product JSON DATA IN OFBIZ

**ProdCatalog**
```JSON
[{
    "prodCatalogId":"ECART_CATALOG",
    "catalogName":"E-cart Catalog"
}]
```
**ProductStoreCatalog**
```JSON
[{
    "productStoreId":"9000",
    "prodCatalogId":"ECART_CATALOG",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**ProductCategory**
```JSON
[{
    "productCategoryId":"ECART_BROWSE_ROOT",
    "productCategoryTypeId":"CATALOG_CATEGORY",
    "categoryName":"E-cart browse root category"
},{
    "productCategoryId":"FASHION",
    "productCategoryTypeId":"CATALOG_CATEGORY",
    "primaryParentCategoryId":"ECART_BROWSE_ROOT",
    "categoryName":"Fashion"
},
{
    "productCategoryId":"TOP",
    "productCategoryTypeId":"CATALOG_CATEGORY",
    "primaryParentCategoryId":"FASHION",
    "categoryName":"Top"
},
{
    "productCategoryId":"SHIRT",
    "productCategoryTypeId":"CATALOG_CATEGORY",
    "primaryParentCategoryId":"TOP",
    "categoryName":"Shirt"
}]
```
**ProdCatalogCategory**
```JSON
[{
    "prodCatalogId":"ECART_CATALOG",
    "productCategoryId":"ECART_BROWSE_ROOT",
    "prodCatalogCategoryTypeId":"PCCT_BROWSE_ROOT",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**ProductCategoryRollup**
```JSON
[{
    "productCategoryId":"FASHION",
    "parentProductCategoryId":"ECART_BROWSE_ROOT",
    "fromDate":"2022-06-13 00:00:00.000"
}
{
    "productCategoryId":"TOP",
    "parentProductCategoryId":"FASHION",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productCategoryId":"SHIRT",
    "parentProductCategoryId":"TOP",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**Product**
```JSON
[{
    "productId":"PES_10000",
    "productTypeId":"FINISHED_GOOD",
    "primaryProductCategoryId":"SHIRT",
    "productName":"Peter England Shirt",
    "internalName":"Peter England Shirt",
    "isVirtual":"Y",
    "isVariant":"N"
},
{
    "productId":"PE_10000",
    "productTypeId":"FINISHED_GOOD",
    "primaryProductCategoryId":"SHIRT",
    "productName":"Peter England Cotton Shirt",
    "internalName":"Peter England Cotton Shirt",
    "isVirtual":"N",
    "isVariant":"Y",
},
{
    "productId":"PE_10001",
    "productTypeId":"FINISHED_GOOD",
    "primaryProductCategoryId":"SHIRT",
    "productName":"Peter England Polyester Shirt",
    "internalName":"Peter England Polyester Shirt",
    "isVirtual":"N",
    "isVariant":"Y"

},
{
    "productId":"PE_10002",
    "productTypeId":"FINISHED_GOOD",
    "primaryProductCategoryId":"SHIRT",
    "productName":"Peter England Poly-Cotton Shirt",
    "internalName":"Peter England Poly-Cotton Shirt",
    "isVirtual":"N",
    "isVariant":"Y"
}]
```
**ProductCategoryMember**
```JSON
[{
    "productCategoryId":"SHIRT",
    "productId":"PES_10000",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productCategoryId":"SHIRT",
    "productId":"PE_10000",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productCategoryId":"SHIRT",
    "productId":"PE_10001",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productCategoryId":"SHIRT",
    "productId":"PE_10002",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**ProductAssoc**
```JSON
[{
    "productId":"PES_10000",
    "productIdTo":"PE_10000",
    "productAssocTypeId":"PRODUCT_VARIANT",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productId":"PES_10000",
    "productIdTo":"PE_10001",
    "productAssocTypeId":"PRODUCT_VARIANT",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productId":"PES_10000",
    "productIdTo":"PE_10002",
    "productAssocTypeId":"PRODUCT_VARIANT",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**ProductFeatureAppl**
```JSON
[{
    "productId":"PE_10000",
    "productFeatureId":"TEXT_RED",
    "productFeatureApplTypeId":"SELECTABLE_FEATURE",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productId":"PE_10001",
    "productFeatureId":"TEXT_RED",
    "productFeatureApplTypeId":"SELECTABLE_FEATURE",
    "fromDate":"2022-06-13 00:00:00.000"
},
{
    "productId":"PE_10002",
    "productFeatureId":"TEXT_RED",
    "productFeatureApplTypeId":"SELECTABLE_FEATURE",
    "fromDate":"2022-06-13 00:00:00.000"
}]
```
**ProductPrice**
```JSON
[{
    "productId":"PE_10000",
    "productPriceTypeId":"DEFAULT_PRICE",
    "productPricePurposeId":"PURCHASE",
    "currencyUomId":"USD",
    "productStoreGroupId":"_NA_",
    "fromDate":"2022-06-13 00:00:00.000",
    "price":"60"
},
{
    "productId":"PE_10001",
    "productPriceTypeId":"DEFAULT_PRICE",
    "productPricePurposeId":"PURCHASE",
    "currencyUomId":"USD",
    "productStoreGroupId":"_NA_",
    "fromDate":"2022-06-13 00:00:00.000",
    "price":"50"
},
{
    "productId":"PE_10001",
    "productPriceTypeId":"DEFAULT_PRICE",
    "productPricePurposeId":"PURCHASE",
    "currencyUomId":"USD",
    "productStoreGroupId":"_NA_",
    "fromDate":"2022-06-13 00:00:00.000",
    "price":"70"
}]
```