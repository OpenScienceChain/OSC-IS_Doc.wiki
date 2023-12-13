| US Identifier | US0001 |
| ------------- | ------------- |
| Name  | Create a new Organization in the BlockChain Network |
| Description  | As a Manager of the BlockChain network, I want to create and/or subscribe a new organization to the network, so that it can start getting users on Board who then will submit data to the blockchain through said organization |
| Acceptance Criteria | |
|1. |* A user identified as a PI of a new Project sends out a request to the managers of the network for the creation of an Organization/Project. This request will have associated an APIUserID, which is the identifier of the PI.|
|2. |* The Manager of the network uses his root certificate to log on to the Centralized Fabric CA. Once there, the manager checks for the identity of the PI in the Fabric CA, using the PI's APIUserId. This will be done through the CA client tool (fabric-ca-client). Only the managers get access to the Fabric CA.|
|3. |* If the APIUserID provided is associated with an active certificate in the Fabric CA db, it means that the PI is a participant in the network. Continue with requirement # 5. |
|4. |* If the APIUserID provided is not associated with an active certificate in the Fabric CA db, it means that the PI is not yet a participant in the network. The managers then reply to the PI asking if she wishes to subscribe to the network and create a new user for her, or reactivate her certificate, depending on the user case. If she replies yes, the manager generates the cryptographic material for a new User and submits a transaction in the network to create a new User associated with the APIUserID provided initially, and a Unique user identifier. |
|5. | * Once it is confirmed that the user exists in the network, the manager creates the cryptographic material for the new org using Fabric CA: Org's MSP and peers' certificates. Then, the manager associates the User certificates with the Admin role in the new org.  |
|6. | * Then, the manager submits a tx using the ordering node to create the new Org in the blockchain. The manager also submits a transaction to create a group within the network called 'Admins' group, and associates adds the ID of the PI in said group. |


 

