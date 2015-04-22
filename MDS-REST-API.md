# MDS REST API
## Authentication
The dispatch server will accept basic authentication for requests.

## Response format
Responses must return a JSON object with `status`, `code`, and `message` fields and an optional `errors` in the case failure.

* `status` - A string displaying **SUCCESS** or **FAILURE**
* `code` - An int value similar to http response code but with additional options.
* `message` - An array containing either a list of zero or more objects on success or list of one or more exception messages.

### Successful Response 
`{ "status": "SUCCESS", "code": 200, "message": [] }`
<br/>A successful response will normally return a code of 200

### Failure Response 
`{ "status": "FAIL", "code": 400, "message": [] }`
<br/>A failure response will have a code value greater than or equal to 400.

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

## Testing
Requests can be sent to the server using any REST client, either as a browser plugin or from a command line.

#### Command Line - Curl
* Example GET to localhost:<br/>`curl --basic admin:Sanamobile1 -H "Accept: application/json" http://127.0.0.1:8000/core/concept/`
* Example POST to localhost:<br/>`curl -H "Accept: application/json" -H "Content-Type: application/json; charset=UTF-8" -X POST -d '{"username":"admin","password":"Sanamobile1"}' http://127.0.0.1:8000/core/session/

#### Browser Based Client
Most major browsers have a REST client plugin. For the Google Chrome browser, we recommend using the [Postman REST Client](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en), available in the Chrome web store. If using Postman, a sample collection may be downloaded her:<br/>

<br/>The example collection will require setting up an environment with following parameters utilized in the request urls as `{{scheme}}://{{host}}:{{port}}/{{path_prefix}}`

* **scheme** http or https
* **host** The ip address or hostname of the server
* **port** Port value 
* **path_prefix** Normally empty

