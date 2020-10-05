# Top level properties #
* title - titles of the resource
* contributor - agents involved with the creation or history of the resource
* event - events in the resource's history, such as publication
* form - terms describing the physical and/or intellectual form of the resource
* language - languages used in the resource
* note - other information
* identifier - identifiers associated with the resource
* subject - terms describing the content of the resource
* purl - Stanford Persistent URL
* access - how to access and use the resource
* relatedResource - other resources related to the described resource
* marcEncodedData - MARC leader and fixed field data represented by codes
* adminMetadata - information about this description of the resource

# Basic value properties #
* value
* type
* status
* code
* uri
* standard
* encoding
* source
* qualifier
* note
* valueLanguage
* appliesTo

# Container properties #
* structuredValue
* parallelValue

# Subproperties #
## contributor ##
* name
* type
* status
* role
* identifier
* note
## event ##
* type
* date
* contributor
* location
* note
## language and valueLanguage ##
* all basic value properties
* script
## access ##
* url
* physicalLocation
* accessContact
* digitalRepository
* note
## adminMetadata ##
* contributor
* event
* language
* note
* standard
* identifier
## source ##
* code
* uri
* value
* note
## standard ##
* code
* uri
* value
* note
* source
