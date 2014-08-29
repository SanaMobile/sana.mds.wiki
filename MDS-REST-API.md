# MDS REST API
## Authentication
The dispatch server will accept basic authentication for requests.

## Request Methods
All resources will accept GET, POST, and PUT request methods. DELETE methods are not available. Objects should be updated as 'voided' instead. The only exception is the session resource which accepts POST and DELETE only.

## UUID Uri param
The UUID value is optional for GET requests and not allowed for POST requests.

## URI Templates
|Resource          |Uri                          |
| ---------------- |:---------------------------:|
|Session           |core/session/                |
|Concept           |core/concept/{uuid}          |
|Device            |core/device/{uuid}           |
|Encounter         |core/encounter/{uuid}        |
|Event             |core/event/{uuid}            |
|Instruction       |core/instruction/{uuid}      |
|Location          |core/location/{uuid}         |
|Observation       |core/observation/{uuid}      |
|Observer          |core/observer/{uuid}         |
|Subject           |core/subject/{uuid}          |
|Encounter Task    |tasks/encountertask/{uuid}   |
|Observation Task  |tasks/observationtask/{uuid} |

## Resource Details
### Concept - core/concept/{uuid}
|Params         |Description                              |
|:-------------:|:-----------------------------------------------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|name           |A short machine friendly name for the concept          |
|display_name   |A human friendly display name for the concept          |
|description    |A longer narrative description of the concept          |
|conceptclass   |A classification of the concept data                   |
|datatype       |The class representation of the associated data        |
|mimetype       |The mimetype of the data -i.e image/jpeg, text/plain   |
|constraint     |Any constraints placed on associated data              |

### Device - core/device/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|name           ||

### Encounter - core/encounter/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|procedure      ||
|observer       ||
|device         ||
|subject        ||
|concept        ||
 
### Event - core/event/{uuid}
An occurence of some significance
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|client         |The client object which initiated the event            |
|path           |The uri target of the event                            |
|level          |The log level of the event                             |
|messages       |JSON string of the logged events                       |
|duration       |The total duration of an interaction with the server   |
|timestamp      |Marks the time of the event                            |
|message        |A specific event message attached to the event         |

### Instruction - core/instruction/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|concept        ||
|predicate      ||
|algorithm      ||

### Location - core/location/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|name           ||
 
### Observation - core/observation/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|encounter      ||
|node           ||
|concept        ||
|value_text     ||
|value_complex  ||

### Observer - core/observer/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|user           ||

### Procedure - core/procedure/{uuid}
|Params         |Description     |
|:-------------:|:---------------------------------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         ||
|title          ||
|author         ||
|description    ||
|version        ||
|src            ||

### Subject - core/subject/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|voided         |True if no longer valid                                |
|given_name     ||
|family_name    ||
|dob            ||
|gender         ||
|image          ||
|location       ||
|system_id      ||

### Encounter Task - tasks/encountertask/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122 |
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|assigned_to    ||
|status         ||
|due_on         ||
|started        ||
|completed      ||
|concept        ||
|voided         ||
|subject        ||
|procedure      ||
|encounter      ||

encounter 
instruction 
### Observation Task - tasks/observationtask/{uuid}
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           |Universally unique id adheres to RFC4122               |
|created        |The time and date of creation DD-MM-YYYY HH:mm         |
|modified       |The time and date of last modification DD-MM-YYYY HH:mm|
|assigned_to    ||
|status         ||
|due_on         ||
|started        ||
|completed      ||
|concept        ||
|voided         ||
|subject        ||
|instruction    ||
|encounter      ||