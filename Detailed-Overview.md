This section describes all the classes of the domain model, the associations between them and how they interact among each other.

# Class Diagram

![Class Diagram](https://github.com/surnorte/capstone/blob/master/web-app/images/class_diagram.png)

Each Scientist can create multiple ExperimentalPlateSets and multiple PlateTemplates. Based on his experiments, he can then import Results back into the system once the experiment has been concluded.

The Results are parsed according to the Equipment used. The Equipment can be created dynamically storing the information of how to parse that Equipment. 

The information for a PlateTemplate is distributed in the domain classes PlateTemplate, Well and DomainLabel. For the experiment, the information is stored in ExperimentalPlateSet, PlateSet and DomainLabel. Finally, for a Result, the information is stored in ResultPlate, ResultWell and ResultLabel.

The previous class diagram will be disassembled for a better understanding the design and the logic.