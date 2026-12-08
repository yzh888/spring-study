# Spring Study

My notes and exercises for learning the core Spring Framework (Spring 5, without Spring Boot), as a multi-module Maven project. Each module covers one topic, usually in two versions: XML configuration and annotation / Java configuration.

| Module | Topic |
|---|---|
| [`ioc`](ioc) | IoC container and dependency injection: beans defined in `beans.xml` and with `@Configuration` (`AppConfig`), property and reference injection ([notes](ioc/README.md)) |
| [`aop`](aop) | Notes on before, after and around advice in XML and annotation style, and where AOP is used (logging, transactions, unified exception handling) ([notes](aop/README.md)) |
| [`orm`](orm) | Spring JDBC with XML (`applicationContext.xml`) and Java config (`JDbcConfig`): forum and post DAOs; the notes also outline the MyBatis and Spring Data JPA equivalents ([notes](orm/README.md)) |
| [`web`](web) | Spring MVC with XML config (`springMVC-servlet.xml`, `web.xml`): a forum REST API with list, detail and keyword search (`/forum/list`, `/forum/single/{id}`, `/forum/keyword`) |
| [`web-annotation`](web-annotation) | Spring MVC with Java config only (`WebApplicationConfig`, `WebMvcConfig`, no `web.xml`), Thymeleaf home page, Druid data source, and a Jsoup / HttpClient crawler that loads topics into MySQL |

## Tech Stack

Spring 5 (Context, AOP, JDBC, Web MVC), MySQL, Druid, Thymeleaf, Jackson, Fastjson, Jsoup, HttpClient, Logback, Lombok, JUnit 4

## Running

- `ioc`, `orm`: run the `App` / test classes from the IDE, or `mvn test` in the module.
- `web`, `web-annotation`: set the MySQL connection in `src/main/resources/db.properties`, build the WAR with `mvn package` and deploy it to Tomcat.
