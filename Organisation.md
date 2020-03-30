An organisation is a legal entity involved in a contracting process. If a contracting process represents a contract arranged by the department or branch of a larger organization, the legal entity (usually the registered organisation) should be described with details of the branch or department given in the name, address and contact point as relevant.

From the knowledge graph a complete list, or the information of a particular organisation, can be obtained, including the list of awards or contracting process. These are the four resources that have been implemented to fulfil these requirements:

**GET /organisation:** This returns the list of all the organisations included in the knowledge graph. The list is displayed in JSON format and consists of the following model schema:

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
               "legalName": xsd:string,<br>
               "jurisdiction": xsd:string<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for identifier for the organisation.</li>
               <li><b>“legalName”</b> stands for the legally name registered of the organisation.</li>
               <li><b>“jurisdiction”</b> stands for the jurisdiction which the organisation belongs to.</li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://tbfy.librairy.linkeddata.es/kg-api/organisation](http://tbfy.librairy.linkeddata.es/kg-api/organisation)

**GET /organisation/{id}:** This returns the whole information included in the knowledge graph of a specific organisation. The list is displayed in JSON format and consists of the following model schema:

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
  “legalName”: xsd:string,<br>
  “jurisdiction”: xsd:string,<br>
  “foundingDate”: xsd:dateTime,<br>
  “dissolutionDate”: xsd:dateTime,<br>
  “numberOfEmployees”: xsd:integer,<br>
  “activity”: xsd:string,<br>
  “status”: xsd:string,<br>
  “type”: xsd:string,<br>
  “fullAddress”:<br>
    {<br>
      “address”: xsd:string,<br>
      “postCode”: xsd:string,<br>
      “postName”:  xsd:string,<br>
      “thoroughfare”: xsd:string<br>
}<br>
            }<br>
         </td>
         <td>
            <ul>
               <li><b>“id”</b> stands for identifier for the organisation.</li>
               <li><b>“legalName”</b> stands for the legally name registered of the organisation.</li>
               <li><b>“jurisdiction”</b> stands for the jurisdiction which the organisation belongs to.</li>
               <li><b>“dissolutionDate”</b> stands for the date of dissolution of the organisation (if any).</li>
               <li><b>“numberOfEmployees”</b> stands for the number of employees of the organisation.</li>
               <li><b>“activity”</b> stands for a brief description of the activity of the organisation.</li>
               <li><b>“status”</b> stands for the current condition of the organisation.</li>
               <li><b>“type”</b> stands for the type of the organisation such as private, public, etc.</li>
               <li><b>“fullAddress”</b> stands for the address of the organisation. This may be the legally registered address of the organisation, or may be a correspondence address for this particular contracting process. Consists of:<br><ul>
                            <li><b>“address”</b> stands for the full address of the organisation.</li>
                            <li><b>“postCode”</b> stands for the postal code of the organisation.</li>
                            <li><b>“postName”</b> stands for the locality of the organisation.</li>
                            <li><b>“thoroughfare”</b> stands for the number and street of the organisation.</li>
                         </ul></li>
            </ul>
         </td>
      </tr>
   </tbody>
</table>

Example of use: [http://tbfy.librairy.linkeddata.es/kg-api/organisation/gb-02183240](http://tbfy.librairy.linkeddata.es/kg-api/organisation/gb-02183240)