# Hibernate Project Module 4
Final project for the 4 JRU module.\
Project of topic: **SQL**, **JDBC**, and **Hibernate**
#### Task: Move all frequently accessed data to Redis.
#### Completed subtasks:
- Configured Docker
- Launched MySQL server as a Docker container.
- Deployed [dump](https://javarush.com/downloads/ide/javarush/dump-hibernate-final.sql).
- Added maven dependencies:
    - `com.mysql:mysql-connector-j:8.3.0`
    - `org.hibernate.orm:hibernate-core:6.5.3.Final`
    - `jakarta.annotation:jakarta.annotation-api:2.1.1`
    - `io.lettuce:lettuce-core:6.3.2.RELEASE`
    - `com.fasterxml.jackson.core:jackson-databind:2.17.2`
    - `p6spy:p6spy:3.9.1`
    - `org.projectlombok:lombok:1.18.34`
- Created a domain layer:
    - `Country`
    - `City`
    - `CountryLanguage`
- Created method to retrieve all data from MySQL: `List<Country> getAll()`.
- A data transformation method was created (for frequently accessed data to Redis): `List<CityCountry> transformData(List<City> cities)`.
- A Redis server was launched as a Docker container.
- Data was written to Redis.
- Created method for retrieving data from Redis.
- Created method for retrieving data from MySQL.
- Compared time of retrieving the same data from MySQL and from Redis.
>Result:\
>**Redis**: 55 ms\
>**MySQL**: 95 ms