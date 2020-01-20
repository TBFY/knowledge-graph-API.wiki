***

This resource will show all the information related to tenders. All the examples have been generated with the award id "ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_ocds-b5fd17-63bc3042-75be-4082-8cae-6d9a9eb23b70-cf-0001300d1r000001nvobeai1" but you can use any of those shown in the first service by replacing the example identifier with one of your choices.

It is composed of two first-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/tender](http://tbfy.librairy.linkeddata.es/kg-api/tender) | Gets a list of tenders | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/tender/get.sparql) | id, title, description, status | title, description, status |
| [/tender/{id}](http://tbfy.librairy.linkeddata.es/kg-api/tender/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_ocds-b5fd17-63bc3042-75be-4082-8cae-6d9a9eb23b70-cf-0001300d1r000001nvobeai1) | Finds a tender by ID | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/tender/getById.sparql) | id, title, description, status, numberOfTenderers, procurementMethod, procurementMethodDetails, awardCriteria, awardCriteriaDetails, submissionMethod, submissionMethodDetails, enquiry, eligibilityCriteria, tenderPeriodStartDate, tenderPeriodEndDate, awardPeriodStartDate, awardPeriodEndDate, minEstimatedValueAmount, maxEstimatedValueAmount, minEstimatedValueCurrency, maxEstimatedValueCurrency, milestoneTitle, milestoneDescription, milestoneDueDate, milestoneDocumentId, milestoneDocumentType, milestoneDocumentLanguage, milestoneDocumentURL | none |

and three second-level GET resources:

| Resource | Description | SPARQL query | Fields to be shown | Filters |
| -- | -- | -- | -- | -- |
| [/tender/{id}/contractingProcess](http://tbfy.librairy.linkeddata.es/kg-api/tender/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_ocds-b5fd17-63bc3042-75be-4082-8cae-6d9a9eb23b70-cf-0001300d1r000001nvobeai1/contractingProcess) | Contracting processes of a tender to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/tender/contractingProcess/get.sparql) | id | none |
| [/tender/{id}/document](http://tbfy.librairy.linkeddata.es/kg-api/tender/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_ocds-b5fd17-63bc3042-75be-4082-8cae-6d9a9eb23b70-cf-0001300d1r000001nvobeai1/document) | Documents of a tender to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/tender/document/get.sparql) | id, type, language, url | none |
| [/tender/{id}/item](http://tbfy.librairy.linkeddata.es/kg-api/tender/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_ocds-b5fd17-63bc3042-75be-4082-8cae-6d9a9eb23b70-cf-0001300d1r000001nvobeai1/item) | Items of a tender to return | [query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/tender/item/get.sparql) | id, description, classificationScheme, classification, additionalItemclassificationScheme, additionalItemclassification | none |

**Filters**

It is possible to filter the resulting list by:
* Title of the tender: Adding the parameter ?title=xxx
* Description of the tender: Adding the parameter ?description=xxx
* Status of the tender (planning, planned, active, canceled, unsuccessful, complete, withdrawn): Adding the parameter ?status=xxx

One or more parameters can be used by joining them with the `&` character

Here you are an example of the active awards 

[GET /tender?status=active](https://tbfy.librairy.linkeddata.es/kg-api/tender?status=active)
