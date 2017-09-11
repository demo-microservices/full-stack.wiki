* Local Zone
   1. [developer] writes code, tests, executes code in Docker CE
* Development Zone
   1. [developer] tested code is pushed to common branch
   2. [developer] push triggers CI system build. On success, [CI System] pushes new container image to Container Registry
   3. Notification via (webhook) triggers [CD System] deployment to shared Development Zone
   4. [developer] performs functional tests on Development Zone. On success, marks image as [ready for promotion] 


* Link hub.docker with github repository
     https://cloud.docker.com/swarm/demomicroservices/dashboard/onboarding/continuous-integration
