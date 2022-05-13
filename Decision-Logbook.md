# General Information
To strengthen our decisions on a specific option we used for each decision a decision matrix with weighted criterias. For each option we gave a value between one and ten on every criteria to reach a score for the respective option. Therefore we have reached a technical value for each option.

# Use JSON file based Backend 

<details>
<summary>Show</summary>

* Status: accepted
* Date: 2022-03-24
* Deciders: {list everyone involved in the decision} <!-- optional -->

## Context and Problem Statement

The idea was brought up, to use static JSON files as data store for the Web API which serves data to the Frontend.

## Considered Options
### Option 1: Refactor backend to use JSON files 
Implement a process that outputs all necessary data for the frontend to operate. With this process a lot of backend logic can be eliminated due to the fact, that no dedicated API is necessary anymore. However an additional process has to be implemented to generate the JSON files.

### Option 2: Keep dedicated Backend as API
Stick with the current implementation of the API and keep a dedicated backend as well as a database for provide the data to the frontend. This is more ressource intensive than the first option but not bound to a complete refactoring of this component.

## Decision Outcome

We have decided to stick with option 1. The backend will be refactored to use JSON files, because the data is very static and only rarely updated, but read often. This way, it is not necessary to load any data from a DB and transform it into matching JSON format on every request. The ReadModel update service will be refactored to output JSON files instead of a database.

### Decision Matrix
| Criteria       | Weighting | Option 1 | Option 2 |
|----------------|-----------|----------|----------|
| Performance    | 30%       | 8        | 6        |
| Maintainablity | 40%       | 10       | 10       |
| Simplicity     | 20%       | 9        | 8        |
| Memory usage   | 10%       | 7        | 5        |
| Score          | 100%      | 8.9      | 7.9      |

</details>

# Number of deployment environments

<details>
<summary>Show</summary>

* Status: accepted
* Date: 2022-04-22

## Context and Problem Statement

The decision needed to be made, which and how many deployment environments there should be.

## Considered Options

* Two environments: Dev and Prod
* Three environments: Dev, Stage and Prod

## Decision Outcome

Chosen option: Three environments (Dev, Stage, Prod) will be used. That way, dev can be used flexibly by the developers to try out things, while a stable Staging environment is available to allow testers to test the application on a more fixed version. The chosen webserver can easily host all three environments and the additional environment will not cause a lot of traffic that would influence the performance of the productive version.

</details>



# URL Routing Structure
<details>
<summary>Show</summary>

</details>



# Template
<details>
<summary>Show</summary>

# {short title of solved problem and solution}

* Status: {proposed | rejected | accepted | deprecated | … | superseded by [ADR-0005](0005-example.md)} <!-- optional -->
* Deciders: {list everyone involved in the decision} <!-- optional -->
* Date: {YYYY-MM-DD when the decision was last updated} <!-- optional -->

Technical Story: {description | ticket/issue URL} <!-- optional -->

## Context and Problem Statement

{Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.}

## Decision Drivers <!-- optional -->

* {driver 1, e.g., a force, facing concern, …}
* {driver 2, e.g., a force, facing concern, …}
* … <!-- numbers of drivers can vary -->

## Considered Options

* {option 1}
* {option 2}
* {option 3}
* … <!-- numbers of options can vary -->

## Decision Outcome

Chosen option: "{option 1}", because {justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force {force} | … | comes out best (see below)}.

### Positive Consequences <!-- optional -->

* {e.g., improvement of quality attribute satisfaction, follow-up decisions required, …}
* …

### Negative Consequences <!-- optional -->

* {e.g., compromising quality attribute, follow-up decisions required, …}
* …

## Pros and Cons of the Options <!-- optional -->

### {option 1}

{example | description | pointer to more information | …} <!-- optional -->

* Good, because {argument a}
* Good, because {argument b}
* Bad, because {argument c}
* … <!-- numbers of pros and cons can vary -->

### {option 2}

{example | description | pointer to more information | …} <!-- optional -->

* Good, because {argument a}
* Good, because {argument b}
* Bad, because {argument c}
* … <!-- numbers of pros and cons can vary -->

### {option 3}

{example | description | pointer to more information | …} <!-- optional -->

* Good, because {argument a}
* Good, because {argument b}
* Bad, because {argument c}
* … <!-- numbers of pros and cons can vary -->

## Links <!-- optional -->

* {Link type} {Link to ADR} <!-- example: Refined by [ADR-0005](0005-example.md) -->
* … <!-- numbers of links can vary -->
</details>