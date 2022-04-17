
{
“name”:”Palash Bajaj”,
“mobileNo”:”8819001308”,
“gender”:”M”,
“height”:”5.9”,
“weight”:”52”,
“email”:”palash.bajaj@hotwaxsystems.com”
“address”:[
	     	{
		“streetAddress”:”52 Talai marg”,
		“area”:”Talai Marg”,
		“city”:”Khargone”,
		“state”:”Madhya Pradesh”,
		“country”:”India”,
		“postalCode”:”451001”,
		}
	]
}


insert into party (party_id,party_type_id,status_id) values ('10000','PERSON','PARTY_ENABLED');

insert into person (party_id,first_name,last_name,birth_date,height,weight) values ('10000','Palash','Bajaj','1997-09-16',5.9,52);

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('10000','EMAIL_ADDRESS','palash.bajaj@hotwaxsystems.com'),('3001','TELECOM_NUMBER',null),('3002','POSTAL_ADDRESS',null);

insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values 
('10000','palash bajaj’,'Talai marg',52,'Khargone','451001','IND','IN-MP'),

insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('10000','10000','2022-04-10 00:00:00');
