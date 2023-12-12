| US Identifier | US0001 |
| ------------- | ------------- |
| Name  | Create a new Organization in the BlockChain Network |
| Description  | As a Manager of the BlockChain network, I want to create and/or subscribe a new organization to the network, so that it can start getting users on Board who then will submit data to the blockchain through said organization |
| Acceptance Criteria | |
|1. |* The Manager of the network should have a root certificate to operate the ordering node. The Manager or set of Managers can use this ordering node to create new organizations.|
|2. |* A user identified as a PI of a Project needs to reach out to the managers of the network to request the creation of an Organization. Then, the managers pick up the request and, using a centralized Certificate Authority (CA) provided by Fabric CA, they generate the cryptographic material necessary for the creation of the identities within the org. |
|3. |* The centralized CA is operated only by the Managers.|
|3. |* The identities to be created within the org are: Organization's MSP, Peer IDs, and Admins Certificates. |
|4. | * The Managers need to check if the PI requesting the creation of the Org exists already as a user in the network or not. If he exists, his certificates will be associated with the new org with the Admin role. If he doesn't exist, new cryptographic material will be created for him and he will be given the admin role of the new org. |
|4. |* The manager will check the existence of the identity of the PI by querying the central fabric CA if said identity has been issued and is active. This will be done through the CA client tool (fabric-ca-client). Only the managers get access to the Fabric CA.|
|7. |* |


