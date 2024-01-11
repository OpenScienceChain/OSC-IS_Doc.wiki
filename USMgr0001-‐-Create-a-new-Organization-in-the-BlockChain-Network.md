
# Acceptance criteria

| US Identifier | USMgr0001 |
| ------------- | ------------- |
| Name  | Create a new Organization in the BlockChain Network |
| Description  | As a Manager of the BlockChain network, I want to create and/or subscribe a new organization to the network, so that it can start getting users on Board who then will submit data to the blockchain through said organization |
| Acceptance Criteria | |
|1. |* A user identified as a PI of a new Project sends out a request to the managers of the network for the creation of an Organization/Project. This request will have associated an APIUserID, which is the identifier of the PI.|
|2. |* The Manager of the network uses his root certificate to log on to the Centralized Fabric CA. Once there, the manager checks for the identity of the PI in the Fabric CA, using the PI's APIUserId. This will be done through the CA client tool (fabric-ca-client). Only the managers get access to the Fabric CA.|
|3. |* If the APIUserID provided is associated with an active certificate in the Fabric CA db, it means that the PI is a participant in the network. Continue with requirement # 5. |
|4. |* If the APIUserID provided is not associated with an active certificate in the Fabric CA db, it means that the PI is not yet a participant in the network. The managers then reply to the PI asking if she wishes to subscribe to the network and create a new user for her, or reactivate her certificate, depending on the user case. If she replies yes, the manager generates the cryptographic material for a new User and submits a transaction in the network to create a new User associated with the APIUserID provided initially, and a Unique user identifier. |
|5. | * Once it is confirmed that the user exists in the network, the manager creates the cryptographic material for the new org using Fabric CA: Org's MSP and peers' certificates. Then, the manager associates the User certificates with the Admin role in the new org.  |
|6. | * Then, the manager submits a tx using the ordering node to create the new Org in the blockchain. |
|7. |* The manager will use an App/Service that will carry out all these checks, the creation of cryptographic material, and tx submissions, given each requirement described above. The app/service will take as input the certificates of the manager to access the Fabric-CA and the ordering node. It will also use the APIUserID, and a flag that states whether or not the certificates for a new user should be created in case these certificates don't exist yet. If said flag is not provided, the service should show a message asking the manager to confirm if the certs should be created or not. It should also take the name of the new org/project as a parameter.|
|8. | * The app/Service should return an error message in case the OrgName already exists in the network, and should ask the manager to provide a new Org/Project name.|
|9. |* A PI might be part of different projects/Org. For this reason, the app/service shouldn't raise a flag in case the PI already belongs to a different Project/Org.|


# Assessment (INVEST)


| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | The story is not independent since it relies on the existence of a network to be able to create and subscribe to an org in said Network. Since the Network doesn't exist yet, this Story can't be implemented. |
| Negotiable | There is plenty to negotiate/define in the development of this story. |
| Valuable | The story is not only valuable but critical, to bring value to the end User.|
| Estimable | Estimation of the story will need the rest of the team's assessment. |
| Small | The story looks small enough to be implemented by one or 2 developers in the lapse of 2 to 3 weeks.|
| Testable | The acceptance criteria establish specific conditions that determine where tests may be appropriately applied.|

 

