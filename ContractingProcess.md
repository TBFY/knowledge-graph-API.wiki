***

This resource will show all the information related to contracting processes. All the examples have been generated with the contracting process id "ocds-0c46vo-0009-DN379620-1" but you can use any of those shown in the first service by replacing the example identifier with one of your choices.

It is composed of two first-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/contractingProcess](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess) | Gets a list of contracting processes | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/get.sparql) | id | none |
| [/contractingProcess/{id}](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1) | Finds a contracting process by ID | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/getById.sparql) | id, documentId, documentType, documentLanguage, documentURL | none |

and four second-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/contractingProcess/{id}/award](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0009-DN379620-1/award) | Awards of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/award/get.sparql) | id, title, description, date, status | title, description, status |
| [/contractingProcess/{id}/buyer](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/document) | Buyers of a contractingProcess to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/buyer/get.sparql) | legalName, street, postalCode, locality, country, contactName, contactEmail, contactTelephone, contactURL, contactFax | none |
| [/contractingProcess/{id}/contract](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/contract) | Contracts of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/contract/get.sparql) | id, startDate, endDate | none |
| [/contractingProcess/{id}/tender](http://tbfy.librairy.linkeddata.es/kg-api/contractingProcess/ocds-0c46vo-0009-DN379620-1/tender) | Tender of a contracting process to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/contractingProcess/tender/get.sparql) | id,  title, description, status | title, description, status |

**Filters**

It is possible to filter the resulting list by:
* Title of the contracting process: Adding the parameter ?title=xxx
* Description of the contracting process: Adding the parameter ?description=xxx
* Status of the contracting process (pending, active, canceled, unsuccessful): Adding the parameter ?status=xxx

One or more parameters can be used by joining them with the `&` character

Here you are an example of the active awards 

[GET /award?status=active](https://tbfy.librairy.linkeddata.es/kg-api/award?status=active)


