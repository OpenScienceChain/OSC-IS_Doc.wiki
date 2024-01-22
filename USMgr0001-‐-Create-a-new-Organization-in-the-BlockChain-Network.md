
# Acceptance criteria

| US Identifier | USMgr0001 |
| ------------- | ------------- |
| Name  | Create a new Organization in the BlockChain Network |
| Description  | As a Manager of the BlockChain network, I want to subscribe a new organization to the network, so that it can start getting users on Board who then will submit data to the blockchain through said organization |
| Acceptance Criteria | |
|1. |* A user identified as a PI of a new project sends a request to the network manager to create a new organization/Project. This request will have associated an APIUserID, which the managers will use as the identifier of the PI. This APIUserID can simply be an institutional email address of said PI. |
|2. |* Once the manager receives the request of the PI, the manager creates a transaction in one of the ordering nodes of the orderer org to register a new organization in the network.|
|3. |* The organization should be correctly added to the network's consortium.|
|4. |* The peers of the new org should have privileges to execute the chaincode of the channel and submit transactions.|
|5. |* The organization must be able to install and instantiate smart contracts.|
|5. |* The organization needs to be created with a unique name or identifier. There can't be 2 orgs with the same name. |
|6. |* When a new org is created, an API instance for that org also needs to be created for communication with the users of said org. That API instance can be containerized and it will be a unique communication point between the Peers of the new org and the users.|
|7. | * Peers of the new org can't be exposed to the Internet, except through the API instance mentioned in the previous criteria. |



# Assessment (INVEST)


| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | The story is not independent since it relies on the existence of a network to be able to create and subscribe to an org in said Network. Since the Network doesn't exist yet, this Story can't be implemented. |
| Negotiable | There is plenty to negotiate/define in the development of this story. |
| Valuable | The story is not only valuable but critical, to bring value to the end User.|
| Estimable | Estimation of the story will need the rest of the team's assessment. |
| Small | The story looks small enough to be implemented by one or 2 developers in the lapse of 2 to 3 weeks.|
| Testable | The acceptance criteria establish specific conditions that determine where tests may be appropriately applied.|

 

