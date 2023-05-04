| US Identifier | US0002 |
| ------------- | ------------- |
| Name  | Create a Group |
| Description  | As a PI of a research group, I want to be able to create or initialize a Group within a project so my group and I can start submitting data to the ledger  |
| Acceptance Criteria | * The PI or the person who will submit the creation of the Group to the Project needs to have a special certificate. This certificate is provided by the Stewards of the OSC-IS network.  |
||* The chaincode needs to verify that the peer the user is using matches the user's organization.|
||* When the PI invokes this functionality, the chaincode should look for her certificate. If said certificate doesn't exist, the PI can't create any project. If the certificate exists, it should have an attribute called "OU", with the "admin" value. If that is the case, the user can continue with the creation of the project. If not, an error message should be shown saying that the user doesn't have enough privileges.|
||* The user needs to use a "TransientMap" to pass arguments to this functionality.|
||* In the TransientMao, the user needs to pass as parameters the name of the Project, and the name of the group. The incomig transient map should have the form: {\"GroupName\":\"Admin\",\"ProjectName\":\"NanomagnetismProject\"}. When a user provides such arguments, i.e. GroupName is different from ProjectName, the chaincode should know that the user intends to create a Group, not a Project.|
||* There is no restriction to the name of the group. However, members of the group called "Admin" will have more privileges than members of other groups within the same project.|
||* The chaincode should verify that the project already exists. If a project doesn't exist, the chaincode should throw an error saying this. The chaincode should get the Project from the PDC using the ProjectName argument.|
||* The chaincode should verify that the group with the Group Id "OrgName"."ProjectName"."GroupName" doesn't exist. "ProjectName" and "GroupName" are the values of the arguments in the transientMap. In the example above, those values would be: NanomagnetismProject and Admin. If that group already exists, the chaincode should throw an error.| 
||* Then, the chaincode should create a group Struct with the following attributes:|
||1. GID: GID, where GID (Group Identity) is: "OrgName"."ProjectName"."GroupName", where OrgName is the name of the organization and the chaincode should be able to get this name easily.
2. GroupName: GroupName|
