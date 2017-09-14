* micro-services
   * mindset: product, not project
   *  the microservice architectural style includes:
      * business capability grouping
         * cross-functional team (dba,code,ux,deploy,monitor prod)        
      * data sovereignty within a business capability
         * data-consistency: eventual
      * automated delivery pipeline
         * centralized code repository
         * automated integration testing, unit-test:fast
         * automated build, packaging, registration
      * communications
         * request-response, messaging (pub-sub) vs in process class/method calls
      * system failures
         * plan for, code for system failures (microservice dependencies)
            * circuit-breaker, retry
            * chaos monkey

* continuous-integration
   * developers push code into common repo, test & build, in order to synchronize their changes with that of other developers.

* continuous-delivery
   * shortens the feedback loop
   * the ability to deliver any code build to any zone on demand through the use of automated processes

* delivery-pipeline (source code checkin to solution release)
   * automated manifestation of the process for getting software from version control to end users
   * models the process of team/individual collaboration, execution of automated processes, through to release management.  Often it is accompanied by visibility via dashboard

* devops
   * primary characteristic of DevOps culture is increased collaboration between the roles of development and operations
   * attitude of shared responsibility, fostered by cultural shifts, within teams and at an organizational level
      * organizational culture
         * no silos between development and operations, handovers & signoffs discourage shared responsibility and contributes to blame.  Blurs or eliminates distinction between developer and operations
         * autonomous teams
            * developers and operations staff need to be able to make decisions and apply changes without convoluted decision making processes.
      * team culture
         * shared responsibility: build quality in, automation, feedback
   * build quality into the development process
      * continuous delivery
      * self-testing-code (comprehensive automated tests against functional code)

* containers
   * wrap up an application into its own isolated box
      * no knowledge of any other applications or processes
      * 

* data consistency
   * transactional (normalized, centralized)
   * eventual (distributed)

* dependency chain
   * timely feedback depends upon reliably deployable product
   * reliably deployable product depends upon continuous delivery
   * continuous delivery depends upon continuous integration
   * continuous integration depends upon functional unit testing
   * functional unit testing depends upon functional requirements