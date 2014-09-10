# MDS REST API
## Authentication
The dispatch server will accept basic authentication for requests.

## Request Methods
All resources will accept GET, POST, and PUT request methods. DELETE methods are not available. Objects should be updated as 'voided' instead. The only exception is the session resource which accepts POST and DELETE only.

## UUID Uri param
The UUID value is optional for GET requests and not allowed for POST requests.

## URI Templates and Fields
|Resource          |Uri                           |Methods                 |Fields                       |
|:---------------- |:-----------------------------|:---------------------|-------------------------------- |
|Session           | core/session/                | POST<br/>DELETE      | username<br/>password<br/>    |
|Concept           | core/concept/{uuid}          | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>name<br/>display_name<br/>description<br/>conceptclass<br/>datatype<br/>mimetype<br/>constraint |
|Device            | core/device/{uuid}           | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>name |
|Encounter         | core/encounter/{uuid}        | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>procedure<br/>observer<br/>device<br/>subject<br/>concept |
|Event             | core/event/{uuid}            | GET<br/>POST         | uuid<br/>created<br/>modified<br/>voided<br/>client<br/>path<br/>level<br/>messages<br/>duration<br/>timestamp<br/>message |
|Instruction       | core/instruction/{uuid}      | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>concept<br/>predicate<br/>algorithm |
|Location          | core/location/{uuid}         | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>name |
|Observation       | core/observation/{uuid}      | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>encounter<br/>node<br/>concept<br/>value_text<br/>value_complex |
|Observer          | core/observer/{uuid}         | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>user |
|Procedure         | core/procedure/{uuid}        | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>title<br/>author<br/>description<br/>version<br/>src |
|Subject           | core/subject/{uuid}          | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>given_name<br/>family_name<br/>dob<br/>gender<br/>image<br/>location<br/>system_id |
|Encounter Task    | tasks/encountertask/{uuid}   | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>assigned_to<br/>status<br/>due_on<br/>started<br/>completed<br/>concept<br/>voided<br/>subject<br/>procedure<br/>encounter |
|Observation Task  | tasks/observationtask/{uuid} | GET<br/>POST<br/>PUT | uuid<br/>created<br/>modified<br/>voided<br/>assigned_to<br/>status<br/>due_on<br/>started<br/>completed<br/>concept<br/>voided<br/>subject<br/>instruction<br/>encounter |

