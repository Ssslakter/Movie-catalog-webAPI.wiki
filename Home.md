## Overview
This project is a Backend for a client-server movie catalog application. The frontend part can be found in a separate repository. The project was executed as part of the core Web development program at HITS.

You can view general information about the project on [this page](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Info#about-the-project).
## VCS
**The following VCS technologies were employed in the development of the server side:**

* Adding descriptions of the work done in commits
* Unified naming of branches with task names (Tasks)
* Usage of Feature Branch Workflow

The original repository is located on [GitLab](https://git.hits.tsu.ru/ChauninSlava-Projects/webNET-Hits-backend-aspnet-project-1) _(most likely, many will not have access to it, hence I've duplicated everything in this Github repository)_
## Details
* [Working with tokens](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Working-with-tokens)
* [Exceptions](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Exceptions)
* [Data models](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Data-models)
* Using Database
  * [About Code first](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Code-first)
  * [ER diagram of the domain](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/ER-diagram)
  * [Class diagram provided in the specification](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Class-diagram)

## A bit about CI/CD
This backend was also used for a laboratory work on CI/CD.
1. The application first undergoes a build stage.
2. Then it passes some basic tests, such as database connection checks and correct operation of services.
3. Next is the final assembly for deployment.
4. Actual deployment to the server, in my case, the deployment was done on a local machine with one open port.

It's also worth mentioning that the first 3 stages take place in [Docker](https://docs.docker.com/) containers.

 More details can be found on [this page](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/CI-CD).

## Technology Stack
* This WEB API application is written in [ASP.NET Core 6.0](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio) 
* Data is stored using the DBMS [Postgresql 15.0](https://www.postgresql.org/)
* [Entity Framework Core 2.0](https://www.entityframeworktutorial.net/efcore/entity-framework-core.aspx) with a Code First approach is used for data interpretation between the DB and the application.
* The application uses [MVC (Model View Controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) architecture.
* Authorization is implemented using [JWT](https://metanit.com/sharp/aspnet5/23.7.php) mechanism.
* Storage of invalid tokens is implemented in [Redis](https://redis.io/).
* Development was carried out using [Microsoft Visual Studio 2022](https://visualstudio.microsoft.com/en/vs/).
