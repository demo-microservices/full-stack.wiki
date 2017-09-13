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
      * [troubleshooting connections](https://stackoverflow.com/questions/17588876/mongodb-conf-bind-ip-127-0-0-1-does-not-work-but-0-0-0-0-works)
