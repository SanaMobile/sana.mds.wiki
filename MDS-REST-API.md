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
|Params         |Description     |
|:-------------:|:--------------:|
|uuid           ||
|name           ||
|display_name   ||
|description    ||
|conceptclass   ||
|datatype       ||
|mimetype       ||
|constraint     ||
|voided         ||

### Device - core/device/{uuid}

### Encounter - core/encounter/{uuid}
        |
### Event - core/event/{uuid}

### Instruction - core/instruction/{uuid}

### Location - core/location/{uuid}

### Observation - core/observation/{uuid}

### Observer - core/observer/{uuid}

### Subject - core/subject/{uuid}

### Encounter Task - tasks/encountertask/{uuid}

### Observation Task - tasks/observationtask/{uuid}
