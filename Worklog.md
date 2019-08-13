2019-08-13
* Finished and closed
  * https://github.com/mihh-don/suitcase/issues/7
  * https://github.com/mihh-don/suitcase/issues/6

2019-08-03 -> 2019-08-04
* Reinstalled all Windows applications and upgraded some of the tools to the newest versions
* Added unit tests for Rest endpoints implementations
* Working on https://github.com/mihh-don/suitcase/issues/7

2019-07-23 -> 2019-07-26
* Working on https://github.com/mihh-don/suitcase/issues/7

2019-07-19 -> 2019-07-20
* Working on https://github.com/mihh-don/suitcase/issues/6

2019-07-14
* Project restructuring

2019-07-13
* Finishing ER diagram
* Adapting Security layer to current implementation
* Added new tickets for DTOs and REST interface development
  * https://github.com/mihh-don/suitcase/issues/6
  * https://github.com/mihh-don/suitcase/issues/7

2019-04-01
* Refining Suitcase Domain model requirements

2019-03-04
* Described Baggage Policies for the domain model within https://github.com/mihh-don/suitcase/issues/5

2019-02-20
* Described Baggage Items for the domain model within https://github.com/mihh-don/suitcase/issues/5

2019-02-12
* Created project To-Do ticket describing the Suitcase domain model for the ER diagram
* https://github.com/mihh-don/suitcase/issues/5

2019-01-13
* Added logback-test.xml and application.properties to test folder

2018-12-11
* Configuring Logback to log into a container internal file and into the MySQL database

2018-12-09
* Running the application in a Docker container and linking it to the mysql container
* Enabling debugging inside the container by exposing debug port 9009
  * docker run --name suitcase -p 8080:8080 -p 9909:9009 --link mysql -d mihhdon/suitcase
* Configuring pom.xml to run JUnit tests only in 'package' phase
* Creating Suitcase project on GitHub with a Basic Kanban board
* Configuring Logback

2018-12-07
* Creating Dockerfile and configuring pom.xml to build a docker image from the suitcase jar
* https://spring.io/guides/gs/spring-boot-docker/

2018-12-06 (and previous days)
* Self-learning about Docker and MySQL configuration
* Starting MySQL 8 in a Docker container
  * Creating users
  * Connecting to MySQL Docker instance through MySQL Workbench 8.0 CE
* Upgraded IntelliJ IDEA to version 3.1
* Configuring the mysql connector in the suitcase project
* Created sample User CRUDRepository and Rest interface, according to the [SpringBoot tutorial](https://spring.io/guides/gs/accessing-data-mysql/)

2018-11-27
* Upgraded IntelliJ IDEA to version 2.7
* Installed MySQL 8 with required dependencies (Visual Studio 17, Python 3.7)
  * Initial configuration
* Installed Docker Desktop 2 for Windows
  * Docker Engine 18.09

2018-11-25
* Createad initial project configuration in IntelliJ IDEA

2018-11-24 
* Created repository
* Configured Git
* Added Readme 
* Created Wiki