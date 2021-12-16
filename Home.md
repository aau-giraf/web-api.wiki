The weekplanner is an application to create and maintain a week schedule of a citizen. This schedule shows a plan of the activities due for the day/week of a citizen and is essentially an important tool. It is a digitisation of an already existing week plan that the guardians maintain on a pin-up board at the institutions. The weekplanner repository contains the Flutter Weekplanner application that is used to compile to both iOS and Android devices.

The weekplanner repository is the frontend part of the project, which connects with the api-client and the web-api repository. 

Inorder to further your knowledge about the repository and how to use it when developing, please feel free to read the following information.

# Repository usage
- [Setting up local development](https://github.com/aau-giraf/web-api/wiki/Local-development)
- [Release procedure](https://github.com/aau-giraf/web-api/wiki/Release)

## Guidelines for repository
The repository consists of two projects:
- GirafRest *- The part with the API and its endpoints*
- GirafRest.Test *- The part containing the unit and integration tests*

### GirafRest
The current architecture used in the project is the repository pattern with EF Core, where the generel structure is shown on the image below:

As seen on the image, the project is divided into:
- A controller layer \
    *The layer handeling the requests and responses for the client* \
    The layer contains one controller for each of the different models that the project contains, where each controller can contain multiple endpoints. Each controller is mandated with an [Authorize]-tag, which signifies that inorder to gain access to the endpoints, the user must be authorized and authenticated by the application.
- A data access layer \
    *The layer querying the data from the database* \
    This layer is comprised of the repositories and there belonging interfaces (located in the Interfaces/IRepositories folder). Where each repository contains queries regarding one model, and it is named \<model-name\>Repository.cs (Here model-name will be the specific model used in the repository).
- A model layer \
    *The layer containing the entities for the tables* \
    In the model layer we have all of the entities, which are divided into tables and *join*-tables (located in the Many-to-many folder). The *join*-tables describes a many-to-many relation between two tables, and therefore it only contains two foreignkeys, which together make up the primary key for the *join*-table. 
    > For more information about *join*-tables and there relation to normal tables please see [many-to-many in EF Core](https://www.learnentityframeworkcore.com/configuration/many-to-many-relationship-configuration)
- A DBContext \
    *The file specifying the tables in the database and their relations*

> If you wish to get a more generel overview of the pattern please see the following [Repository pattern](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-implementation-entity-framework-core)

> For more information about how to use the files see [EF Core DBContext](https://www.learnentityframeworkcore.com/)

Inorder to protect the API and data in generel from being exploited a JWT token is used to authenticate and authorize a user, where a rolemanagement system is used to give access to the different endpoints in the controllers.

> You can find more information about the authentication and authorization system [here](https://github.com/aau-giraf/web-api/wiki/Authentication-and-authorization)

### GirafRest.Test
This part of the project contains the tests for the API, which are divided into unit and integration tests, which are both written in C# using the XUnit Framework for setting up the tests.

# Pull-requests
For this repository pull-requests are created whenever a feature needs to be merged with the develop-branch. For each pull-request you will need two people from your semester to approve your code. 
> These reviewers will be added automatically if you followed this [Github setup guide](https://github.com/aau-giraf/.github/blob/main/wiki/about/github.md)

*If you wanna learn more general information about pull-requests and issues please see the following guide: [Github setup guide](https://github.com/aau-giraf/.github/blob/main/wiki/about/github.md)*

## Creation
When creating a pull-request it will by default use the PR-template in the .github repository. Inorder to make it easier for the reviewers to see what you created, please fill out the template.
> For ease please link the concerned issue in the "fixes"-mark in the template

*If you wish to edit the default template it can be found here: [PR template](https://github.com/aau-giraf/.github/tree/main/.github)*

## Review
When reviewing a pull-request please copy the following review-template into a comment in the pull-request, and use it as a guideline to whether or not you should approve a given pull-request.

### PR review template
```
## Code
### Code Design

- [ ] The code is in the right place? (Both in terms of folder structure and class structure)
- [ ] The code is not over-engineered. Examples of over-engineering: Implemented behavior for future problems     
- [ ] This code could not, to the best of my knowledge, have reused existing code
- [ ] The code does not introduce functionality that is unnecessary for solving the problem

### Code Readability

- [ ] Names are meaningful and self-documenting
- [ ] It is understandable, by reading the code, what it does
- [ ] The code is simple and readable. i.e. it contains no \"hack\", or obscure solution   

### Code Maintainability
- [ ] Has all the added code been properly commented

**Only check one of the items below:**
- [ ] The functionality does **not** need to be covered by tests
- [ ] The functionality needs to be covered by tests

**Only check these if the functionality needs to be covered by tests:**
- [ ] All functionality is covered by tests
- [ ] The tests has sensible names
- [ ] By reading the tests you know what they cover
- [ ] The tests cover sensible cases. Both happy paths and exception paths
- [ ] The tests cover the full functionality. i.e., The tests fails if some of the requested functionality is missing

## Functionality

For this part, run the web-api locally, and check the following:
- [ ] The web-api runs without issues
- [ ] The functionality that the code claims to implement, are actually implemented
- [ ] The unit tests runs successfully
- [ ] The integration tests runs successfully
```