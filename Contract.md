***

This resource will show all the information related to contracts. All the examples have been generated with the contract id "ocds-0c46vo-0009-DN379620-1_1" but you can use any of those shown in the first service by replacing the example identifier with one of your choices.

It is composed of two first-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/contract](http://tbfy.librairy.linkeddata.es/kg-api/contract) | Gets a list of contracts | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contract/get.sparql) | id, startDate, endDate | none |
| [/contract/{id}](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd) | Finds a contract by ID | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/getById.sparql) | id, startDate, endDate | none |

and four second-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/contract/{id}/amendment](http://tbfy.librairy.linkeddata.es/kg-api/contract/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/amendment) | Amendments of a contract to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contract/amendment/get.sparql) | id, description, date | none |
| [/contract/{id}/buyer](http://tbfy.librairy.linkeddata.es/kg-api/contract/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/buyer) | Buyers of a contract to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contract/buyer/get.sparql) | legalName, street, postalCode, locality, country, contactName, contactEmail, contactTelephone, contactURL, contactFax | none |
| [/contract/{id}/document](http://tbfy.librairy.linkeddata.es/kg-api/contract/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/document) | Documents of a contract to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contract/document/get.sparql) | id, type, language, url | none |
| [/contract/{id}/item](http://tbfy.librairy.linkeddata.es/kg-api/contract/ocds-0c46vo-0001-5c5b0cd0-1770-4709-813a-3f8eaa080a5b_c5d8150f-73d5-4905-b29b-23f428beaabd/item) | Items of a contract to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contract/item/get.sparql) | id, description, classificationScheme, classification, additionalItemclassificationScheme, additionalItemclassification | none |


**Filters**

So far, no filters have been built for this resource


