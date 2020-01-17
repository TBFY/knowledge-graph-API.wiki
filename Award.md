    **award**

    These six services will show all the information related to the awards. All the examples have been generated with the award id "ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1" but you can use any of those shown in the first service by replacing the example identifier with one of your choice.

    [GET /award](http://tbfy.librairy.linkeddata.es/kg-api/award) - Gets a list of awards - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/get.sparql)

    It is possible to filter the resulting list using one parameters:
    * Status of the award (pending, active, cancelled, unsuccessful): Adding the parameter ?status=xxx

    Here you are an example of the active awards [GET /award?status=active](https://tbfy.librairy.linkeddata.es/kg-api/award?status=active)

    [GET /award/{id}](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1) - Find an award by ID - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/getById.sparql)

    [GET /award/{id}/amendment](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1/amendment) - Amendments of an award to return - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/amendment/get.sparql)

    [GET /award/{id}/item](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1/item) - Items of an award to return - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/item/get.sparql)

    [GET /award/{id}/supplier](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1/supplier) - Suppliers of an award to return - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/supplier/get.sparql)

    [GET /award/{id}/document](http://tbfy.librairy.linkeddata.es/kg-api/award/ocds-0c46vo-0133-001579-2019_Award_20190103001579_A1/document) - Documents of an award to return - [See query](https://raw.githubusercontent.com/TBFY/knowledge-graph-API/master/resources/award/document/get.sparql)