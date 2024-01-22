
# Acceptance criteria

| US Identifier | USMgr0001 |
| ------------- | ------------- |
| Name  | Create a new Organization in the BlockChain Network |
| Description  | As a Manager of the BlockChain network, I want to subscribe a new organization to the network, so that it can start getting users on Board who then will submit data to the blockchain through said organization |
| Acceptance Criteria | |
|1. |* A user identified as a PI of a new project sends a request to the network manager to create a new organization/Project. This request will have associated an APIUserID, which the managers will use as the identifier of the PI. This APIUserID can simply be an institutional email address of said PI. |
|2. |* Once the manager receives the request of the PI, the manager creates a transaction in one of the ordering nodes of the orderer org to register a new organization in the network.|
|3. |* The new org should be added to the unique channel that exists in the network|



# Assessment (INVEST)


| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | The story is not independent since it relies on the existence of a network to be able to create and subscribe to an org in said Network. Since the Network doesn't exist yet, this Story can't be implemented. |
| Negotiable | There is plenty to negotiate/define in the development of this story. |
| Valuable | The story is not only valuable but critical, to bring value to the end User.|
| Estimable | Estimation of the story will need the rest of the team's assessment. |
| Small | The story looks small enough to be implemented by one or 2 developers in the lapse of 2 to 3 weeks.|
| Testable | The acceptance criteria establish specific conditions that determine where tests may be appropriately applied.|

 

