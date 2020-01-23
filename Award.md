***

This resource will show all the information related to awards. All the examples have been generated with the award id "ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd" but you can use any of those shown in the first service by replacing the example identifier with one of your choices.

It is composed of six GET resources:

| Resource | Description | SPARQL query | Fields to be shown | 
| -- | -- | -- | -- | 
| [/award](http://tbfy.librairy.linkeddata.es/kg-api/award) | Gets a list of awards | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/get.sparql) | **_title_**, **_description_**, date, **_status_** | 
| [/award/{id}](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd) | Finds an award by ID | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/getById.sparql) | title, description, date, status, contractPeriodStartDate, contractPeriodEndDate, awardValue, awardCurrency, tenderId | 
| [/award/{id}/amendment](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/amendment) | Amendments of an award to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/amendment/get.sparql) | id, description, date | 
| [/award/{id}/document](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/document) | Documents of an award to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/document/get.sparql) | id, type, language, url | 
| [/award/{id}/item](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/item) | Items of an award to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/item/get.sparql) | id, description, classificationScheme, classification, additionalItemclassificationScheme, additionalItemclassification | 
| [/award/{id}/supplier](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/supplier) | Suppliers of an award to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/supplier/get.sparql) | id,  organisation, legalName, jursidiction, street, postalCode, locality, country, contactName, contactEmail, contactTelephone, contactURL, contactFax | 

*Fields in bold and italic can be filtered


**Filters**

It is possible to filter the resulting list by:
* Title of the award: Adding the parameter ?title=xxx
* Description of the award: Adding the parameter ?description=xxx
* Status of the award (pending, active, canceled, unsuccessful): Adding the parameter ?status=xxx

One or more parameters can be used by joining them with the `&` character

Here you are an example of the active awards 

[GET /award?status=active](https://tbfy.librairy.linkeddata.es/kg-api/award?status=active)


