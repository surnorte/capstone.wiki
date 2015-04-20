Object Dictionary

Name:  DomainLabel
Purpose: This class breaks the many-to-many relationship between the Label class and the different domain classes of the editor package. Since each Label can be assigned to many objects and each object can have any labels, this class is needed.
Attributes:

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |


Type | Attribute Name | Description | 
Label| label|The Label object it references.


Long
domainId
The id of the domain object it references.
LabelType
labelType
To which domain object it references.
PlateSet
plate
If the value is different than null it represents a label of an experiment. If not, of a template.
