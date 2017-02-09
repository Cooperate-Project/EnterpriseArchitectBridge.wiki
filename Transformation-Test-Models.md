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