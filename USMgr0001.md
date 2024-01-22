# Acceptance criteria

| US Identifier | USMgr0000 |
| ------------- | ------------- |
| Name  | Mount HLF BC Network skeleton on GCP or similar cloud provider. |
| Description  | As a Manager of the BlockChain network, I want to mount a skeleton of an HLF Test BC Network in a cloud provider, so that later on, users of said BC can enroll themselves, create Organizations, and submit data.  |
| Acceptance Criteria | |
|1. |* A user identified as a PI of a new project sends a request to the network manager to create a new organization/Project. This request will have associated an APIUserID, which the managers will use as the identifier of the PI. This APIUserID can simply be an institutional email address of said PI. |
|2. |* Once the manager receives the request of the PI, the manager creates a transaction in one of the ordering nodes of the orderer org to register a new organization in the network.|
|3. |* The organization should be correctly added to the network's consortium.|
|3. |* The organization should be correctly added to the network's unique channel.|
|5. |* The organization must be able to install and instantiate the main Chaincode of the channel.|
|4. |* The peers of the new org should have privileges to execute the chaincode of the channel and submit transactions.|
|5. |* The organization needs to be created with a unique name or identifier. There can't be 2 orgs with the same name. |
|6. |* When a new org is created, an API instance for that org also needs to be created for communication with the users of said org. That API instance can be containerized and it will be a unique communication point between the Peers of the new org and the users.|
|7. | * Peers of the new org can't be exposed to the Internet, except through the API instance mentioned in the previous criteria. |
|8. |* The API needs to be logically and securely connected to the peers of the new org so that requests of users can be seamlessly converted to transactions or invocations of the chaincode.|
|9. |* The managers then generate a token for the PI, which will be associated with the PI APIUserID and identify the PI as the 1st Admin of the new Organization. |
|10.| * The new organization needs to be created with 2 new groups: Admin and Users. The PI identity will be added to the Admin group as this person is to be responsible for administering the new Org. |
# Assessment (INVEST)
| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | The story is not independent since it relies on the existence of a network to be able to create and subscribe to an org in said Network. Since the Network doesn't exist yet, this Story can't be implemented. |
| Negotiable | There is plenty to negotiate/define in the development of this story. |
| Valuable | The story is not only valuable but critical, to bring value to the end Users of the network.|
| Estimable | Estimation of the story will need the rest of the team's assessment. The story is too big to be properly estimated. |
| Small | The story is too big since it involves many steps and processes. The story can be better tackled if splitted temptatively like this: 1) Subscription of a new Organization in the Network. 2) Creation of a new group in an org. 3) Enrollment of new org in the network's channel. 4) Installation of Chaincode in new Org's peers. 5) Creation of an API instance to communicate new org's peers with end users. 6) Enrollment of a user as an Admin in an Org.|
| Testable | The acceptance criteria don't establish specific enough conditions that determine where tests may be appropriately applied because the story is to big. |