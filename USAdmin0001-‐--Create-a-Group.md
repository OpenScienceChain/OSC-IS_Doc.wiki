| US Identifier | USAdmin0001 |
| ------------- | ------------- |
| Name  | Create a Group |
| Description  | As a PI or a member of the Admins group of a project in the blockchain Network, I want to be able to create or initialize a Group within a project so that there is a differentiation of the type of users in that project and their privileges.|
| Acceptance Criteria | |
|1.| * A PI or an admin of a project logs on the BC Network. In the home page, there needs to be a button that says 'Create a new group for your org'.|
|2. |* When the user clicks on that button, 2 text fields need to be shown. The 1st asks for the new group Name, and the second asks for a Unique identifier of the group. The group name should be a single word that only takes alphanumeric characters. No special characters or spaces are allowed. If the group name doesn't comply with this, an error message should be shown, and the group won't be created.|
|3. |* The UUID for the group should also only take alphanumeric characters. No special characters or spaces are allowed. If the group UUID doesn't comply with this, an error message should be shown, and the group won't be created.|
|4. | * Both the group name and the UUID can't have more than 50 characters. Also, if one of these is missing, an error should be shown stating that both of these are required. |
|5. |* There is a 'Submit' button that activates once the previous fields are correctly filled. When the user hits submit, a functionality in the chaincode is invoked to start the submission of the transaction for the creation of the new group in the project. |
|6. |* The groups are Data structs within the chaincode logic, not identities in the network like peers or orgs.|
|7. |* The information of the groups is only stored in the PDC of each org, not in the public ledger. For this reason, only members of the Org/Project can create groups in that project. Therefore, the chaincode needs to verify that the peer the user is using to submit this transaction matches the user's organization.|
|8. |* Only 2 kinds of users can create a group within a Project/Org: Either the members of an already created 'Admins' group or a user who has a special certificate ID.|
|9. |* The chaincode needs to verify that the user submitting the tx for the creation of the group is part of the 'Admins' group in the project. If the use user is part of that group, the creation of the group can continue. If he isn't or the group doesn't exist yet, the chaincode does a second verification. |
|10. |* The second verification consists of the chaincode checking the certificate ID of the Submitting user. The certificate needs to have an 'OU' parameter with the value 'IAM Admin'. If the certificate doesn't have this parameter or has a different value, the chaincode should throw an error stating that the submitting user can't create a new group.|
|11. |* The chaincode then needs to check that the UUID for the group doesn't exist already in the org's PDC. If it does, an error message should be shown stating that said UUID is already in use.|
|12. |* The chaincode needs to check also that the GroupName is not in use in the PDC. If it does, an error message should be shown stating that said GroupName is already in use.|
|13. | * For a single group, 2 entries are stored in the PDC. The 1st entry is the new Group information associated with a UUID key, and the second entry in the PDC is the UUID of the new group associated with the group name key.  Both the UUID key and the group name key are created based on the parameters passed by the user, at the moment of creating the new group.|
|14. |* If the group is correctly created, a success message is shown to the user. If an error occurs during the process, it should be informed to the user.|
