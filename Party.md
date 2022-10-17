# **PARTY**

A Party is any entity: individual, group, company, department, facility, vendor, or it could be a recognized group
of parties.
The party plays a significant role in any ERP application. Like In the ofbiz data model, a party is used in many different types.

1) A person can be a party.

2) A Group of parties is also a party that is called a party group

# **EXAMPLE DATA**
```JSON
[{
  "name": "Palash Bajaj",
  "mobileNo": "8819001308",
  "gender": "M",
  "height": "5.9",
  "weight": "52",
  "email": "palash.bajaj@hotwaxsystems.com"
  "address":[{
	"streetAddress": "52 Talai marg",
	"area": "Talai Marg",
	"city": "Khargone",
	"state": "Madhya Pradesh",
	"country": "India",
	"postalCode":"451001",
	}]
}]
```
# **PARTY JSON DATA IN OFBIZ**
**PARTY**
```JSON
[{
    "partyId": "10000",
    "partyTypeId": "PERSON",
    "statusId" : "PARTY_ENABLED"
},
{   
    "partyId": "10001",
    "partyTypeId": "PARTY_GROUP",
    "statusId" : "PARTY_ENABLED"
},
{   
    "partyId": "10002",
    "partyTypeId": "AUTOMATED_AGENT",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10003",
    "partyTypeId": "CORPORATION",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10004",
    "partyTypeId": "FAMILY",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10005",
    "partyTypeId": "GOVERNMENT_AGENCY",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10006",
    "partyTypeId": "INFORMAL_GROUP",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10007",
    "partyTypeId": "LEGAL_ORGANIZATION",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10008",
    "partyTypeId": "TEAM",
    "statusId" : "PARTY_DISABLED"
}]
```
**Person**
```JSON
[{
    "partyId": "10000",
    "firstName": "Palash",
    "lastName": "Bajaj"
}]
```
**PartyGroup**
```JSON
[{
    "partyId": "10001",
    "groupName": "Sunrise"
}]
```
**PartyRole**
```JSON
[{
    "partyId": "10000",
    "roleTypeId": "CUSTOMER"
},
{
    "partyId": "10001",
    "roleTypeId": "SUPPLIER" 
}]
```
**ContactMech**
```JSON
[{
    "contactMechId": "10000",
    "contactMechTypeId": "POSTAL_ADDRESS"
},
{
    "contactMechId": "10001",
    "contactMechTypeId": "TELECOM_NUMBER"
},
{
    "contactMechId": "10002",
    "contactMechTypeId": "EMAIL_ADDRESS",
    "infoString": "palash@example.com"
},
{
    "contactMechId": "10003",
    "contactMechTypeId": "POSTAL_ADDRESS"
},
{
    "contactMechId": "10004",
    "contactMechTypeId": "TELECOM_NUMBER"
},
{
    "contactMechId": "10005",
    "contactMechTypeId": "EMAIL_ADDRESS",
    "infoString": "sunrise@example.com"
}]
```
**PartyContactMech**
```JSON
[{
    "partyId": "10000",
    "contactMechId": "10000",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10000",
    "contactMechId": "10001",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10000",
    "contactMechId": "10002",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10001",
    "contactMechId": "10003",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10001",
    "contactMechId": "10004",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10001",
    "contactMechId": "10005",
    "fromDate": "2018-03-23 12:34:04.747"
}]
```
**PartyContactMechPurpose**
```JSON
[{
    "partyId": "10000",
    "contactMechId": "10000",
    "contactMechPurposeTypeId": "PRIMARY_LOCATION",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10000",
    "contactMechId": "10001",
    "contactMechPurposeTypeId": "PRIMARY_PHONE",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10000",
    "contactMechId": "10002",
    "contactMechPurposeTypeId": "PRIMARY_EMAIL",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10001",
    "contactMechId": "10003",
    "contactMechPurposeTypeId": "PRIMARY_LOCATION",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10001",
    "contactMechId": "10004",
    "contactMechPurposeTypeId": "PRIMARY_PHONE",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10001",
    "contactMechId": "10005",
    "contactMechPurposeTypeId": "PRIMARY_EMAIL",
    "fromDate": "2018-04-25 12:42:36.304"
}]
```


# **PARTY SQL QUERY**
```SQL
insert into party (party_id,party_type_id,status_id) values ('10000','PERSON','PARTY_ENABLED');
```
```SQL
insert into person (party_id,first_name,last_name,birth_date,height,weight) values ('10000','Palash','Bajaj','1997-09-16',5.9,52);
```
```SQL
insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('10000','EMAIL_ADDRESS','palash.bajaj@hotwaxsystems.com'),('3001','TELECOM_NUMBER',null),('3002','POSTAL_ADDRESS',null);
```
```SQL
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('10000','palash bajaj’,'Talai marge,52,'Khargone','451001','IND','IN-MP');
```
```SQL
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('10000','10000','2022-04-10 00:00:00');
```