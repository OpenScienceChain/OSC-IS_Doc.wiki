# Acceptance criteria

| US Identifier | USUsr0001 |
| ------------- | ------------- |
| Name  | List Schema by Project ID |
| Description  | As an user (PI or User) of the BC network, I want to list all the Schemas associated to the project I belong to, so that I can later check them out. |
| Acceptance Criteria | |
|1. |* The user gets authenticated to the network, under an specific Project Id.|
|2. |* The user sends out an invocation through the Org's API, to list all the Schemas IDs created for their specific project.|
|3. |* The user doesn't have to provide the project Id associated to the project he/she belongs to. The project ID is obtained through the API.|
|4. |* The user gets a list of Schemas IDs in a JSON format.|
|5. |* If there a non Schemas submitted yet, they user gets a message stating that.|

# Assessment (INVEST)
| CRITERIA | REVIEW |
| ------------- | ------------- |
| Independent  | Story is independent enough.|
| Negotiable | The story is negotiable.|
| Valuable | The story is valuable for the user because it helps them obtain critical information about schema history.|
| Estimable | Estimation of the story will need the rest of the team's assessment. |
| Small | The story is small and can be handled on time.|
| Testable | The acceptance criteria establish specific conditions that determine where tests may be appropriately applied.|