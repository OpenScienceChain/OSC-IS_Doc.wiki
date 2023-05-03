| US Identifier | US0001 |
| ------------- | ------------- |
| Name  | Create a Project  |
| Description  | As a PI of a research group, I want to be able to create or initialize a project in the network so my group and I can start submitting data to the ledger  |
| Acceptance Criteria | * The PI or the person who will submit the creation of the Project to the network needs to have a special certificate. This certificate is provided by the Stewards of the OSC-IS network.  |
|| * When the PI invokes this functionality, the chaincode should look for his certificate. If said certificate doesn't exist, the PI can't create any project. If the certificate exists, it should have an attribute called "OU", with the "admin" value. If that is the case, the user can continue with the creation of the project. If not, an error message should be shown saying that the user doesn't have enough privileges.|
|| * Then, the chaincode needs to verify that the peer the user is using matches the user's organization.|
|| * The user needs to use a "TransientMap" to pass arguments to this functionality. |
||* The user needs to pass as parameters the name of the Project twice. This can be arrange through an API, so that the incomig transient map has the form: `_{\"GroupName\":\"OSC-IS_PROJECT\",\"ProjectName\":\"OSC-IS_PROJECT\"}_` |
|| * Since we're using the function 'NewGroup()' for creating both Projects and groups, the way the chaincode knows it needs to create a project and not a group is by|
