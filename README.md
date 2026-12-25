# API Tests — Restful Booker (Newman + Jenkins + Docker)

Automated REST API tests for the public [Restful Booker](https://restful-booker.herokuapp.com) service. The Postman collection is run with Newman inside a Jenkins pipeline that works in a Docker container. A build is marked SUCCESS when all assertions pass and FAILURE when any of them fails.

## What is tested
The collection covers the booking lifecycle: authentication, create, get, update and delete a booking, plus a check that a deleted booking returns 404. Two negative cases are included: a non-existent booking ID (404) and an update with a wrong token (403). In total: 9 requests and 18 assertions.

## Repository contents
- `collection.json` — Postman collection with requests and test scripts
- `environment.json` — Postman environment (`baseUrl` and variables filled in during the run)
- `Jenkinsfile` — pipeline definition: Checkout, Check Newman, Run API Tests
- `README.md` — this file

## Tools
- Postman — building the collection and assertions
- Newman — command-line runner for Postman collections
- Jenkins — CI server that runs the pipeline
- Docker — runs the Jenkins container
- Git / GitHub — version control and the source for the Jenkins checkout

## Run locally
Requires Node.js. Install Newman and run the collection from the repository folder:

```
npm install -g newman
newman run collection.json -e environment.json
```

Expected result: 0 failed assertions.

## Run in Jenkins
1. Start Jenkins in Docker:
   ```
   docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
   ```
2. Install Node.js and Newman inside the container:
   ```
   docker exec -u root -it jenkins bash -c "apt-get update && apt-get install -y nodejs npm && npm install -g newman"
   ```
3. Open `http://localhost:8080` and finish the initial Jenkins setup.
4. Create a Pipeline job (for example `API_Tests`) with "Pipeline script from SCM", this repository, branch `*/main` and script path `Jenkinsfile`.
5. Click "Build Now" and open Console Output to see the result.