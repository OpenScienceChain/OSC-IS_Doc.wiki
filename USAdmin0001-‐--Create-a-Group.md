| US Identifier | USAdmin0001 |
| ------------- | ------------- |
| Name  | Create a Group |
| Description  | As a Manager of the blockchain Network, I want to be able to create or initialize a Group within a project so that there is a differentiation of the type of users within said project and their privileges.|
| Acceptance Criteria | |
|1. |* |
|2. |* A group is created by submitting a tx to the bc network.|
|2. |* The manager needs to pass as parameters a Unique Identifier for the group (UUID), and a human-readable group name.|
|3. |* The groups are Data structs within the chaincode logic, not identities in the network.|
|4. |* The information of the groups is only stored in the PDC of each org, not in the public ledger.|
|5. |* When the manager submits the tx, the chaincode needs to check that the UUID for the group doesn't exist already in the org's PDC. If it does, an error message should be shown stating that said UUID is already in use.|
|6. |* The chaincode needs to check also that the GroupName is not in use in the PDC. If it does, an error message should be shown stating that said GroupName is already in use.|
|2. |* The chaincode needs to verify that the peer the user is using matches the user's organization.|
|3. |* When the PI invokes this functionality, the chaincode should look for her certificate. If said certificate doesn't exist, the PI can't create any project. If the certificate exists, it should have an attribute called "OU", with the "admin" value. If that is the case, the user can continue with the creation of the project. If not, an error message should be shown saying that the user doesn't have enough privileges.|
|4. |* The user needs to use a "TransientMap" to pass arguments to this functionality.|
|5. |* In the TransientMao, the user needs to pass as parameters the name of the Project, and the name of the group. The incomig transient map should have the form: {\"GroupName\":\"Admin\",\"ProjectName\":\"NanomagnetismProject\"}. When a user provides such arguments, i.e. GroupName is different from ProjectName, the chaincode should know that the user intends to create a Group, not a Project.|
|6. |* There is no restriction to the name of the group. However, members of the group called "Admin" will have more privileges than members of other groups within the same project.|
|7. |* The chaincode should verify that the project already exists. If a project doesn't exist, the chaincode should throw an error saying this. The chaincode should get the Project from the PDC using the ProjectName argument.|
|8. |* The chaincode should verify that the group with the Group Id "OrgName"."ProjectName"."GroupName" doesn't exist. "ProjectName" and "GroupName" are the values of the arguments in the transientMap. In the example above, those values would be: NanomagnetismProject and Admin. If that group already exists, the chaincode should throw an error.| 
|9. |* Then, the chaincode should create a group Struct with the following attributes:|
||1. GID: GID, where GID (Group Identity) is: "OrgName"."ProjectName"."GroupName", where OrgName is the name of the organization and the chaincode should be able to get this name easily.|
||2. GroupName: GroupName|
||3. Project: PID, where PID is: "OrgName"."ProjectName"|
||4. Users: []User{}, is an empty Users array|
||5. Org: OrgName|
||6. Groups: []Group{}, an empty Groups array.|
|10. |* Once the GROUP is created, the GROUP needs to be stored in the PDC of the Organization with the correct namespace so that it is unique in the network.|
|11. |* Then, the chaincoide should get the Project using the PID: "OrgName"."ProjectName". If it can't get the project, it should throw an error. Then, it should add the new group to the Project and after that, the updated project should be updated to the PDC. The group is added as an element of the array Groups in the Project struct. The group will be added as a Group struct. We won't add the name of the project to this array.|
