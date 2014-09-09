# Data Model

## Core Data Model
![Core Models] (https://github.com/SanaHealth/sana.mds/wiki/images/core_model.png)
The diagram below presents a slightly abstracted view of the core.models in that the data types are not presented as the `django.db.models.fields.Field` classes. It is included as such here in that the field labels are consistent with those exposed to the mobile clients and accessible through the [REST API](MDS-REST-API). Additional `django.db.model.fields.Field`s for the models are included in the Python implementation when deemed necessary.

### Core Model Objects
* **Concept** - Functional unit of meaning, or, a term which provides context.
* **Device** - The entity that is used to collect data - e.g. a mobile phone.
* **Relationship**
* **RelationshipCategory**
* **Encounter
* **Instruction - A single step for collecting a unit of data or displaying information.
* **Observation** - 
* **Observer - Who or what is collecting data.
* **Procedure** The executable set of instructions for collecting data.
* **Subject** - Who or what data is collected about. For practical purposes - e.g. patients.

### Core Model Classes(Python Implementation)
* `mds.core.models.concept`
  * Concept
  * Relationship
  * RelationshipCategory
* `mds.core.models.device`
  * Device
* `mds.core.models.encounter`
  * Encounter
`mds.core.models.instruction`
* Instruction
`mds.core.models.observation`
* Observation
`mds.core.models.observer`
* Observer
`mds.core.models.procedure`
* Procedure
`mds.core.models.subject`
* Subject