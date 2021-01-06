# Top level property definitions #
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

# Core value object properties #
## Basic properties ##
* value > string
* type > string
* status > string
* code > string
* uri > string
* standard > see subproperties below
* encoding > see subproperties below
* identifier > core value object, repeatable
* source > see subproperties below
* displayLabel > string
* qualifier > string
* note > core value object, repeatable
* valueLanguage > see subproperties below
* appliesTo > core value object, repeatable
## Container properties ##
* structuredValue > core value object, repeatable
* parallelValue > core value object, repeatable

# Top level properties #
* title > core value object, repeatable
* contributor > see subproperties below, repeatable
* event > see subproperties below, repeatable
* form > core value object, repeatable
* language > see subproperties below, repeatable
* note > core value object, repeatable
* identifier > core value object, repeatable
* subject > core value object, repeatable
* purl > string
* access > see subproperties below
* relatedResource > see subproperties below, repeatable
* marcEncodedData > core value object, repeatable
* adminMetadata > see subproperties below

# Subproperties #
## contributor ##
* name > core value object, repeatable
* type > string
* status > string
* role > core value object, repeatable
* identifier > core value object, repeatable
* note > core value object, repeatable
* order > integer
## event ##
* type
* displayLabel
* date > core value object, repeatable
* contributor > see contributor subproperties, repeatable
* location > core value object, repeatable
* identifier > core value object, repeatable
* note > core value object, repeatable
## language ##
* combination of
** core value object
** script
* repeatable
## script ##
* core value object, repeatable
## valueLanguage ##
* value > string
* code > string
* uri > string
* source > see source subproperties
* standard > see standard subproperties
* version > string
* note > core value object, repeatable
* valueScript > see valueScript subproperties
## valueScript ##
* value > string
* code > string
* uri > string
* note > core value object, repeatable
* version > string
* source > see source subproperties
## access ##
* url > core value object, repeatable
* physicalLocation > core value object, repeatable
* accessContact > core value object, repeatable
* digitalRepository > core value object, repeatable
* note > core value object, repeatable
## relatedResource ##
* type > string
* status > string
* displayLabel > string
* title > core value object, repeatable
* contributor > see contributor subproperties, repeatable
* event > see event subproperties, repeatable
* form > core value object, repeatable
* language > see language subproperties, repeatable
* note > core value object, repeatable
* identifier > core value object, repeatable
* standard > see standard subproperties
* subject > core value object, repeatable
* purl > string
* access > see access subproperties
* version > string
* order > integer
## adminMetadata ##
* contributor > see contributor subproperties, repeatable
* event > see event subproperties, repeatable
* language > see language subproperties, repeatable
* note > core value object, repeatable
* metadataStandard > see standard subproperties, repeatable
* identifier > core value object, repeatable
## source ##
* code > string
* uri > string
* value > string
* note > core value object, repeatable
* version > string
## standard ##
* code > string
* uri > string
* value > string
* note > core value object, repeatable
* version > string
* source > see source subproperties
## encoding ##
* code > string
* uri > string
* value > string
* note > core value object, repeatable
* version > string
* source > see source subproperties