
# Acceptance criteria

| US Identifier | USMgr0000 |
| ------------- | ------------- |
| Name  | Mount HLF BC Network skeleton on GCP or similar cloud provider. |
| Description  | As a Manager of the BlockChain network, I want to mount a skeleton of an HLF Test BC Network in a cloud provider, so that later on it is possible for users of said BC to enroll themselves, create Organizations, and submit data.  |
| Acceptance Criteria | |
|1. |* We will use HLF architecture to mount the Network. |
|2. |* We will use the HLF Test Network implementation and we'll mount it on a VM in GCP. The network will use one Orderer organization with a certain number of peers to be defined, one channel, and no other orgs since these orgs will be subscribed to the network later on in a different story. |
|3. |* We will use a Fabric CA client component to keep a registry of the identities that will be created in the network, with their respective permission, privileges, and restrictions.|



# Assessment (INVEST)


| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | The story is not independent since it relies on the existence of a network to be able to create and subscribe to an org in said Network. Since the Network doesn't exist yet, this Story can't be implemented. |
| Negotiable | There is plenty to negotiate/define in the development of this story. |
| Valuable | The story is not only valuable but critical, to bring value to the end User.|
| Estimable | Estimation of the story will need the rest of the team's assessment. |
| Small | The story looks small enough to be implemented by one or 2 developers in the lapse of 2 to 3 weeks.|
| Testable | The acceptance criteria establish specific conditions that determine where tests may be appropriately applied.|

 

