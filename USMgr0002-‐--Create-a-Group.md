| US Identifier | USMgr0002 |
| ------------- | ------------- |
| Name  | Create a Group - Manager|
| Description  | As a PI of a research group or as a Manager of the blockchain Network, I want to be able to create or initialize a Group within a project so that there is a differentiation of the type of users within said project and their privileges.|
| Acceptance Criteria | |
|1. |* When an Org/Project is created by a Manager, 2 groups need to be created 1st within said project: 'Admins' and 'Users'.|
|2. |* A group is created by submitting a tx to the bc network. That tx can be submitted by either the Managers of the netwk or a member of the 'Admins' group. When a new Project is created, and the 2 initials groups are created, the PI who requested the creation of the Project is added to both. Hence, said PI can also create other groups in his own project.|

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
