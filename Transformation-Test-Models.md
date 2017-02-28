The EnterpriseArchitectBridge contains a transformation from the EA object model to the papyrus UML meta model.
There are [several models](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/tree/transformation/transformation/de.cooperateproject.eabridge.transformation/model) to test the behavior of the database mapping and transformation.

## Workflow
To create a new model with test cases, follow theses steps:

1. Initialize a database, follow [these](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/wiki/Initialize-Database) instructions
2. Create a (class) model in Enterprise Architect
3. Use Liquibase to convert the database into a changelog file
4. Copy the changelog file into the cloned project, create a [test class](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/src/de/cooperateproject/eabridge/transformation/TransformationTestBase.java)
5. Use the provided code to generate a XMI-File with the given meta model
6. Write your own test code for the given model ([example 1](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/src/de/cooperateproject/eabridge/transformation/PortableTest.java), [example 2](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/src/de/cooperateproject/eabridge/transformation/VehicleTest.java)).

## Test Models
### People
Simple package and class to test Attributes, Operations and operation parameters.

![People Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/model/People/People.PNG)

### Vehicles
Contains one package and several class to test generalization and inheritance.

![Vehicles Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/model/Vehicles/Vehicles.PNG)

### Portable
Simple model with one package, one class and one interface to test realization and implementation.

![Portable Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/model/Portable/Portable.PNG)

### SimpleAssociation
Abstract scenario with five classes and different kinds of associations between them.

![Simple Association Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/model/SimpleAssociation/SimpleAssociation.PNG)

### AdvancedAssociation
This model uses different types of association and special features of associations like multiplicity.

![Advanced Association Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/blob/transformation/transformation/de.cooperateproject.eabridge.transformation/model/AdvancedAssociation/AdvancedAssociation.PNG)

### Nested
Abstract scenario with nested packages and classes.

![Nested Diagram](https://github.com/Cooperate-Project/EnterpriseArchitectBridge/raw/transformation/transformation/de.cooperateproject.eabridge.transformation/model/Nested/Nested.PNG)