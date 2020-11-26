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
               "description": xsd:string<br>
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

Filtering:




