# Java Web Services — XML, WSDL, SOAP and JAX-WS

A practical, contract-first reference for developers working with legacy and modern Java SOAP integrations. The examples use a fictional banking balance enquiry and run locally. This document covers the standalone Java foundation; Spring Web Services is a subsequent topic.

## 1. Technology overview

| Technology | Responsibility |
|---|---|
| HTTP | Transport: methods, headers, status codes and bodies |
| XML | Structured message representation |
| XML namespace | Qualifies element and attribute names |
| XSD | Defines XML structure, types and constraints |
| WSDL 1.1 | Describes service operations, messages, bindings and addresses |
| SOAP 1.1 | XML messaging protocol |
| Jakarta XML Web Services (JAX-WS) | Standard Java SOAP API |
| Eclipse Metro | JAX-WS implementation |
| Jakarta XML Binding (JAXB) | XML/Java object mapping |
| SAAJ | SOAP message manipulation API |
| wsimport | Generates Java artifacts from WSDL |
| SoapUI | GUI testing of SOAP services |

REST is an architectural style; SOAP is a messaging protocol. REST APIs often use JSON and HTTP resource-oriented methods; SOAP 1.1 over HTTP commonly uses POST with an XML envelope. Neither XML nor JSON alone defines an architectural style.

## 2. XML fundamentals

```xml
<bank:getAccountBalanceRequest xmlns:bank="http://example.com/banking">
    <bank:accountNumber>000101</bank:accountNumber>
</bank:getAccountBalanceRequest>
```

- Well-formed XML obeys XML syntax (one root, correctly nested and matching tags, quoted attributes).
- Schema-valid XML additionally satisfies a particular XSD.
- A qualified XML name is identified by its namespace URI and local name, not its prefix. `bank:accountNumber` and `b:accountNumber` are equivalent when their prefixes resolve to the same URI.
- A default namespace applies to unprefixed element names in its scope, but not to unprefixed attributes.
- A namespace URI identifies a vocabulary; it need not be a reachable URL. `schemaLocation` identifies where schema content can be obtained.
- Java package names and XML namespace names are independent.

CLI checks using `xmllint` (libxml2):

```bash
xmllint --noout banking-request.xml
xmllint --noout --schema banking.xsd banking-request.xml
echo $?
```

`--noout` suppresses normal XML output; `--schema` enables XSD validation. Exit status zero means success; nonzero means failure. A schema must itself be successfully compiled before instance validation. Validate the banking payload against the banking XSD, not the entire SOAP envelope.

## 3. Define the schema — banking.xsd

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:bank="http://example.com/banking"
           targetNamespace="http://example.com/banking"
           elementFormDefault="qualified">
    <xs:element name="getAccountBalanceRequest">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="accountNumber">
                    <xs:simpleType>
                        <xs:restriction base="xs:string">
                            <xs:pattern value="[0-9]{6}"/>
                        </xs:restriction>
                    </xs:simpleType>
                </xs:element>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
    <xs:element name="getAccountBalanceResponse">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="balance" type="xs:decimal"/>
                <xs:element name="currency" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

`targetNamespace` assigns a namespace to schema components. `elementFormDefault="qualified"` qualifies locally declared elements. Global elements are direct children of `xs:schema`; local elements occur within type definitions. `xs:sequence` specifies child ordering. A simple type describes a value; a complex type describes structure and/or attributes. The anonymous simple type restricts the account identifier to six digits while preserving leading zeros via `xs:string`.

Valid payload: `000101`; invalid payloads: `ABC101`, `123`. All can appear in well-formed XML. A valid response payload is:

```xml
<bank:getAccountBalanceResponse xmlns:bank="http://example.com/banking">
    <bank:balance>5000.00</bank:balance>
    <bank:currency>INR</bank:currency>
</bank:getAccountBalanceResponse>
```

## 4. Define the service contract — banking.wsdl

```xml
<?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:xs="http://www.w3.org/2001/XMLSchema"
                  xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
                  xmlns:bank="http://example.com/banking"
                  targetNamespace="http://example.com/banking"
                  name="BankingService">
    <wsdl:types>
        <xs:schema>
            <xs:import namespace="http://example.com/banking"
                       schemaLocation="banking.xsd"/>
        </xs:schema>
    </wsdl:types>
    <wsdl:message name="BalanceRequestMessage">
        <wsdl:part name="parameters" element="bank:getAccountBalanceRequest"/>
    </wsdl:message>
    <wsdl:message name="BalanceResponseMessage">
        <wsdl:part name="parameters" element="bank:getAccountBalanceResponse"/>
    </wsdl:message>
    <wsdl:portType name="BankingPortType">
        <wsdl:operation name="getAccountBalance">
            <wsdl:input message="bank:BalanceRequestMessage"/>
            <wsdl:output message="bank:BalanceResponseMessage"/>
        </wsdl:operation>
    </wsdl:portType>
    <wsdl:binding name="BankingSoapBinding" type="bank:BankingPortType">
        <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
        <wsdl:operation name="getAccountBalance">
            <soap:operation soapAction="getAccountBalance"/>
            <wsdl:input><soap:body use="literal"/></wsdl:input>
            <wsdl:output><soap:body use="literal"/></wsdl:output>
        </wsdl:operation>
    </wsdl:binding>
    <wsdl:service name="BankingService">
        <wsdl:port name="BankingPort" binding="bank:BankingSoapBinding">
            <soap:address location="http://localhost:8080/ws"/>
        </wsdl:port>
    </wsdl:service>
</wsdl:definitions>
```

| WSDL component | Meaning |
|---|---|
| types | Schema definitions/imports |
| message/part | Abstract input/output message and its payload |
| portType/operation | Abstract service interface and operation |
| binding | Concrete protocol and message format |
| service/port | Named endpoint using a binding |
| soap:address | Default invocation URL |

Document/literal means the SOAP body carries XML document elements conforming to the declared schema rather than SOAP-encoded parameters. This example generates a bare parameter style: the request element itself is the body payload. Wrapped style is a related convention where an operation wrapper contains parameters. `xmllint --noout banking.wsdl` checks XML syntax, not all WSDL semantics; `wsimport` additionally processes the contract.

## 5. Maven setup and contract-first generation

Reference lab versions (not a claim that these are the latest): JDK 25, Maven 3.9.x, Metro 4.0.4. Modern JAX-WS uses `jakarta.*`; older stacks may use `javax.xml.ws` and `javax.xml.bind`. Java SE XML APIs such as `javax.xml.transform` retain their existing names. JAX-WS/JAXB are not bundled with modern JDKs.

Provider project layout:

```text
banking-soap-jaxws/
  pom.xml
  src/main/java/com/example/banking/BankingEndpoint.java
  src/main/java/com/example/banking/BankingServer.java
  src/main/resources/wsdl/banking.wsdl
  src/main/resources/wsdl/banking.xsd
```

Complete minimal `pom.xml`:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example.banking</groupId>
    <artifactId>banking-soap-jaxws</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <dependencies>
        <dependency>
            <groupId>com.sun.xml.ws</groupId>
            <artifactId>jaxws-rt</artifactId>
            <version>4.0.4</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.14.1</version>
            </plugin>
            <plugin>
                <groupId>com.sun.xml.ws</groupId>
                <artifactId>jaxws-maven-plugin</artifactId>
                <version>4.0.4</version>
                <executions>
                    <execution>
                        <id>generate-banking-contract</id>
                        <phase>generate-sources</phase>
                        <goals><goal>wsimport</goal></goals>
                        <configuration>
                            <wsdlDirectory>${project.basedir}/src/main/resources/wsdl</wsdlDirectory>
                            <wsdlFiles><wsdlFile>banking.wsdl</wsdlFile></wsdlFiles>
                            <packageName>com.example.banking.generated</packageName>
                            <sourceDestDir>${project.build.directory}/generated-sources/wsimport</sourceDestDir>
                            <keep>true</keep>
                            <xnocompile>true</xnocompile>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

```bash
mvn dependency:tree
mvn clean generate-sources
ls target/generated-sources/wsimport/com/example/banking/generated/
mvn compile
```

`wsimport` produces `BankingPortType`, `BankingService`, request and response DTOs, `ObjectFactory`, and `package-info.java`. The plugin runs during `generate-sources`; `xnocompile` leaves compilation to Maven and `keep` retains generated sources. Do not manually edit generated classes. `clean` removes build output, so it can be regenerated from the contract.

Representative service endpoint interface (SEI):

```java
@WebService(name = "BankingPortType", targetNamespace = "http://example.com/banking")
@SOAPBinding(parameterStyle = SOAPBinding.ParameterStyle.BARE)
@XmlSeeAlso({ObjectFactory.class})
public interface BankingPortType {
    @WebMethod(action = "getAccountBalance")
    @WebResult(name = "getAccountBalanceResponse",
               targetNamespace = "http://example.com/banking", partName = "parameters")
    GetAccountBalanceResponse getAccountBalance(
        @WebParam(name = "getAccountBalanceRequest",
                  targetNamespace = "http://example.com/banking", partName = "parameters")
        GetAccountBalanceRequest parameters);
}
```

`@WebService` identifies the service interface; `@WebMethod` maps the operation/action; `@WebParam` and `@WebResult` describe message mappings; `@SOAPBinding` configures the parameter style. JAXB annotations map XML names and values to Java fields. A generated `String` setter does not inherently enforce an XSD regex.

## 6. Implement the provider

`BankingEndpoint.java`:

```java
package com.example.banking;

import com.example.banking.generated.BankingPortType;
import com.example.banking.generated.GetAccountBalanceRequest;
import com.example.banking.generated.GetAccountBalanceResponse;
import jakarta.jws.WebService;
import java.math.BigDecimal;

@WebService(endpointInterface = "com.example.banking.generated.BankingPortType",
            targetNamespace = "http://example.com/banking",
            serviceName = "BankingService", portName = "BankingPort")
public class BankingEndpoint implements BankingPortType {
    @Override
    public GetAccountBalanceResponse getAccountBalance(GetAccountBalanceRequest request) {
        // Synthetic lab identifier only; avoid logging real account data.
        System.out.println("Received account number: " + request.getAccountNumber());
        GetAccountBalanceResponse response = new GetAccountBalanceResponse();
        response.setBalance(new BigDecimal("5000.00"));
        response.setCurrency("INR");
        return response;
    }
}
```

`BankingServer.java` (final lab configuration with inbound validation):

```java
package com.example.banking;

import jakarta.xml.ws.Endpoint;
import com.sun.xml.ws.developer.SchemaValidationFeature;
import javax.xml.transform.Source;
import javax.xml.transform.stream.StreamSource;
import java.net.URL;
import java.util.List;
import java.util.Objects;

public class BankingServer {
    public static void main(String[] args) {
        String address = "http://localhost:8080/ws";
        Endpoint endpoint = Endpoint.create(new BankingEndpoint(),
                new SchemaValidationFeature(true, false));
        endpoint.setMetadata(List.of(loadMetadata("/wsdl/banking.wsdl"),
                                    loadMetadata("/wsdl/banking.xsd")));
        endpoint.publish(address);
        Runtime.getRuntime().addShutdownHook(new Thread(endpoint::stop));
        System.out.println("Banking SOAP server started");
        System.out.println("Endpoint: " + address);
        System.out.println("WSDL: " + address + "?wsdl");
    }

    private static Source loadMetadata(String path) {
        URL resource = Objects.requireNonNull(BankingServer.class.getResource(path),
                "Resource not found: " + path);
        return new StreamSource(resource.toExternalForm());
    }
}
```

For the initial no-validation experiment, use `Endpoint.create(new BankingEndpoint())` instead. `BankingEndpoint` needs no explicit import in `BankingServer` because both are in the same package; Java also supplies a default no-argument constructor when none is declared. Subpackages are distinct packages.

### Build and run (macOS/Linux shell)

```bash
mvn clean compile
mvn dependency:build-classpath -Dmdep.outputFile=classpath.txt -DincludeScope=runtime
java -cp "target/classes:$(cat classpath.txt)" com.example.banking.BankingServer
```

`-cp` supplies the application classes and runtime JARs. `$(...)` substitutes command output; `:` separates classpath entries on Unix-like systems (Windows uses `;`). Regenerate the classpath after changing dependencies. Run the server in one terminal and commands for clients in another. Stop it with Ctrl+C when finished.

If port 8080 is occupied, identify the listener before stopping any process:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
jps -lv
```

Use an available port or stop the conflicting service only if authorized; update endpoint settings accordingly.

## 7. Publish and inspect metadata

From a second terminal:

```bash
curl -i --max-time 10 'http://localhost:8080/ws?wsdl'
curl -i --max-time 10 'http://localhost:8080/ws?xsd=1'
```

Expected: HTTP 200 with XML. `-i` includes response headers; `--max-time` limits total curl execution time in seconds. Metro publishes the supplied metadata, typically rewriting the relative schema location `banking.xsd` to an HTTP URL such as `http://localhost:8080/ws?xsd=1`. The namespace URI remains unchanged. The exact generated metadata URLs may vary.

## 8. Invoke SOAP using curl and SoapUI

Save as `balance-request.xml`:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:bank="http://example.com/banking">
    <soapenv:Header/>
    <soapenv:Body>
        <bank:getAccountBalanceRequest>
            <bank:accountNumber>000101</bank:accountNumber>
        </bank:getAccountBalanceRequest>
    </soapenv:Body>
</soapenv:Envelope>
```

```bash
curl -i --max-time 10 -X POST \
  -H 'Content-Type: text/xml; charset=utf-8' \
  -H 'SOAPAction: "getAccountBalance"' \
  --data-binary @balance-request.xml \
  http://localhost:8080/ws
```

`-X` sets the HTTP method; `-H` adds a header; `--data-binary @file` sends the file bytes unchanged (and implies POST unless overridden). SOAPAction comes from the WSDL binding. SOAP 1.1 uses the envelope namespace above and typically `text/xml` over HTTP.

Expected response (formatting/prefixes may differ):

```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <getAccountBalanceResponse xmlns="http://example.com/banking">
            <balance>5000.00</balance>
            <currency>INR</currency>
        </getAccountBalanceResponse>
    </S:Body>
</S:Envelope>
```

HTTP 200 and the synthetic identifier in the server log verify the round trip. The unprefixed response elements inherit the default banking namespace.

SoapUI: create a SOAP project using the published WSDL URL or local WSDL, select `getAccountBalance`, set the six-digit account identifier, verify endpoint, submit, and inspect the Raw request/response tabs for HTTP headers and SOAP XML.

## 9. Runtime XSD validation and SOAP Faults

Publishing an XSD and generating DTOs does not automatically enforce every constraint at runtime. JAXB unmarshalling converts XML to Java objects; schema validation checks contract constraints; business logic checks rules such as whether an account exists. These are distinct.

Experiment: copy `balance-request.xml` to `balance-request-invalid.xml`, replace only the identifier with `ABC101`, and repeat the curl command with the invalid file. Check XML syntax with `xmllint --noout balance-request-invalid.xml`.

| Configuration | Request | Observed outcome in lab |
|---|---|---|
| No explicit validation | ABC101 or equivalent invalid string | HTTP 200, hardcoded response |
| Metro inbound validation enabled | ABC101 | HTTP 500, SOAP Client Fault |
| Metro inbound validation enabled | 000101 | HTTP 200, regression passes |

`new SchemaValidationFeature(true, false)` enables inbound validation but leaves outbound validation disabled. This is a Metro-specific extension, not a portable Jakarta XML Web Services feature. Restart after changing configuration. With validation enabled the invalid request is rejected before the business method runs.

Representative SOAP 1.1 fault:

```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <S:Fault>
            <faultcode>S:Client</faultcode>
            <faultstring>cvc-pattern-valid: Value 'ABC101' violates pattern '[0-9]{6}'</faultstring>
        </S:Fault>
    </S:Body>
</S:Envelope>
```

`faultcode` categorizes the error; `faultstring` describes it; optional `faultactor` and `detail` provide additional information. A SOAP 1.1 HTTP 500 can carry a client-input fault, so inspect the body rather than relying solely on the status code. A facet is an XSD constraint; `AnonType` in diagnostic messages refers to an anonymous type. Actual fault text can differ.

### Troubleshooting: JAXB provider discovery during fault generation

In the lab, normal requests worked under `mvn exec:java -Dexec.mainClass=com.example.banking.BankingServer`, but invalid requests were rejected and fault construction failed with errors including:

```text
JAXBException: Implementation of Jakarta XML Binding-API has not been found
ClassNotFoundException: org.glassfish.jaxb.runtime.v2.ContextFactory
NoClassDefFoundError: Could not initialize class com.sun.xml.ws.fault.SOAPFaultBuilder
```

The first error occurred during SOAPFaultBuilder static initialization; later requests encountered the failed class initialization. The existing Maven dependency tree included JAXB implementation dependencies. Restarting and launching with the direct `java -cp` command in section 6 produced a proper SOAP Fault without changing dependencies. This supports a classloader/provider-discovery issue in the Maven execution environment; the exact internal mechanism was not established. Do not assume every JAXB discovery failure has this cause. Inspect dependencies, isolate launch configuration and restart after initialization failure before retesting.

## 10. Java SOAP consumer: proxy and endpoint configuration

`BankingService` is the generated service factory extending `jakarta.xml.ws.Service`; `getBankingPort()` returns a runtime proxy implementing `BankingPortType` and `BindingProvider`. The provider's `BankingEndpoint` implements the same service interface but executes business logic instead of sending HTTP requests.

Initial client initialization with remotely published WSDL:

```java
URL wsdlUrl = java.net.URI.create("http://localhost:8080/ws?wsdl").toURL();
BankingService service = new BankingService(wsdlUrl);
BankingPortType port = service.getBankingPort();
```

Use `URI.create(...).toURL()` rather than the deprecated `URL(String)` constructor. The WSDL URL retrieves metadata; the endpoint URL invokes an operation. `BindingProvider` is a standard API and supports overriding the latter:

```java
BindingProvider provider = (BindingProvider) port;
Map<String, Object> context = provider.getRequestContext();
System.out.println("Original endpoint: " + context.get(BindingProvider.ENDPOINT_ADDRESS_PROPERTY));
context.put(BindingProvider.ENDPOINT_ADDRESS_PROPERTY,
        System.getProperty("banking.endpoint", "http://localhost:8080/ws"));
```

The cast works because the runtime proxy implements both interfaces, even though the generated SEI does not extend `BindingProvider`. The configured address applies to subsequent calls on the proxy. Other standard properties cover username/password, session maintenance and SOAPAction. A JVM `-Dname=value` supplies a system property; do not pass production secrets on the command line.

## 11. Independent consumer with locally packaged WSDL

Create a sibling Maven project `banking-soap-client`. Reuse the POM in section 5 with `groupId=com.example.consumer`, `artifactId=banking-soap-client`, and plugin `packageName=com.example.consumer.generated`. Copy only the original WSDL and XSD into `src/main/resources/wsdl/`; do not copy provider Java classes or add a dependency on the provider project. The original WSDL imports a relative local XSD; the server-published version may contain remote schema imports.

```text
banking-soap-client/
  pom.xml
  src/main/java/com/example/consumer/BankingClient.java
  src/main/resources/wsdl/banking.wsdl
  src/main/resources/wsdl/banking.xsd
```

Generate the consumer's independent artifacts:

```bash
mvn clean generate-sources
ls target/generated-sources/wsimport/com/example/consumer/generated/
```

`BankingClient.java` (final consolidated client):

```java
package com.example.consumer;

import com.example.consumer.generated.BankingService;
import com.example.consumer.generated.BankingPortType;
import com.example.consumer.generated.GetAccountBalanceRequest;
import com.example.consumer.generated.GetAccountBalanceResponse;
import jakarta.xml.ws.BindingProvider;
import jakarta.xml.ws.WebServiceException;
import jakarta.xml.ws.soap.SOAPFaultException;
import java.net.URL;
import java.util.Objects;

public class BankingClient {
    public static void main(String[] args) {
        try {
            URL wsdlUrl = Objects.requireNonNull(
                    BankingClient.class.getResource("/wsdl/banking.wsdl"),
                    "Banking WSDL not found");
            System.out.println("WSDL location: " + wsdlUrl);
            BankingService service = new BankingService(wsdlUrl);
            BankingPortType port = service.getBankingPort();
            System.out.println("Client proxy initialized");
            String endpointUrl = System.getProperty("banking.endpoint", "http://localhost:8080/ws");
            ((BindingProvider) port).getRequestContext().put(
                    BindingProvider.ENDPOINT_ADDRESS_PROPERTY, endpointUrl);
            System.out.println("Endpoint: " + endpointUrl);
            GetAccountBalanceRequest request = new GetAccountBalanceRequest();
            request.setAccountNumber(System.getProperty("banking.account", "000101"));
            GetAccountBalanceResponse response = port.getAccountBalance(request);
            System.out.println("Account number: " + request.getAccountNumber());
            System.out.println("Balance: " + response.getBalance());
            System.out.println("Currency: " + response.getCurrency());
        } catch (SOAPFaultException e) {
            System.err.println("SOAP Fault received");
            System.err.println("Fault code: " + e.getFault().getFaultCode());
            System.err.println("Fault description: " + e.getFault().getFaultString());
        } catch (WebServiceException e) {
            System.err.println("Web service failure");
            System.err.println("Exception type: " + e.getClass().getSimpleName());
            System.err.println("Error message: " + e.getMessage());
        }
    }
}
```

A leading `/` in `Class.getResource` starts at the classpath root. Maven copies resources to `target/classes`; a packaged application can instead load them from its JAR. The explicit WSDL URL avoids relying on the generated default WSDL location.

```bash
mvn compile
mvn dependency:build-classpath -Dmdep.outputFile=classpath.txt -DincludeScope=runtime
java -cp "target/classes:$(cat classpath.txt)" com.example.consumer.BankingClient
java -Dbanking.endpoint=http://127.0.0.1:8080/ws \
  -cp "target/classes:$(cat classpath.txt)" com.example.consumer.BankingClient
java -Dbanking.account=ABC101 \
  -cp "target/classes:$(cat classpath.txt)" com.example.consumer.BankingClient
java -Dbanking.endpoint=http://localhost:8080/invalid-ws \
  -cp "target/classes:$(cat classpath.txt)" com.example.consumer.BankingClient
```

| Scenario | Expected result |
|---|---|
| Valid request | 5000.00 INR and matching server log |
| Endpoint override to loopback IP | Success |
| Invalid account (validation enabled) | SOAPFaultException, S:Client |
| Incorrect endpoint path | Metro ClientTransportException, HTTP 404 |
| Provider stopped | Local contract/proxy initialize; invocation fails with connection refused |

Stop the provider and rerun the first client command to reproduce offline initialization. Restart when needed. With all WSDL/XSD imports local, proxy initialization does not require the remote provider in this example. A remotely loaded WSDL introduces an additional runtime network dependency. Local contract copies need version management.

The XML contract is shared, not the Java types. Consumer and provider may use different Java package names, frameworks or languages as long as their wire contracts are compatible.

## 12. Runtime architecture and exception handling

```mermaid
flowchart LR
  W[WSDL + XSD] --> C[Consumer generated artifacts]
  W --> P[Provider generated artifacts]
  C --> A[Java client + runtime proxy]
  A <-->|HTTP SOAP XML| B[Metro HTTP endpoint]
  B --> V[XSD validation]
  V -->|Valid| J[JAXB + BankingEndpoint]
  V -->|Invalid| F[SOAP Fault]
  P --> J
```

On the client, the dynamic proxy marshals a DTO into SOAP XML, sends HTTP, and unmarshals the response. A stack trace may contain a JDK `$Proxy...`, Metro `SEIStub` and `HttpTransportPipe`; SEI stands for Service Endpoint Interface. On the provider, Metro handles SOAP dispatch and JAXB mapping and invokes the endpoint implementation.

`SOAPFaultException` extends `ProtocolException`, which extends `WebServiceException`, an unchecked exception. Catch the specific SOAP fault first, then the broader web-service exception. Metro's transport exception is a `WebServiceException` subtype, so the client need not import Metro-specific exception types. Not every HTTP 500 contains a usable SOAP fault. The example catches initialization and invocation web-service failures but a missing local resource fails fast with `NullPointerException`.

Avoid retrying unchanged invalid requests or wrong endpoint configurations. Temporary network failures may warrant bounded retries; read timeouts do not establish whether the operation executed. For financial writes, consider idempotency and duplicate processing before retrying. The example is read-only and hardcoded. Its catches print errors and may still return process exit status zero; production CLI tools should return nonzero on failure, while application services should propagate or translate errors appropriately.

## 13. Production considerations and next topics

- Configure explicit connection/read timeouts, bounded retries, observability and structured error handling.
- Add authentication, authorization, TLS, WS-Security where required, and secure XML parsing (including XXE protections).
- Separate schema validation from business validation. Consider outbound validation, custom business faults and contract tests.
- Avoid logging sensitive identifiers, credentials, payment data or complete request/response bodies. Sanitize fault messages exposed to consumers.
- Version contract artifacts, preserve compatibility and avoid unmanaged WSDL/XSD drift.
- Standalone JDK HTTP server and synthetic balance are learning choices, not a production banking architecture.
- Next track: Spring Boot + Spring Web Services (Spring-WS), JAXB generation, `@Endpoint`, SOAP servlet, WSDL publication, validation interceptors, `WebServiceTemplate`, and interoperability with JAX-WS. These are planned topics, not completed labs in this document.

## 14. Git hygiene

Keep source, contracts and documentation under version control. Exclude generated builds and local classpath files (which can contain absolute machine paths):

```gitignore
target/
classpath.txt
.idea/
*.iml
.env
```

Review staged changes with `git diff --cached` before pushing to a public repository. Never commit credentials, internal endpoints, production payloads, real customer identifiers or raw logs with personal paths. All identifiers, hostnames and balances in this reference are synthetic/local examples.

## References

- [SOAP 1.1 specification](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/)
- [WSDL 1.1 specification](https://www.w3.org/TR/2001/NOTE-wsdl-20010315)
- [XML Schema](https://www.w3.org/XML/Schema)
- [Jakarta XML Web Services](https://jakarta.ee/specifications/xml-web-services/)
- [Eclipse Metro JAX-WS](https://github.com/eclipse-ee4j/metro-jax-ws)
- [Jakarta XML Binding](https://jakarta.ee/specifications/xml-binding/)
- [Spring Web Services](https://spring.io/projects/spring-ws)
