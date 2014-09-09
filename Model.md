# Data Model

## Core Models
![Core Models] (https://github.com/SanaHealth/sana.mds/wiki/images/core_model.png)
The diagram below presents a slightly abstracted view of the core.models in that the data types are not presented as the `django.db.models.fields.Field` classes. It is included as such here in that the field labels are consistent with those exposed to the mobile clients and accessible through the [REST API](MDS-REST-API). Additional `django.db.model.fields.Field`s for the models are included in the Python implementation when deemed necessary.


### Core Model Classes - `mds.core.models`
`mds.core.models.concept`
Concept
uuid = models.SlugField(max_length=36, unique=True, default=make_uuid, editable=False)
created = models.DateTimeField(auto_now_add=True)
modified = models.DateTimeField(auto_now=True)
name = models.CharField(max_length=255, unique=True)
display_name = models.CharField(max_length=255, blank=True)
description = models.CharField(max_length=255, blank=True)
conceptclass = models.CharField
datatype = models.CharField
default="string")
mimetype = models.CharField(max_length=64,
choices=settings.MIMETYPES,
default="text/plain")
constraint = models.CharField(max_length=255, blank=True)
voided = models.BooleanField(default=False)
return self.datatype == 'complex' or self.datatype == 'blob'
relationship, _ = Relationship.objects.get_or_create(from_concept=self,
to_concept=concept,
category=category)

