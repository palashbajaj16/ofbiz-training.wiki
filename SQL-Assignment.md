# - Created tables with only the required fields.

* OrderHeader
* OrderItem
* OrderItemShipGroup
* Product
* Party
* Person
* Facility

# - Inserted data into the tables

### Party

```SQL
INSERT INTO party(PARTY_ID, PARTY_TYPE_ID) VALUES 
("CustDemo1", "PERSON"),
("CustDemo2", "PERSON"), 
("CustDemo3", "PERSON"), 
("CustDemo4", "PERSON"), 
("CustDemo5", "PERSON"), 
("CustDemo6", "PERSON"), 
("ORG_ZIZI_RETAIL", "PARTY_GROUP");
```
### Person

```SQL
INSERT INTO person(PARTY_ID,FIRST_NAME,MIDDLE_NAME,LAST_NAME,GENDER,BIRTH_DATE,EMPLOYMENT_STATUS_ENUM_ID,OCCUPATION) VALUES
("CustDemo1","Joe","Q","Public","M","1999-06-15","EMPS_FULLTIME","Software Engineer"),
("CustDemo2","Jack","John","Smith","M","1999-09-14","EMPS_FULLTIME","Doctor"),
("CustDemo3","Lily","J","Brown","F","1998-06-11","EMPS_PARTTIME","Software Engineer"),
("CustDemo4","John","J","Norvig","F","1998-06-11","EMPS_FULLTIME","Software Engineer"),
("CustDemo5","Charlie","Jack","William","M","1992-04-22","EMPS_SELF","Architect"),
("CustDemo6","James","W","Evans","M","1993-05-20","EMPS_FULLTIME","Civil Engineer");
```
### OrderHeader

```SQL
INSERT INTO order_header (ORDER_ID,ORDER_TYPE_ID,ORDER_NAME,ORDER_DATE,STATUS_ID,CURRENCY_UOM_ID,PRODUCT_STORE_ID,SALES_CHANNEL_ENUM_ID,GRAND_TOTAL) VALUES
("1052","SALES_ORDER","Test Order 2","2020-04-17","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",16.32),
("1102","SALES_ORDER","Test Order 3","2020-04-17","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",129.92),
("1153","SALES_ORDER","Test Order 4","2020-04-19","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",31.64),
("1255","SALES_ORDER","Test Order 5","2020-03-17","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",75.93),
("1061","SALES_ORDER","Test Order 6","2019-04-24","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",87.07),
("1064","SALES_ORDER","Test Order 7","2022-01-09","WEB_SALES_CHANNEL","ORDER_APPROVED","USD","OMS_DEFAULT_STORE",48.87);
```


