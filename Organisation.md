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

Click here to find an [example of use](http://tbfy.librairy.linkeddata.es/kg-api/organisation).