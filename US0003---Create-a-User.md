| US Identifier | US0003 |
| ------------- | ------------- |
| Name  | Create a User  |
| Description  | As a PI of a research group, I would like to create users in the Organization, so that they can start performing transactions and reading data from the PDC and the Ledger. |
|Aceptance Criteria|* The PI or the person who will submit the creation of the User needs to have a special certificate. This certificate is provided by the Stewards of the OSC-IS network.|
||* The chaincode needs to verify that the peer the user is using matches the user's organization.|
||* When the PI invokes this functionality, the chaincode should look for his certificate. If said certificate doesn't exist, the PI can't create any User. If the certificate exists, it should have an attribute called "OU", with the "admin" value. If that is the case, the PI can continue with the creation of the User. If not, an error message should be shown saying that the PI doesn't have enough privileges.|
||* The PI needs to use a "TransientMap" to pass arguments to this functionality.|
||* In the TransientMap, the PI needs to pass as parameters the name of the Project, and the name of the group. The APIUserID needs to be passed as parameter in the transientMap as well, and this argument should be obtained from the Organization's Portal or API. |
||The incoming transient map should have the form: {\"APIUserId\":\"benitoPinedaGonzales@gmail.com\",\"Project\":\"Nanomagnetism\",\"Group\": \"Admin\"}. In this example, the user identified by the APIUserId benitoPinedaGonzales@gmail.com will be created and added to the Group Admin of the Nanomagnetism Project. The org name is implicit and is obtained with a simple function.|
|||