This section describes all the classes of the domain model, the associations between them and how they interact among each other.

# Class Diagram

![Class Diagram](https://github.com/surnorte/capstone/blob/master/web-app/images/class_diagram.png)

Each Scientist can create multiple ExperimentalPlateSets and multiple PlateTemplates. Based on his experiments, he can then import Results back into the system once the experiment has been concluded.

The Results are parsed according to the Equipment used. The Equipment can be created dynamically storing the information of how to parse that Equipment. 

The information for a PlateTemplate is distributed in the domain classes PlateTemplate, Well and DomainLabel. For the experiment, the information is stored in ExperimentalPlateSet, PlateSet and DomainLabel. Finally, for a Result, the information is stored in ResultPlate, ResultWell and ResultLabel.

The previous class diagram will be disassembled for a better understanding the design and the logic.

## Editor Class Diagram

![Editor Class Diagram](https://github.com/surnorte/capstone/blob/master/web-app/images/editor_class_diagram.png)

When the user wants to create a plate template, a PlateTemplate is created associating many Well objects to it.  This last domain class will only store the basic information of the well such as row and column. The template supports multiple labels per well, and multiple labels per plate. A label is any piece of information that can describe a well/plate. Since there could be a multiple association between an object and a well, the DomainLabel class brakes the many-to-many relationship. 

Templates are information of plates and wells that can be used in multiple experiments. This experiment supports the storage of multiple labels per template (at the plate or well level) and multiple labels per experiment (that are not replicated into other experiments using the same template). For achieving that, the DomainLabel class has two important fields: labelType and plate. With the labelType property, it is specified if it’s a Well/PlateTemplate/Experiment label. If plate is null, it means that it corresponds to a template. Instead, if it has a value assigned, the label corresponds to a particular experiment.

Finally, the PlateSet domain class represent each physical plate of an experiment.

## Parser Class Diagram

![Parser Class Diagram](https://github.com/surnorte/capstone/blob/master/web-app/images/parser_class_diagram.png)

What’s important to point out, is that the parsing is done on the client side. So the server stores only the basic information that could be needed to filter different equipments and that’s done with the name, machineName and description properties. Then, the config property will only store the JSON received from the client on how to process and parse a file for that equipment. So later, when a user selects an existing equipment, the JSON is passed back to the client in the same way it has been received.

This allows the system to dynamically learn how to parse different equipment without almost no limitation.

## Result Class Diagram

![Result Class Diagram](https://github.com/surnorte/capstone/blob/master/web-app/images/result_class_diagram.png)

Once a file has been parsed, it’s stored conveniently in multiple domain classes. The Result domain class holds the information of the Equipment and ExperimentalPlateSet used. With that, each plate of the result is stored in the ResultPlate class. Then, each well of the plate is stored in the ResultWell that is linked to the experiment Well object.

At this point, the results that are stored into the wells are connected to the wells defined in the experiment with the use of the barcode of the real physical plate. In this way it’s possible to join the information of the template and experiment to the results obtained.

Each Result, ResultPlate and ResultWell may have different labels or values stored. This is achieved with the ResultLabel class. With the help of the internal properties labelType (WELL, PLATE or RESULT) and scope (LABEL, RAW_DATA or NORMALIZED_DATA), it can be differentiated the type of data that the class is storing: either a label or a value (the raw data or data that has been processed) and with the labelType and domainId it is identified to which level it would be applied that label. 

## Enumerators

Some enumerators have been used in the different domain classes to define the property type.
These are:

![Enumerator](https://github.com/surnorte/capstone/blob/master/web-app/images/enumerators.png)

For the DomainLabel class, the enumerator is used together with the domainId property to uniquely identify a domain class.

The WellControl enumerator is used to identify the type of well.

In the case of the ResultLabel domain class, both enumerators LabelScope and LabelType define the type of label and to which object it’s applied: if it’s the numeric data value, it’s stored either as a RAW_DATA or NORMALIZED_DATA depending what type of data is and it applies to the WELL level. If not it’s a LABEL that could be either at the experiment level (RESULT), or the PLATE or WELL level.
