# General Information
We decided to use a decision matrix for every architecture decision to evaluate every option based on certain weighted criterias. Therefore we decided on a value between 1 and 10 (1 = not suited, 10 = well suited) how well a option suits a certain criteria. Eventually we received a numeric value for every option and could easily reach our decision.

# URL Routing Structure
<details>
<summary>Show</summary>
* Status: accepted
* Date: 2022-03-10
* Deciders: Jason Egger, Marco Isele, Severin Zahler

## Context and Problem Statement
The ingame chat implemented in PokeOne does not allow a user to click a link. Therefore a user should be able to easily write it into their browser of choice.

## Considered Options
### Option 1: Flat URL Structure
The first option is to implement a flat URL structure to make it most convenient for the user to write it in their browser. The disadvantage of this option is the data structure. It must be designed that no URL path directs to multiple resources.

Examples:
| Path           | Resource-Type |
|----------------|---------------|
| `/macho-brace` | Item          |
| `/machop`      | Pokemon       |

### Option 2: Descriptive URL Structure
The advantage of descriptive URLs is that a user can read the basic information about the resource and is also the best practice. But in our use-case the big disandvatage is the length that makes it quite hard for a user to type it in the browser.

Examples:
| Path                | Resource-Type |
|---------------------|---------------|
| `/item/macho-brace` | Item          |
| `/pokemon/machop`   | Pokemon       |

## Decision Outcome
The team members involved in this decision have decided to implement option 1. The advantage of the usability and convinience for the users of PokeOne is far greater than the disandvantages. Primarily the strucutre of the data needs more effort. But this effort is reasonable if we want to provide an easy solution to the users.

### Decision Matrix
| Criteria         | Weighting | Option 1 | Option 2 |
|------------------|-----------|----------|----------|
| URL Shortness    | 60%       | 10       | 5        |
| URL Readability  | 20%       | 4        | 9        |
| Data Structuring | 20%       | 5        | 9        |
| **Score**        | **100%**  | **7.8**  | **6.6**  |

</details>

# Use JSON file based Backend 
<details>
<summary>Show</summary>

* Status: accepted
* Date: 2022-03-24
* Deciders: Jason Egger, Sven Frei, Nadja Schedler, Yvo Spielmann, Severin Zahler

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
| **Score**      | **100%**  | **8.9**  | **7.9**  |

</details>

# Number of deployment environments
<details>
<summary>Show</summary>

* Status: accepted
* Date: 2022-04-22
* Deciders: Rafael Bischofberger, Jason Egger, Thomas Marcandella, Rjano Ryser, Severin Zahler

## Context and Problem Statement

The decision needed to be made, which and how many deployment environments there should be. In regard of the application's future development and resource efficiency.

## Considered Options
### Option 1: Two environments: Dev and Prod
The setup of a two environments application is more cost effective for the hosting aspect. The Dev environment can be used to deploy a more or less finished version of the application to perform user testings. Afterwards it can be deployed to prod when all test are successful.

### Option 2: Three environments: Dev, Stage and Prod
The setup with three environments is certainly more resource intensive but gives the developers more freedom in the DevOps process. The Dev environment can be used for deploying a less mature version to test it in an actual environment rather than testing everything local. A stable version for user tests can than be deployed to the Stage environment. Eventually the version on the Stage environment can be deployed to Prod with the same criterias mentioned in Option 1.

## Decision Outcome
The involved deciders have chosen the second option with three environments (Dev, Stage, Prod). That way, dev can be used flexibly by the developers to try out things, while a stable Staging environment is available to allow testers to test the application on a more fixed version. The chosen webserver can easily host all three environments and the additional environment will not cause a lot of traffic that would influence the performance of the productive version.

### Decision Matrix
| Criteria               | Weighting | Option 1 | Option 2 |
|------------------------|-----------|----------|----------|
| Resource Efficiency    | 20%       | 10       | 7        |
| Flexibility            | 60%       | 6        | 10       |
| Effort To Setup        | 20%       | 8        | 6        |
| **Score**              | **100%**  | **7.4**  | **8.6**  |

</details>

# Template
<details>
<summary>Show</summary>

# {short title of solved problem and solution}

* Status: {proposed | rejected | accepted | deprecated | … | superseded by [ADR-0005](0005-example.md)} <!-- optional -->
* Date: {YYYY-MM-DD when the decision was last updated} <!-- optional -->
* Deciders: {list everyone involved in the decision} <!-- optional -->

Technical Story: {description | ticket/issue URL} <!-- optional -->

## Context and Problem Statement

{Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.}

## Decision Drivers <!-- optional -->

* {driver 1, e.g., a force, facing concern, …}
* {driver 2, e.g., a force, facing concern, …}
* … <!-- numbers of drivers can vary -->

## Considered Options

### Option 1: ...
Good and bad because {argument a}
### Option 2: ...
Good and bad because {argument b}
* … <!-- numbers of options can vary -->

## Decision Outcome

Chosen option: "{option 1}", because {justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force {force} | … | comes out best (see below)}.

## Pros and Cons of the Options <!-- optional -->

## Links <!-- optional -->

* {Link type} {Link to ADR} <!-- example: Refined by [ADR-0005](0005-example.md) -->
* … <!-- numbers of links can vary -->
</details>