### Docker Security Scan Open Source Tools
* The Anchor engine is an open source project that inspects, analyzes, and certifies Docker images
* It can scan both OS level and non OS level vulnerability

### Top Three Tools:
* anchore-cli
* Clair
* OpenSCAP


#### Commands:
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar image add openjdk:8-jre-alpine
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar image vuln openjdk:8-jre-alpine [os |non-os| all]
* docker-compose exec anchore-engine anchore-cli --u admin --p foobar evaluate check openjdk:8-jre-alpine


References:
* https://opensource.com/article/18/8/tools-container-security