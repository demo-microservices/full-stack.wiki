* Docker
   * Docker Compose
      * [documentation](https://docs.docker.com/compose/compose-file/)
      * is a tool for defining and running multi-container Docker applications
      * define the services that together make up the application in docker-compose.yml (isolated aggregation of containers execution)
      * [docker-compose](https://docs.docker.com/compose/install/)
      * add Dockerfile for each part of system so each may run independantly, also add docker-compose.yml to link the parts
      * [When you define your app with Compose in development, you can use this definition to run your application in different environments such as CI, staging, and production.](https://docs.docker.com/v1.11/compose/production/)
   * [Docker Swarm](https://docs.docker.com/v1.11/swarm/overview/)
      * Turns a pool of Docker hosts into a single virtual Docker host
* Connections to apps running in Docker
   * Mongodb
      ```
Everywhere it's written that you have to bind them like this

bindIp : 127.0.0.1,192.168.0.50
but it doesn't work.

how it works, in the version 3.2.0 is

bindIp : [127.0.0.1,192.168.0.50]
so try to add your ips inside the [ ]

example :

# network interfaces
net:
      port: 27017
      bindIp : [127.0.0.1,0.0.0.0]
However 0.0.0.0 opens up. While this is ok for TESTING, for production you should know the security implications of this setting!
      ```