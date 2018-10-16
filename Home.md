# SpringBootApp

We are going to build a simple Spring Boot [microservice](https://smartbear.com/learn/api-design/what-are-microservices/) that takes in HTTP requests (via REST) and persists them to persistent storage. 

Microservices have many benefits for Agile and DevOps teams - Netflix, eBay, Amazon, Twitter, PayPal, and other tech stars have all evolved from monolithic to microservices architecture.

Please read up on microservices [here](https://smartbear.com/learn/api-design/what-are-microservices/)

![microservices_architecture_block_diagram](https://smartbear.com/getattachment/Learn/API-Design/What-Is-Microservices-Architecture/Screen-Shot-2018-06-05-at-9-33-26-PM.png)

This is a classic microservice and we will cover a lot of ground:

* SOLID principles

* [Inversion of Control](https://en.wikipedia.org/wiki/Inversion_of_control)/[Event driven](https://en.wikipedia.org/wiki/Event-driven_programming)

* [Composition](https://en.wikipedia.org/wiki/Composition_over_inheritance) [vs](https://www.javaworld.com/article/2076814/core-java/inheritance-versus-composition--which-one-should-you-choose-.html) [Inheritence](https://www.thoughtworks.com/insights/blog/composition-vs-inheritance-how-choose)

* DAO implementation (JPA/JDBC/take your pick!)

* Transactions

* Idempotency and REST

* Controller/Service/Repo layers

* Unit tests

I say to use Spring Boot to do this because it abstracts a lot of the implementation away and allows you to focus on coming up to speed with enterprise design patterns and architecture.

This tutorial is from: https://spring.io/guides/gs/spring-boot/

Look also: https://spring.io/guides/gs/rest-service/

