# The XML structure used to describe the elements in QElectroTech 0.8

Or the XML element creator guide. This page aims to describe the XML structure used to store the definitions of the elements used in QElectroTech. It is aimed at QET developers but also at non-developers who would like to do without the element editor.

The main XML element is therefore the “definition” tag. In case we have more than one type of definition in the future, we use the type attribute to specify that this is an element definition.

## definition
 **is a root element**

Example:
`<definition type="element" width="" height="" hotspot_x="" hotspot_y="" orientation="dyyy" version="" link_type="">`

[attribute](elements_definition_attribute)

### child elements
 *  [uuid](elements_child_uuid)
 *  [names](elements_child_names)
 *  [informations](elements_child_informations)
 *  [description](elements_child_description)
 *  [kindInformations](elements_child_kindInformations)
 *  [elementInformations](elements_child_elementInformations)




