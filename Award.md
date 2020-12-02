An award is the final part of a contracting process and is the formal decision and approval to establish a contract.

From the knowledge graph a complete list, or the information of a particular award, can be obtained, including the list of amendments, documents, items or suppliers of this award. These are the six resources that have been implemented to fulfil these requirements:

**GET /award:** This returns the list of all the awards included in the knowledge graph. The list is displayed in JSON format and consists of the following model schema:

<table>
   <thead>
      <tr bgcolor=blue>
         <th width=40%>MODEL SCHEME</th>
            <th>FIELDS</th>
        </tr>
   </thead>
   <tbody>
      <tr>
         <td>
            {<br>
               "id": xsd:string,<br>
               "title": xsd:string,<br>
               "description": xsd:string,<br>
               "date": xsd:dateTime,<br>
               "status": xsd:string<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for the identifier of the award. It must be unique and must not change within the Open Contracting Process.</li>
               <li><b>“title”</b> stands for the title of the award.</li>
               <li><b>“description”</b> stands for the description of the award.</li>
               <li><b>“date”</b> stands for the date of the contract award. This is usually the date on which a decision to award was made.</li>
               <li><b>“status”</b> stands for the current status award from the closed awardStatus code list.</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://data.tbfy.eu/kg-api/award](http://data.tbfy.eu/kg-api/award)

**GET /award/{id}:** This returns the whole information included in the knowledge graph of a specific award. The list is displayed in JSON format and consists of the following model schema:

<table>
   <thead>
      <tr bgcolor>
         <th width=40%>MODEL SCHEME</th>
            <th>FIELDS</th>
        </tr>
   </thead>
   <tbody>
      <tr>
         <td>
            {<br>
  "id": xsd:string,<br>
  “title”: xsd:string,<br>
  “descrption”: xsd:string,<br>
  “date”: xsd:dateTime,<br>
  “status”: xsd:string,<br>
  “contractPeriod”:<br>
    {<br>
      “startDate”: xsd:dateTime,<br>
      “endDate”: xsd:dateTime<br>
}<br>
  “value”:<br>
    {<br>
      “amount”: xsd:decimal,<br>
      “currency”: xsd:string<br>
}<br>
  “tender”:<br>
    {<br>
      “id”: xsd:string,<br>
      “title”: xsd:string,<br>
      “description”: xsd:string,<br>
      “status”: xsd:string<br>
}<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for the identifier of the award. It must be unique and must not change within the Open Contracting Process.</li>
               <li><b>“title”</b> stands for the title of the award.</li>
               <li><b>“description”</b> stands for the description of the award.</li>
               <li><b>“date”</b> stands for the date of the contract award. This is usually the date on which a decision to award was made</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>
</table>

Example of use: [http://data.tbfy.eu/kg-api/organisation/gb-02183240](http://data.tbfy.eu/kg-api/organisation/gb-02183240)

**GET /award/:id/amendment:** This returns the list of amendments of a specific award included in the knowledge graph. The list is displayed in JSON format and consists of the following model schema:

<table>
   <thead>
      <tr bgcolor=blue>
         <th width=40%>MODEL SCHEME</th>
            <th>FIELDS</th>
        </tr>
   </thead>
   <tbody>
      <tr>
         <td>
            {<br>
               "id": xsd:string,<br>
               "description": xsd:string,<br>
               "date": xsd:dateTime<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for the identifier of the amendment, often the amendment number.</li>
               <li><b>“description”</b> stands for a free text, or semi-structured, description of the changes made in this amendment.</li>
               <li><b>“date”</b> stands for the date of the amendment.</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_1bef4ef5-d95d-47b0-9baf-9db8564688e3/amendment](http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0001-02f25542-7be1-42f8-a670-873fe39f2cd7_1bef4ef5-d95d-47b0-9baf-9db8564688e3/amendment)

**GET /award/:id/document:** This returns the list of documents that can be attached related to a specific award included in the knowledge graph. The list is displayed in JSON format and consists of the following model schema:

<table>
   <thead>
      <tr bgcolor=blue>
         <th width=40%>MODEL SCHEME</th>
            <th>FIELDS</th>
        </tr>
   </thead>
   <tbody>
      <tr>
         <td>
            {<br>
               "id": xsd:string,<br>
               "type": xsd:string,<br>
               "language": xsd:string,<br>
               "url": xsd:string<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for the unique identifier of the document; this field is used to keep track of multiple revisions of a document.</li>
               <li><b>“type”</b> stands for a classification of the document described.</li>
               <li><b>“language”</b> stands for of the linked document using either two-letter ISO639-1, or extended BCP47 language tags. The use of lowercase two-letter codes from ISO639-1 is recommended unless there is a clear user need for distinguishing the language subtype.</li>
               <li><b>“url”</b> stands for A direct link to the document or attachment. The server providing access to this document ought to be configured to correctly report the document mime type.</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0133-000022-2019_20190102000022_A1/document/](http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0133-000022-2019_20190102000022_A1/document/)

**GET /award/:id/item:** This returns the list of items associated to a specific award included in the knowledge graph. The list is displayed in JSON format and consists of the following model schema:

<table>
   <thead>
      <tr bgcolor=blue>
         <th width=40%>MODEL SCHEME</th>
            <th>FIELDS</th>
        </tr>
   </thead>
   <tbody>
      <tr>
         <td>
            {<br>
               "id": xsd:string,<br>
               "description": xsd:string,<br>
               "classificationScheme": xsd:string,<br>
               "classification": xsd:string,<br>
               "additionalItemClassificationScheme": xsd:string,<br>
               "additionalItemClassification": xsd:string<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for a local identifier to reference and merge the items by. Must be unique within a given array of items.</li>
               <li><b>“description”</b> stands for a description of the goods, services to be provided.</li>
               <li><b>“classificationScheme”</b> stands for the primary classification of the item according to the tenderStatus code list table</li>
               <li><b>“classification”</b> stands for the classification number according to the previous list.</li>
               <li><b>“additionalItemClassificationScheme”</b> stands for an array of additional classifications of the item.</li>
               <li><b>“additionalItemClassification”</b> stands for an array of numbers for the additional classifications.</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0133-000022-2019_20190102000022_A1/item/](http://tbfy.librairy.linkeddata.es/api/award/ocds-0c46vo-0133-000022-2019_20190102000022_A1/item/)


