**Name**:  DomainLabel

**Purpose**: This class breaks the many-to-many relationship between the Label class and the different domain classes of the editor package. Since each Label can be assigned to many objects and each object can have any labels, this class is needed.

**Attributes**:

| Type        | Attribute Name           | Description  |
| ------------- |:-------------:| -----:|
| Label      | label | The Label object it references. |
| Long      | domainId      |  The id of the domain object it references. |
| LabelType | labelType      |    To which domain object it references. |
|PlateSet|plate|If the value is different than null it represents a label of an experiment. If not, of a template.|

**Methods**: besides the standard accessors and mutators, this class does not implement any method.

**Associations**:
-To the Label object through the label property.
-To the Well, PlateTemplate, PlateSet and ExperimentalPlateSet objects through the combination of domainId and labelType properties. This was a convenient method of implementing just one class that could hold multiple domain classes. This allows the design to scale if desired by adding an extra labelType-domainId combination, without the need of adding an extra class to break the many-to-many relationship that could exist with the Label class.
-An association to the PlateSet if the label corresponds to an experiment. If null, it’s a label of the template. This means that any experiment using the template would also have the label.


***

**Name**:  Label

**Purpose**: Storing the labels of the different domain objects.

**Attributes**:

| Type        | Attribute Name           | Description  |
| ------------- |:-------------:| -----:|
| String      | category | The category to which the label belongs to. |
|String|name|The name of the label.|
|String|value|The value it may take.|

**Methods**: besides the standard accessors and mutators, this class does not implement any method.

**Associations**:
-To the DomainLabel class, that will break the many-to-many relationship

***






