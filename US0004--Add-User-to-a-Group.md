| US Identifier | US0004 |
| ------------- | ------------- |
| Name  | Add User to a Group  |
| Description  | As a PI of a research group, I would like to add users to different groups in my project, so that they can start performing transactions and reading data from the PDC and the Ledger. |
| Acceptance Criteria | * The PI or the person who will submit the addition of the User to the Group needs to have a special certificate. This certificate is provided by the Stewards of the OSC-IS network. |
|| * When the PI invokes this functionality, the chaincode should look for his certificate. If said certificate doesn't exist, the PI can't create any project. If the certificate exists, it should have an attribute called "OU", with the  "admin" value. If that is the case, the PI can continue with the addition of the user to a group. If not, an error message should be shown saying that the IP doesn't have enough privileges.|  