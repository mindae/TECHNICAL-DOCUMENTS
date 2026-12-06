# WebLogic 12c — local setup and deployment

[Master index](../README.md)

## Verified environment

WebLogic 12.2.1.4.0 developer image, Oracle Java 8u451 inside AMD64 emulated container on Mac M3. Host Azul Java 8u514 ARM64 and Java 25 coexist; Docker Desktop 4.91.0 / engine 29.8.0 observed. Maven 3.9.12. Single AdminServer, development mode, base_domain, myrealm. Historical image deliberately isolated, not production hardening guidance.

## Native attempt and Docker solution

`brew install --cask zulu@8`; `export JAVA_HOME=$(/usr/libexec/java_home -v 1.8); export PATH="$JAVA_HOME/bin:$PATH"`; `mvn -version`. Use `-v 25` for other terminal. Oracle quick installer `fmw_12.2.1.4.0_wls_quick.jar` failed inventory pointer NPE. Local oraInst.loc with `inventory_loc` and `inst_group=staff`, `-invPtrLoc` progressed but failed "The OpenJDK JVM is not supported on this platform." Do not bypass or use sudo. Docker route chosen.

Oracle Container Registry: sign in, accept repository license terms, generate auth token, `docker login container-registry.oracle.com` (enter credentials interactively). Initial 401 resolved after authentication. Use developer image (console included). Registry text listed ARM64 but actual pulled dated tag was AMD64, confirmed by inspect; use emulation rather than claiming native support. Licensing subject to Oracle terms.

```bash
export WLS_IMAGE=container-registry.oracle.com/middleware/weblogic:12.2.1.4-dev-ol8-250424
docker pull --platform linux/amd64 "$WLS_IMAGE"
docker image inspect "$WLS_IMAGE" --format '{{.Os}}/{{.Architecture}}'
docker run --rm --platform linux/amd64 --pull never --entrypoint /bin/sh "$WLS_IMAGE" -c 'uname -m; java -version'
```

Actual x86_64 and Oracle Java 8u451; host JDK independent. Image ~1.83 GB in observed local environment. Ports checked with lsof 7001/9002.

```bash
mkdir -p "$HOME/weblogic-local/properties"
chmod 700 "$HOME/weblogic-local/properties"
touch "$HOME/weblogic-local/properties/domain.properties"
chmod 600 "$HOME/weblogic-local/properties/domain.properties"
vi "$HOME/weblogic-local/properties/domain.properties"
```

File contains username=weblogic and password=YOUR_PRIVATE_PASSWORD (replace placeholder with strong unique 16+ character alphanumeric password including digits; do not commit/share). Keep outside repository. Original password rejected with 60455 (min 8 and number or special character); correction resolved it. Credential file remains a sensitive plaintext lab input; secure it and do not publish. Consult image documentation before removing it because startup script may require it.

```bash
docker run -d --name weblogic-lab --platform linux/amd64 --pull never \
  -p 127.0.0.1:7001:7001 -p 127.0.0.1:9002:9002 \
  -v "$HOME/weblogic-local/properties:/u01/oracle/properties:ro" "$WLS_IMAGE"
docker ps -a --filter name=weblogic-lab
docker logs --tail 150 weblogic-lab
docker inspect weblogic-lab --format 'ExitCode={{.State.ExitCode}}, OOMKilled={{.State.OOMKilled}}, Error={{.State.Error}}'
```

First run Exited(1), OOMKilled=false. WLST (WebLogic Scripting Tool) password rejection prevented domain generation, missing setDomainEnv/startWebLogic/logs downstream. Correct file, `docker start weblogic-lab`, `docker logs --since 1m -f weblogic-lab`. Observed `BEA-000360 The server started in RUNNING mode` and `BEA-000365 Server state changed to RUNNING`. Ctrl+C exits log follow, not server.

## Console and domain

https://localhost:9002/console — demo certificate warning expected for isolated local lab only; never disable TLS validation globally. 7001 HTTP/T3 published; 9002 HTTPS/admin published; 7002 secure application channel listens inside container but not published. T3/T3S WebLogic protocol, IIOP inter-ORB, JMX management, LDAP directory. Domain Structure → Environment/Servers → AdminServer configuration/monitoring; Deployments install/update/start/stop/delete; Services Data Sources/JMS; Security Realms myrealm; Diagnostics logs. DD Only uses deployment descriptor roles/policies; other models allow console roles/policies; not automatic authorization. Staging defaults adequate single server.

```bash
docker exec -it weblogic-lab /bin/bash
cd /u01/oracle/user_projects/domains/base_domain
ls -l
grep -nE 'listen-port|administration-port|production-mode|AdminServer' config/config.xml
tail -30 servers/AdminServer/logs/AdminServer.log
exit
```

ORACLE_HOME /u01/oracle; WL_HOME /u01/oracle/wlserver; DOMAIN_HOME /u01/oracle/user_projects/domains/base_domain. config/config.xml main config; bin/setDomainEnv.sh JVM environment; startWebLogic.sh startup; security/DemoIdentity.jks; server security/boot.properties (do not print); logs/AdminServer.log; autodeploy for development. Don't edit server files unnecessarily.

## Deploy existing WAR

Use Servlet API 3.1.0 provided and web.xml 3.1, Java release 8 (Tomcat 9 supports this). Build existing legacy-banking-app, then:

```bash
mvn clean package
docker exec weblogic-lab mkdir -p /tmp/deployments
docker cp target/legacy-banking.war weblogic-lab:/tmp/deployments/legacy-banking.war
```

Console Deployments → Install → path /tmp/deployments → select WAR → application → AdminServer → defaults (DD Only, staging defaults) → Finish → activate if needed. Prepared → Start / servicing all requests. Active/OK desired. Update for existing WAR after copying revised artifact. Check logs, status and business response.

```bash
curl -i http://localhost:7001/legacy-banking/welcome
curl -i 'http://localhost:7001/legacy-banking/customer?id=1001'
```

Actual HTTP 200 on both, Alice on customer page, security headers nosniff/DENY/no-referrer, HttpOnly cookie path / (Tomcat path /legacy-banking). ECID Execution Context Identifier, RID Relationship Identifier, DMS Dynamic Monitoring Service. Cookie path difference is investigation clue, not security isolation guarantee. Secure absent over local HTTP; demo cert, development mode, credentials and network protocols are investigation areas, not confirmed vulnerabilities.

```bash
docker stop weblogic-lab
# Resume later:
docker start weblogic-lab
docker logs --tail 30 -f weblogic-lab
```

Do not docker rm: domain and deployments stored in container writable layer, not separately persisted. No production cluster or database configuration attempted.

## Revision (questions reconstructed from earlier quizzes)

1. Does container creation prove WebLogic running? No: verify RUNNING.
2. Domain creation tool? WLST.
3. Secure administration port? 9002, not 7001.
4. Main domain config? config/config.xml.
5. WAR deployment area? Deployments.
6. Why provided Servlet API? Container supplies it.
7. Does Active/OK prove business logic? No: test actual requests.
8. CWE-295? Improper certificate validation; CWE-79 XSS.
9. What does ECID help with? Diagnostic correlation.
10. Password error vs missing startup files? Root cause vs downstream symptoms.

[Oracle WebLogic documentation](https://docs.oracle.com/en/middleware/fusion-middleware/weblogic-server/12.2.1.4/) | [Oracle Container Registry](https://container-registry.oracle.com/)
