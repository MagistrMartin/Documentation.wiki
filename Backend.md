# Architecture

The backend is based on microservices architecture. The API consists of several standalone programs (services) that serve a specific purpose. Every service is a standalone program with its database and can communicate with other services via REST requests. All the services register themselves to the discovery server with a unique name and address. The discovery server stores all the services and their addresses and automatically checks if they are running. All the services are hidden behind a common gateway used to communicate with the internet (front-end). The request from the internet is in the form `https://<gatewayAddress>/<serviceName>/<restOfPath>?<args>`. The gateway uses the serviceName and asks the discovery server for the service address. The request is then forwarded to the particular service (without the service name in the URL), and the response is forwarded back to the requestor.

![Backend architecture scheme](https://raw.githubusercontent.com/MagistrMartin/Documentation/29711b3761b03ca63ee1a3dddd93172e21bca20d/GATEWAY.png)

# Services

The API documentation containing the list of all services and all endpoints is available under the following link:

[https://api.magistrmartin.cz/swagger-ui.html](https://api.magistrmartin.cz/swagger-ui.html)

## Catalog service

This service is responsible for managing all products and categories, prices and discounts, and integration with third-party applications that work with product information, such as Pharmos, Pharmdata, Lekis and Heureka.

## Orders service

This service is responsible for managing all kinds of orders and physical shops' infrastructure. This service also integrates third-party applications that work with orders, like GoPay, Packeta, and Lekis.

## Images service

This service is responsible for storing and loading all kinds of files. It also contains functions for resizing and adjusting of images.

## Structure service

This service manages some parts of the eshop website, like static pages, header and footer content, etc.

## Statistics service

This service is responsible for storing and processing all data used for statistics and analysis, like sales history and sales prediction.

## Notification service

This service sends emails using a company SMTP server.

## Profiles service

This service manages the profiles of registered users.

# Authentication and user management

User registration and login are done using a third-party service [Auth0](https://auth0.com/). Additional profile information is stored and managed using the profile service and paired via the userId provided by Auth0 for each user. 

# Technologies

All the backend services, the discovery server, and the gateway are written in Java using [Spring framework](https://spring.io/) with [JPA](https://spring.io/projects/spring-data-jpa) to work with the database. 

# How to run