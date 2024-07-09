# Architecture

The backend is based on microservices architecture. The API consists of several standalone programs (services) that serve a specific purpose. Every service is a standalone program with its database and can communicate with other services via REST requests. All the services register themselves to the discovery server with a unique name and address. The discovery server stores all the services and their addresses and automatically checks if they are running. All the services are hidden behind a common gateway used to communicate with the internet (front-end). The request from the internet is in the form `https://<gatewayAddress>/<serviceName>/<restOfPath>?<args>`. The gateway uses the serviceName and asks the discovery server for the service address. The request is then forwarded to the particular service (without the service name in the URL), and the response is forwarded back to the requestor.



# Services

# Technologies

# How to run