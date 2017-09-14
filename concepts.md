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

* containers

* data consistency
   * transactional (normalized, centralized)
   * eventual (distributed)