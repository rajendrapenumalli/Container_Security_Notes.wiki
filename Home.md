### Docker Security Scan Open Source Tools
* The Anchor engine is an open source project that inspects, analyzes, and certifies Docker images
* It can scan both OS level and non OS level vulnerability

### Continuous Container Security Process;
* Build 
* Test Application
* Build the container
* Test the container for vulnerabilities
* Check the vulnerabilities against allowed (whitelisted)ones, if everything is allowed pass, otherwise fail


### Top Three Tools:
* anchore-cli
* Clair
* OpenSCAP


#### Commands:
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar image add openjdk:8-jre-alpine
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar image vuln openjdk:8-jre-alpine [os |non-os| all]
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar evaluate check openjdk:8-jre-alpine

### Continuous Container Security
#### Automating Security
* Automation should be applied where ever possible to ensure security tests are performed. 
* Security configurations can be automatically created and updated even as applications and deployment policies are constantly changed. 
* Security automation examples for containers include:

1. Code analysis for application security flaws
1. Image scanning for known vulnerabilities (e.g. CVEs) in applications and libraries
1. Image signing, tagging, and access controls
1. Docker Bench security testing for images, Docker daemon, hosts, and containers
1. Orchestration policies requiring deployment of monitoring and security containers
1. Host and kernel security settings when deploying new nodes
1. Security policy enforcement adapting as containers scale up, down and across
1. Logging, packet capturing, and integration with SIEM systems

### Required Features to use tools in Continuous Security Automation;
1. Working in Headless mode
2. Support integration through REST APIs


### References:
*** Important**  https://anchore.com/container-security-cicd-pipeline-open-source/
* https://opensource.com/article/18/8/tools-container-security
* https://neuvector.com/container-security/continuous-container-security/
### Tools
* https://github.com/quay/clair