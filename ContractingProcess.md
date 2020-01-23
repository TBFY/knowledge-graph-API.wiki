***

This resource will show all the information related to contracting processes. All the examples have been generated with the contracting process id "ocds-0c46vo-0009-DN379620-1" but you can use any of those shown in the first service by replacing the example identifier with one of your choices.

It is composed of six GET resources:

| Resource | Description | SPARQL query | Fields to be shown | 
| -- | -- | -- | -- | 
| [/contractingProcess](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess) | Gets a list of contracting processes | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/get.sparql) | id | 
| [/contractingProcess/{id}](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1) | Finds a contracting process by ID | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/getById.sparql) | id, documentId, documentType, documentLanguage, documentURL | 
| [/contractingProcess/{id}/award](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0009-DN379620-1/award) | Awards of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/award/get.sparql) | id, **_title_**, **_description_**, date, **_status_** | 
| [/contractingProcess/{id}/buyer](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/document) | Buyers of a contractingProcess to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/buyer/get.sparql) | legalName, street, postalCode, locality, country, contactName, contactEmail, contactTelephone, contactURL, contactFax | 
| [/contractingProcess/{id}/contract](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/contract) | Contracts of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/contract/get.sparql) | id, startDate, endDate | 
| [/contractingProcess/{id}/tender](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/tender) | Tender of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/tender/get.sparql) | id,  **_title_**, **_description_**, **_status_** | 

*Fields in bold and italic can be filtered


**Filters**

So far, no first-level filters have been built for this resource. 



