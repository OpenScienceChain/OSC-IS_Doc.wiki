| US Identifier | USAdmin0001 |
| ------------- | ------------- |
| Name  | Create a Group |
| Description  | As a PI or a member of the Admins group of a project in the blockchain Network, I want to be able to create or initialize a Group within a project so that there is a differentiation of the type of users in that project and their privileges.|
| Acceptance Criteria | |
|1. |* A group is created by submitting a tx to the bc network.|
|2. |* The PI or Admin needs to pass as parameters a Unique Identifier for the group (UUID), and a human-readable group name. If one of them is missing, the chaincode should throw an error.|
|3. |* The groups are Data structs within the chaincode logic, not identities in the network like peers or orgs.|
|4. |* The information of the groups is only stored in the PDC of each org, not in the public ledger. For this reason, only members of the Org/Project can create groups in that project. Therefore, the chaincode needs to verify that the peer the user is using to submit this transaction matches the user's organization.|
|5. |* Only 2 kinds of users can create a group within a Project/Org: Either the members of an already created 'Admins' group or a user who has a special certificate ID.|
|6. |* The chaincode needs to verify that the user submitting the tx for the creation of the group is part of the 'Admins' group in the project. If the use user is part of that group, the creation of the group can continue. If he isn't or the group doesn't exist yet, the chaincode does a second verification. |
|7. |* The second verification consists of the chaincode checking the certificate ID of the Submitting user. The certificate needs to have an 'OU' parameter with the value 'IAM Admin'. If the certificate doesn't have this parameter or has a different value, the chaincode should throw an error stating that the submitting user can't create a new group.|
|8. |* The chaincode then needs to check that the UUID for the group doesn't exist already in the org's PDC. If it does, an error message should be shown stating that said UUID is already in use.|
|9. |* The chaincode needs to check also that the GroupName is not in use in the PDC. If it does, an error message should be shown stating that said GroupName is already in use.|
|10. | * For a single group, 2 entries are stored in the PDC. The 1st entry is the new Group information associated with a UUID key, and the second entry in the PDC is the UUID of the new group associated with the group name key.  |
