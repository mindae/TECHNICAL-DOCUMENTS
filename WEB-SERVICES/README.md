# Java Web Services — XML, WSDL, SOAP, JAX-WS and Spring-WS

A practical, contract-first reference for developers working with legacy and modern Java SOAP integrations. The examples use a fictional banking balance enquiry and run locally. This reference covers the completed basic track: standalone JAX-WS and Spring Boot Spring-WS providers and independent consumers, runtime validation, interoperability and self-assessment.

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
- The completed Spring-WS track is documented in sections 15–23. Intermediate and advanced topics remain outside the basic lab.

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

---

## 15. Spring-WS architecture (B5.1)

Spring Web Services (Spring-WS) is a separate programming model, not a JAX-WS implementation. Metro implements Jakarta XML Web Services; Spring-WS dispatches XML messages to Spring-managed endpoints. Both can use JAXB and SAAJ. Spring Boot can also host JAX-WS implementations; adopting Boot does not require switching SOAP frameworks.

| Responsibility | JAX-WS / Metro in this lab | Spring-WS in this lab | Spring MVC analogy |
|---|---|---|---|
| Code generation | wsimport, WSDL + XSD | XJC, XSD | OpenAPI tooling (optional) |
| Endpoint | `@WebService`, generated SEI | `@Endpoint` | `@RestController` |
| Operation mapping | WSDL/`@WebMethod` metadata | `@PayloadRoot` | `@PostMapping` |
| Request mapping | `@WebParam` | `@RequestPayload` | `@RequestBody` |
| Response mapping | `@WebResult` | `@ResponsePayload` | `@ResponseBody` |
| HTTP infrastructure | JDK HTTP server | Embedded Tomcat | Embedded Tomcat |
| Dispatcher | Metro runtime | `MessageDispatcherServlet` / `MessageDispatcher` | `DispatcherServlet` |
| Runtime schema validation | `SchemaValidationFeature` | `PayloadValidatingInterceptor` | Bean Validation (different mechanism) |
| Client | Generated dynamic proxy | `WebServiceTemplate` | `RestClient` / `WebClient` |
| Address override | `BindingProvider` | URI argument | URI argument |
| Fault exception | `SOAPFaultException` | `SoapFaultClientException` | HTTP client exceptions |

The comparisons are functional analogies, not identical APIs. `@PayloadRoot` identifies a request by the QName of its SOAP body payload, e.g. `{http://example.com/banking}getAccountBalanceRequest`. Prefix changes do not change this identity. SOAPAction-based mapping is another option. Multiple operations can share one URL.

```mermaid
flowchart TD
    H[HTTP request] --> T[Tomcat]
    T --> F[Optional servlet filters]
    F --> S[MessageDispatcherServlet]
    S --> M[Endpoint mapping by payload QName]
    M --> V[Optional PayloadValidatingInterceptor]
    V -->|Valid| U[JAXB unmarshalling]
    V -->|Invalid| X[SOAP Client Fault]
    U --> E[BankingEndpoint]
    E --> R[JAXB marshalling]
    R --> O[SOAP response]
```

A servlet mapping selects the servlet by URL; an endpoint mapping selects the business method by message metadata. REST and SOAP can coexist on the same Tomcat instance with separate servlet mappings and a shared business layer.

## 16. Spring Boot provider setup (B5.2–B5.3)

Lab versions verified in the actual runs: Java 25.0.1, Spring Boot 4.1.1, Spring Framework 7.0.9, Spring-WS 5.0.2, Tomcat 11.0.24, JAXB runtime/XJC 4.0.9, JAXB API 4.0.5, SAAJ implementation 3.0.6, SOAP API 3.0.2. These are reproducibility pins, not a latest-version or security guarantee.

Create a sibling project `banking-soap-spring-ws`. Copy the original banking XSD and WSDL from section 3–4 into `src/main/resources/wsdl/`. Use the final WSDL filename `banking-service.wsdl` and update only its `soap:address` to `http://localhost:8081/ws`. Keep the XSD filename `banking.xsd` and relative import unchanged.

```text
banking-soap-spring-ws/
  pom.xml
  src/main/java/com/example/banking/springws/BankingSoapApplication.java
  src/main/java/com/example/banking/springws/BankingEndpoint.java
  src/main/java/com/example/banking/springws/WebServiceConfig.java
  src/main/resources/application.properties
  src/main/resources/wsdl/banking-service.wsdl
  src/main/resources/wsdl/banking.xsd
```

Complete provider POM (final configuration):

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.1.1</version>
        <relativePath/>
    </parent>
    <groupId>com.example.banking</groupId>
    <artifactId>banking-soap-spring-ws</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties><java.version>25</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webservices</artifactId>
        </dependency>
        <dependency>
            <groupId>org.glassfish.jaxb</groupId>
            <artifactId>jaxb-runtime</artifactId>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>jaxb2-maven-plugin</artifactId>
                <version>4.2.0</version>
                <executions>
                    <execution>
                        <id>generate-banking-dtos</id>
                        <phase>generate-sources</phase>
                        <goals><goal>xjc</goal></goals>
                        <configuration>
                            <sources>
                                <source>${project.basedir}/src/main/resources/wsdl/banking.xsd</source>
                            </sources>
                            <packageName>com.example.banking.springws.generated</packageName>
                            <outputDirectory>${project.build.directory}/generated-sources/jaxb</outputDirectory>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

Spring Boot 4's starter used here is `spring-boot-starter-webservices` (older tutorials use `spring-boot-starter-web-services`). The parent manages application dependency versions. The starter pulls in MVC/Tomcat, Spring-WS, Spring OXM, SAAJ and Jakarta APIs. Presence of `jakarta.xml.ws-api` does not imply Metro is used; presence of Jackson does not mean SOAP uses JSON. `jaxb-runtime` is explicitly added for object/XML conversion.

```bash
mvn dependency:tree
mvn clean generate-sources
ls target/generated-sources/jaxb/com/example/banking/springws/generated/
mvn compile
ls target/classes/com/example/banking/springws/generated/
```

Expected four generated Java files: `GetAccountBalanceRequest`, `GetAccountBalanceResponse`, `ObjectFactory`, `package-info`. No generated SEI or service factory. XJC (XML Schema to Java Compiler) runs at build time, javac compiles the output, and JAXB runtime performs object/XML conversion. The plugin registers the additional source root; do not copy generated files to `src/main/java` or manually edit them. Plugin dependencies live in a build-time classloader realm and do not normally appear in the application dependency tree.

Representative generated request metadata:

```java
@XmlAccessorType(XmlAccessType.FIELD)
@XmlType(name = "", propOrder = {"accountNumber"})
@XmlRootElement(name = "getAccountBalanceRequest")
public class GetAccountBalanceRequest {
    @XmlElement(required = true)
    protected String accountNumber;
    public String getAccountNumber() { return accountNumber; }
    public void setAccountNumber(String value) { this.accountNumber = value; }
}
```

`@XmlType(name="")` represents an anonymous type, `propOrder` controls XML ordering, and field access tells JAXB to bind fields. The setter does not enforce the six-digit pattern; even `@XmlElement(required=true)` is not a complete runtime validator.

`package-info.java` preserves the XSD namespace:

```java
@jakarta.xml.bind.annotation.XmlSchema(
    namespace = "http://example.com/banking",
    elementFormDefault = jakarta.xml.bind.annotation.XmlNsForm.QUALIFIED)
package com.example.banking.springws.generated;
```

Optional `.xjb` binding files customize Java generation (names, types, naming conflicts) without changing the XML contract. The informational missing `src/main/xjb` message is harmless here. The plugin skips generation when schema/binding inputs have not changed; `mvn compile` already traverses `generate-sources`. `mvn clean compile` regenerates from scratch.

## 17. Provider implementation (B5.4)

`BankingSoapApplication.java`:

```java
package com.example.banking.springws;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BankingSoapApplication {
    public static void main(String[] args) {
        SpringApplication.run(BankingSoapApplication.class, args);
    }
}
```

`BankingEndpoint.java`:

```java
package com.example.banking.springws;
import com.example.banking.springws.generated.GetAccountBalanceRequest;
import com.example.banking.springws.generated.GetAccountBalanceResponse;
import org.springframework.ws.server.endpoint.annotation.Endpoint;
import org.springframework.ws.server.endpoint.annotation.PayloadRoot;
import org.springframework.ws.server.endpoint.annotation.RequestPayload;
import org.springframework.ws.server.endpoint.annotation.ResponsePayload;
import java.math.BigDecimal;

@Endpoint
public class BankingEndpoint {
    private static final String NAMESPACE_URI = "http://example.com/banking";

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "getAccountBalanceRequest")
    @ResponsePayload
    public GetAccountBalanceResponse getAccountBalance(
            @RequestPayload GetAccountBalanceRequest request) {
        System.out.println("Received account number: " + request.getAccountNumber());
        GetAccountBalanceResponse response = new GetAccountBalanceResponse();
        response.setBalance(new BigDecimal("5000.00"));
        response.setCurrency("INR");
        return response;
    }
}
```

`@Endpoint` is discovered through component scanning; `@PayloadRoot` selects the method by namespace URI and local name; request/response payload annotations enable XML binding via the framework. No generated service interface or `Endpoint.publish()` is required. Account logging and hardcoded balances are lab-only choices.

## 18. Servlet mapping, static WSDL and testing (B5.5–B5.6)

`application.properties`:

```properties
spring.application.name=banking-soap-spring-ws
server.port=8081
spring.webservices.path=/ws
spring.webservices.wsdl-locations=classpath:/wsdl
```

Boot auto-configures the SOAP servlet and discovers WSDL/XSD definitions. Static WSDL uses `SimpleWsdl11Definition`; dynamic WSDL can be generated using `DefaultWsdl11Definition` and naming conventions. The lab intentionally uses a static contract for compatibility. The service address is hardcoded locally; environment-aware WSDL address transformation is a separate production concern.

**Actual startup failure and fix:** `banking.wsdl` and `banking.xsd` both derived a bean named `banking`, causing `BeanDefinitionOverrideException`. Rename only the WSDL to `banking-service.wsdl`, leaving the schema import and XJC configuration intact. Do not enable bean overriding: it can hide the collision. Clean old copied resources before restart.

```bash
# Only if the old filename still exists:
mv src/main/resources/wsdl/banking.wsdl src/main/resources/wsdl/banking-service.wsdl
mvn clean compile
ls target/classes/wsdl/
lsof -nP -iTCP:8081 -sTCP:LISTEN
mvn spring-boot:run
```

`lsof` lists open files/sockets; `-nP` avoids hostname/service-name resolution, `-iTCP:8081` selects TCP port 8081, and `-sTCP:LISTEN` selects listening sockets. Investigate conflicts before stopping processes. Keep the server terminal open; use another terminal for requests.

| Resource | Metro | Spring-WS |
|---|---|---|
| SOAP invocation | `http://localhost:8080/ws` | `http://localhost:8081/ws` |
| WSDL | `/ws?wsdl` | `/ws/banking-service.wsdl` |
| XSD | `/ws?xsd=1` | `/ws/banking.xsd` |

```bash
curl -i --max-time 10 http://localhost:8081/ws/banking-service.wsdl
curl -i --max-time 10 http://localhost:8081/ws/banking.xsd
# From the directory containing balance-request.xml:
curl -i --max-time 10 -X POST \
  -H 'Content-Type: text/xml; charset=utf-8' \
  -H 'SOAPAction: "getAccountBalance"' \
  --data-binary @balance-request.xml http://localhost:8081/ws
```

Verified HTTP 200 for both contract documents and SOAP request. Relative `schemaLocation="banking.xsd"` resolves alongside the WSDL. Response payload contains `5000.00` and `INR`; generated prefixes such as `ns2` are equivalent to a default namespace with the same URI. An empty response SOAPAction is not a failure; SOAPAction is primarily a request header. The current endpoint maps by payload root.

The startup logs showed lazy `MessageDispatcherServlet` initialization on the first WSDL GET, SAAJ message factory using SOAP 1.1, and Tomcat request-worker threads (`nio-8081-exec-1`) distinct from `main`. The log label “SAAJ 1.3” describes API-level factory support, not the installed implementation version. WS-Addressing endpoint mapping support was also initialized, but WS-Addressing was not exercised. Boot's `spring-boot:run` launches a separate process; our earlier Metro `exec:java` classloader failure did not recur.

SoapUI may import the new WSDL URL, but this repeat GUI test was intentionally skipped in the Spring-WS lab (the earlier Metro SoapUI test succeeded).

Existing independent JAX-WS consumer, unchanged code:

```bash
# From banking-soap-client (already compiled, classpath.txt generated):
java -Dbanking.endpoint=http://localhost:8081/ws \
  -cp "target/classes:$(cat classpath.txt)" com.example.consumer.BankingClient
```

Verified balance 5000.00 INR. Different Java packages and frameworks share a wire contract, not implementation classes.

## 19. Runtime XSD validation (B5.7)

First run the invalid request with `ABC101` before adding `WebServiceConfig`: it was accepted with HTTP 200. Then stop the server and add:

```java
package com.example.banking.springws;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.ws.config.annotation.WsConfigurer;
import org.springframework.ws.server.EndpointInterceptor;
import org.springframework.ws.soap.server.endpoint.interceptor.PayloadValidatingInterceptor;
import java.util.List;

@Configuration
public class WebServiceConfig implements WsConfigurer {
    @Bean
    public PayloadValidatingInterceptor validatingInterceptor() {
        PayloadValidatingInterceptor interceptor = new PayloadValidatingInterceptor();
        interceptor.setSchema(new ClassPathResource("wsdl/banking.xsd"));
        interceptor.setValidateRequest(true);
        interceptor.setValidateResponse(false);
        return interceptor;
    }

    @Override
    public void addInterceptors(List<EndpointInterceptor> interceptors) {
        interceptors.add(validatingInterceptor());
    }
}
```

Keep Boot auto-configuration; no `@EnableWs` or manual servlet registration is needed for this lab. `WsConfigurer` customizes Spring-WS, analogous to `WebMvcConfigurer` for MVC. The bean must be registered in the execution chain. Schema comes from the classpath, not an HTTP fetch. This is a global interceptor for the single contract; larger services may need selective interception. Outbound validation remains disabled.

```bash
mvn compile
mvn spring-boot:run
# From the directory with SOAP XML files, in another terminal:
curl -i --max-time 10 -X POST \
  -H 'Content-Type: text/xml; charset=utf-8' \
  -H 'SOAPAction: "getAccountBalance"' \
  --data-binary @balance-request-invalid.xml http://localhost:8081/ws
curl -i --max-time 10 -X POST \
  -H 'Content-Type: text/xml; charset=utf-8' \
  -H 'SOAPAction: "getAccountBalance"' \
  --data-binary @balance-request.xml http://localhost:8081/ws
```

| Actual experiment | Result | Business method |
|---|---|---|
| Invalid ABC101 before validation | HTTP 200 | Accepted |
| Invalid ABC101 after validation | HTTP 500, SOAP Client Fault | Not executed |
| Valid 000101 after validation | HTTP 200, 5000.00 INR | Executed |

Fault excerpt (details shortened):

```xml
<SOAP-ENV:Fault xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <faultcode>SOAP-ENV:Client</faultcode>
    <faultstring xml:lang="en">Validation error</faultstring>
    <detail>
        <spring-ws:ValidationError xmlns:spring-ws="http://springframework.org/spring-ws">
            cvc-pattern-valid: Value 'ABC101' is not facet-valid with respect to pattern '[0-9]{6}'.
        </spring-ws:ValidationError>
    </detail>
</SOAP-ENV:Fault>
```

The actual fault also contained `cvc-type.3.1.3` (invalid element value). Server logs confirmed schema initialization and rejection; only the valid account reached the endpoint after enabling validation. HTTP 500 here is a SOAP 1.1 fault, not evidence of a server crash. Do not blindly retry a Client fault.

| Servlet filter | Spring-WS endpoint interceptor |
|---|---|
| `jakarta.servlet.Filter` | `EndpointInterceptor` |
| Around servlet processing | Around mapped endpoint processing |
| HTTP request/response | Web-service message context |
| Headers, authentication, request filtering | SOAP validation, headers, auditing |

Validation and authorization are independent: six digits do not prove ownership. Schema validation is not a general defense against SQL injection or XXE. Detailed faults and logging may expose data (CWE-209, CWE-532); improper input validation is CWE-20. These categories are recognition aids, not automatic findings without context. Test rejection and legitimate functionality after every remediation.

## 20. Independent Spring-WS consumer (B5.8)

Create sibling project `banking-soap-spring-client`. Copy the provider POM from section 16 and change project `groupId` to `com.example.consumer`, `artifactId` to `banking-soap-spring-client` and XJC `packageName` to `com.example.consumer.springws.generated`. Copy only `banking.xsd` to `src/main/resources/wsdl/`. No runtime WSDL is required in this client because the endpoint URI, JAXB model and SOAPAction are explicitly configured. The contract still matters, even when the WSDL is not loaded programmatically.

```text
banking-soap-spring-client/
  pom.xml
  src/main/java/com/example/consumer/springws/BankingClientApplication.java
  src/main/java/com/example/consumer/springws/BankingClient.java
  src/main/java/com/example/consumer/springws/SoapClientConfig.java
  src/main/resources/application.properties
  src/main/resources/wsdl/banking.xsd
```

`application.properties`:

```properties
spring.application.name=banking-soap-spring-client
spring.main.web-application-type=none
banking.endpoint=http://localhost:8081/ws
banking.account=000101
```

The `none` application type retains Spring configuration and dependency injection without starting Tomcat. Other application types are `servlet` and `reactive`. The reused starter is convenient but not a minimal client dependency set.

`SoapClientConfig.java`:

```java
package com.example.consumer.springws;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.oxm.jaxb.Jaxb2Marshaller;
import org.springframework.ws.client.core.WebServiceTemplate;

@Configuration
public class SoapClientConfig {
    @Bean
    public Jaxb2Marshaller jaxb2Marshaller() {
        Jaxb2Marshaller marshaller = new Jaxb2Marshaller();
        marshaller.setContextPath("com.example.consumer.springws.generated");
        return marshaller;
    }

    @Bean
    public WebServiceTemplate webServiceTemplate(Jaxb2Marshaller marshaller) {
        WebServiceTemplate template = new WebServiceTemplate();
        template.setMarshaller(marshaller);
        template.setUnmarshaller(marshaller);
        return template;
    }
}
```

The JAXB context path is a Java package containing binding metadata, not an XML namespace or endpoint URL. `Jaxb2Marshaller` implements both conversion directions. `WebServiceTemplate` is the SOAP client abstraction; it handles sending/receiving messages and delegates object/XML binding. It is conceptually similar to `RestTemplate`, not an interchangeable API.

`BankingClient.java`:

```java
package com.example.consumer.springws;
import com.example.consumer.springws.generated.GetAccountBalanceRequest;
import com.example.consumer.springws.generated.GetAccountBalanceResponse;
import org.springframework.stereotype.Service;
import org.springframework.ws.client.core.WebServiceTemplate;
import org.springframework.ws.soap.client.core.SoapActionCallback;

@Service
public class BankingClient {
    private final WebServiceTemplate webServiceTemplate;

    public BankingClient(WebServiceTemplate webServiceTemplate) {
        this.webServiceTemplate = webServiceTemplate;
    }

    public GetAccountBalanceResponse getAccountBalance(String endpointUrl, String accountNumber) {
        GetAccountBalanceRequest request = new GetAccountBalanceRequest();
        request.setAccountNumber(accountNumber);
        return (GetAccountBalanceResponse) webServiceTemplate.marshalSendAndReceive(
                endpointUrl, request, new SoapActionCallback("getAccountBalance"));
    }
}
```

The callback sets the SOAPAction from the original WSDL. Spring-WS maps by payload root here, but explicit action preserves compatibility with the Metro provider. Unlike a generated SEI proxy, the application supplies the endpoint and message directly.

`BankingClientApplication.java`:

```java
package com.example.consumer.springws;
import com.example.consumer.springws.generated.GetAccountBalanceResponse;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.ws.client.WebServiceClientException;
import org.springframework.ws.soap.client.SoapFaultClientException;

@SpringBootApplication
public class BankingClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(BankingClientApplication.class, args).close();
    }

    @Bean
    public CommandLineRunner runner(BankingClient client,
            @Value("${banking.endpoint}") String endpoint,
            @Value("${banking.account}") String accountNumber) {
        return args -> {
            System.out.println("Endpoint: " + endpoint);
            System.out.println("Account number: " + accountNumber);
            try {
                GetAccountBalanceResponse response = client.getAccountBalance(endpoint, accountNumber);
                System.out.println("Balance: " + response.getBalance());
                System.out.println("Currency: " + response.getCurrency());
            } catch (SoapFaultClientException e) {
                System.err.println("SOAP Fault received");
                System.err.println("Fault code: " + e.getFaultCode());
                System.err.println("Fault description: " + e.getFaultStringOrReason());
            } catch (WebServiceClientException e) {
                System.err.println("Web service failure");
                System.err.println("Error: " + e.getMessage());
            }
        };
    }
}
```

`CommandLineRunner` executes after context initialization, before `SpringApplication.run()` returns. The context is then closed. SOAP faults are handled separately from general client failures. Some errors (e.g. object/XML conversion errors) may require additional exception handling in production. A caught fault does not automatically set a nonzero process exit code.

## 21. Cross-framework interoperability (B5.9)

Start both providers in separate terminals. Spring-WS uses `mvn spring-boot:run`; Metro uses the direct JVM command from section 7 with its runtime classpath generated. If either port is busy, inspect it before stopping any process. From `banking-soap-spring-client`:

```bash
mvn clean generate-sources
mvn compile
# A: Spring-WS consumer -> Spring-WS provider
mvn spring-boot:run
# B: Spring-WS consumer -> Metro provider
mvn spring-boot:run \
  -Dspring-boot.run.arguments="--banking.endpoint=http://localhost:8080/ws"
# C: invalid request -> Spring-WS provider
mvn spring-boot:run \
  -Dspring-boot.run.arguments="--banking.endpoint=http://localhost:8081/ws --banking.account=ABC101"
```

`-Dspring-boot.run.arguments` passes application arguments via the Maven plugin. `--banking.endpoint` and `--banking.account` override application properties. Verified A and B both return `5000.00 INR`. Verified C returns:

```text
SOAP Fault received
Fault code: {http://schemas.xmlsoap.org/soap/envelope/}Client
Fault description: Validation error
BUILD SUCCESS
```

The braces notation is Java QName representation: namespace URI + local name. Maven success reflects normal client process completion, not successful business invocation. No Tomcat started in the consumer.

```mermaid
flowchart LR
    JC[JAX-WS consumer] -->|SOAP| JP[Metro provider :8080]
    JC -->|SOAP| SP[Spring-WS provider :8081]
    SC[Spring-WS consumer] -->|SOAP| JP
    SC -->|SOAP| SP
```

| Consumer / provider | Metro | Spring-WS |
|---|---|---|
| JAX-WS generated proxy | Verified | Verified |
| Spring-WS WebServiceTemplate | Verified | Verified |

All four combinations succeeded in the local lab, with independent Java packages and no provider source dependency. This verifies the example operation, not every possible SOAP contract or security policy. Stop both providers with Ctrl+C when finished; inspect ports with `lsof` if necessary.

## 22. Final architectural revision (B5.10)

- WSDL mental model: data types -> messages -> abstract operations -> concrete binding -> endpoint address.
- XML represents data; XSD constrains it; WSDL describes service contracts; SOAP defines message processing; HTTP transports the message. These are conceptual responsibilities, not strict network layers.
- Build time: schema/WSDL -> wsimport or XJC -> generated sources -> javac -> bytecode. Runtime: Java object -> JAXB -> SOAP message -> HTTP -> dispatch -> validation -> binding -> business logic -> response.
- `targetNamespace`, Java package, QName, WSDL URL and invocation URL are distinct concepts.
- Contract-first development facilitates migration: preserve external operation names, message structures, namespace URIs, bindings, actions, faults and required behavior; change implementation behind the contract.
- Servlet mappings route HTTP traffic; endpoint mappings route SOAP messages. Lazy servlet initialization is not the same as Spring application-context initialization.
- Schema validation, secure XML parsing, business validation, authentication and authorization are separate controls.
- Treat errors by layer: build, application context, server socket, HTTP transport, SOAP fault, business response. A successful compile is not proof of runtime behavior.

## 23. Self-assessment — MCQs with answers

Answer each question before opening its solution. GitHub renders the `<details>` sections as collapsible answers. The Spring-WS architecture, XJC and final assessment questions are retained from the lessons; earlier foundational topics and scenario questions are included as additional revision. Some choices are lightly reworded for offline readability.


### A. XML, XSD, WSDL and SOAP foundations

**1. Which distinguishes well-formed XML from schema-valid XML?**

- A. Well-formed XML always satisfies an XSD
- B. Schema-valid XML satisfies the selected schema as well as XML syntax
- C. Only schema-valid XML may use namespaces

<details>
<summary>Show answer</summary>

**B. Schema-valid XML satisfies the selected schema as well as XML syntax**

Well-formedness is syntax; schema validation additionally checks structure and constraints.

</details>

**2. What identifies an XML qualified name?**

- A. Prefix alone
- B. Java package and prefix
- C. Namespace URI and local name

<details>
<summary>Show answer</summary>

**C. Namespace URI and local name**

Prefixes are aliases for namespace URIs.

</details>

**3. What does targetNamespace specify?**

- A. The URL of the running service
- B. The namespace of the schema components
- C. The Java package

<details>
<summary>Show answer</summary>

**B. The namespace of the schema components**

It assigns a namespace to schema components, not an HTTP address.

</details>

**4. What does elementFormDefault="qualified" do in our XSD?**

- A. Qualifies locally declared elements
- B. Forces every attribute to use a prefix
- C. Downloads the schema

<details>
<summary>Show answer</summary>

**A. Qualifies locally declared elements**

Local elements are namespace-qualified in the instance unless overridden.

</details>

**5. Why is accountNumber an xs:string rather than an integer?**

- A. Strings cannot be validated
- B. To preserve leading zeros and constrain the lexical format
- C. Integers are not supported by SOAP

<details>
<summary>Show answer</summary>

**B. To preserve leading zeros and constrain the lexical format**

The account number is an identifier, not an arithmetic value.

</details>

**6. Which WSDL section defines abstract operations?**

- A. types
- B. binding
- C. portType
- D. service

<details>
<summary>Show answer</summary>

**C. portType**

portType declares operations and their messages.

</details>

**7. Which WSDL section specifies the concrete protocol and format?**

- A. binding
- B. types
- C. message

<details>
<summary>Show answer</summary>

**A. binding**

The binding specifies SOAP transport, style and use.

</details>

**8. Which address invokes the banking operation?**

- A. The namespace URI
- B. The WSDL metadata URL
- C. The soap:address endpoint URL

<details>
<summary>Show answer</summary>

**C. The soap:address endpoint URL**

WSDL retrieval and operation invocation are different requests.

</details>

**9. What does document/literal mean?**

- A. A JSON payload in SOAP
- B. A document-style XML payload using literal schema-defined XML
- C. A Java serialized object

<details>
<summary>Show answer</summary>

**B. A document-style XML payload using literal schema-defined XML**

The body carries schema-defined XML elements rather than SOAP-encoded parameters.

</details>

**10. What are the primary parts of a SOAP envelope?**

- A. Header and Body
- B. WSDL and XSD
- C. Servlet and filter

<details>
<summary>Show answer</summary>

**A. Header and Body**

Header is optional; Body is required. A fault can appear in Body.

</details>

**11. What is the correct way to validate the banking payload with xmllint?**

- A. Validate the entire envelope against banking.xsd
- B. Validate the extracted banking payload against banking.xsd
- C. Use only --noout

<details>
<summary>Show answer</summary>

**B. Validate the extracted banking payload against banking.xsd**

The banking schema defines payload roots, not the SOAP envelope.

</details>

**12. What is the difference between SOAP and REST?**

- A. Both are Java APIs
- B. SOAP is a messaging protocol; REST is an architectural style
- C. REST requires SOAP

<details>
<summary>Show answer</summary>

**B. SOAP is a messaging protocol; REST is an architectural style**

REST is not simply JSON and SOAP is not simply XML.

</details>


### B. JAX-WS and Metro

**13. What is Metro?**

- A. A JAX-WS implementation
- B. An XML schema language
- C. A Maven lifecycle phase

<details>
<summary>Show answer</summary>

**A. A JAX-WS implementation**

Metro implements Jakarta XML Web Services.

</details>

**14. What does wsimport generate from our contract?**

- A. Only a database schema
- B. JAXB DTOs, service endpoint interface and client service factory
- C. Only SOAP envelopes

<details>
<summary>Show answer</summary>

**B. JAXB DTOs, service endpoint interface and client service factory**

It processes WSDL and referenced schemas.

</details>

**15. What does the generated BankingService class do in the consumer?**

- A. Executes provider business logic locally
- B. Creates the service and obtains a port proxy
- C. Validates all input automatically

<details>
<summary>Show answer</summary>

**B. Creates the service and obtains a port proxy**

The factory obtains a client proxy implementing the generated SEI.

</details>

**16. What is the role of BindingProvider.ENDPOINT_ADDRESS_PROPERTY?**

- A. Change the XML namespace
- B. Override the target invocation URL
- C. Rename generated classes

<details>
<summary>Show answer</summary>

**B. Override the target invocation URL**

It changes the endpoint used by subsequent calls on the proxy.

</details>

**17. Can a consumer initialize from a local WSDL while its provider is stopped?**

- A. Yes, if required imports are also available locally
- B. No, WSDL always requires the live server
- C. Only with an embedded Tomcat

<details>
<summary>Show answer</summary>

**A. Yes, if required imports are also available locally**

Local metadata initialization is separate from network invocation.

</details>

**18. What does SchemaValidationFeature(true, false) mean in the Metro lab?**

- A. Request validation on, response validation off
- B. Both validation directions off
- C. Enable authentication

<details>
<summary>Show answer</summary>

**A. Request validation on, response validation off**

Inbound validation is enabled; outbound is disabled.

</details>

**19. Which exception should be caught first?**

- A. WebServiceException
- B. SOAPFaultException
- C. Exception

<details>
<summary>Show answer</summary>

**B. SOAPFaultException**

SOAPFaultException is more specific than WebServiceException.

</details>

**20. Why did direct JVM startup help the Metro lab?**

- A. It removed the need for JAXB
- B. It avoided the observed Maven exec:java classloader problem
- C. It disabled schema validation

<details>
<summary>Show answer</summary>

**B. It avoided the observed Maven exec:java classloader problem**

The observed failure disappeared with an independent JVM; the exact internal mechanism was not proven.

</details>


### C. Original B5.1 architecture quiz

**21. Is Spring-WS an implementation of JAX-WS?**

- A. Yes
- B. No, it provides a different programming model
- C. Only when running inside Spring Boot

<details>
<summary>Show answer</summary>

**B. No, it provides a different programming model**

Spring-WS is a separate web-services framework.

</details>

**22. What does @PayloadRoot identify?**

- A. The HTTP endpoint URL
- B. The Java package name
- C. The namespace and local name of the XML payload root

<details>
<summary>Show answer</summary>

**C. The namespace and local name of the XML payload root**

Spring-WS maps by payload QName.

</details>

**23. Which tool generates JAXB DTOs directly from XSD?**

- A. XJC
- B. wsimport
- C. WebServiceTemplate

<details>
<summary>Show answer</summary>

**A. XJC**

XJC generates XML-binding classes from XML schemas.

</details>

**24. Can our existing JAX-WS consumer communicate with a Spring-WS provider?**

- A. Yes, if the SOAP contract is compatible
- B. No, both must use Metro
- C. Only if they share the same Java classes

<details>
<summary>Show answer</summary>

**A. Yes, if the SOAP contract is compatible**

Wire compatibility matters, not implementation language or framework.

</details>

**25. Which abstraction is used for the Spring-WS consumer?**

- A. BindingProvider
- B. WebServiceTemplate
- C. MessageDispatcherServlet

<details>
<summary>Show answer</summary>

**B. WebServiceTemplate**

WebServiceTemplate is the Spring-WS client abstraction.

</details>


### D. Original B5.3 XJC quiz

**26. Does XJC need to execute every time a SOAP request arrives?**

- A. Yes
- B. No, it generates Java classes at build time
- C. Only when validation is enabled

<details>
<summary>Show answer</summary>

**B. No, it generates Java classes at build time**

Runtime XML conversion uses JAXB.

</details>

**27. Why does XJC not generate BankingPortType?**

- A. Our XSD is invalid
- B. Our JAXB version is incorrect
- C. XJC handles XML data structures, not WSDL service operations

<details>
<summary>Show answer</summary>

**C. XJC handles XML data structures, not WSDL service operations**

XJC handles schema binding, not service interface generation.

</details>

**28. Where is our generated package-level XML namespace configured?**

- A. package-info.java
- B. pom.xml
- C. BankingSoapApplication.java

<details>
<summary>Show answer</summary>

**A. package-info.java**

The package-level @XmlSchema annotation holds namespace metadata.

</details>

**29. Does @XmlElement(required = true) automatically prevent every invalid Java value?**

- A. Yes
- B. No

<details>
<summary>Show answer</summary>

**B. No**

Binding metadata is not complete runtime constraint enforcement.

</details>


### E. Original B5.10 final assessment

**30. Which WSDL section defines abstract service operations?**

- A. types
- B. binding
- C. portType
- D. service

<details>
<summary>Show answer</summary>

**C. portType**

portType defines abstract operations and input/output messages.

</details>

**31. Two XML elements have different prefixes but identical namespace URIs and local names. Are their qualified names equivalent?**

- A. Yes
- B. No
- C. Only when they use the same Java package

<details>
<summary>Show answer</summary>

**A. Yes**

Identity depends on namespace URI and local name.

</details>

**32. What is the primary difference between XJC and wsimport?**

- A. XJC generates SOAP envelopes at runtime
- B. wsimport processes WSDL and generates service artifacts, while XJC generates XML-binding classes from XSD
- C. XJC replaces JAXB runtime

<details>
<summary>Show answer</summary>

**B. wsimport processes WSDL and generates service artifacts, while XJC generates XML-binding classes from XSD**

wsimport adds WSDL-related artifacts to schema binding.

</details>

**33. Which component first receives SOAP HTTP requests in our Spring-WS provider (after Tomcat routing)?**

- A. BankingEndpoint
- B. Jaxb2Marshaller
- C. MessageDispatcherServlet
- D. WebServiceTemplate

<details>
<summary>Show answer</summary>

**C. MessageDispatcherServlet**

Tomcat routes to the SOAP servlet, which delegates processing.

</details>

**34. Which component validates the incoming XML payload in our Spring-WS application?**

- A. PayloadValidatingInterceptor
- B. ObjectFactory
- C. SoapActionCallback
- D. XJC

<details>
<summary>Show answer</summary>

**A. PayloadValidatingInterceptor**

The interceptor validates before business execution.

</details>

**35. Why did banking.wsdl and banking.xsd cause a startup failure?**

- A. WSDL cannot import XSD
- B. Both resources generated a Spring bean named banking
- C. The XML namespace was invalid

<details>
<summary>Show answer</summary>

**B. Both resources generated a Spring bean named banking**

Auto-registration derived identical bean names.

</details>

**36. Can a Spring-WS consumer invoke a JAX-WS provider?**

- A. No
- B. Only if both use the same Java package
- C. Yes, provided their wire contracts are compatible

<details>
<summary>Show answer</summary>

**C. Yes, provided their wire contracts are compatible**

All four combinations were verified in the lab.

</details>

**37. Does schema validation guarantee that the caller is authorized to access an account?**

- A. Yes
- B. No

<details>
<summary>Show answer</summary>

**B. No**

Authorization is independent of schema validation.

</details>

**38. What does an HTTP 500 containing a SOAP Client Fault indicate in our experiment?**

- A. The server necessarily crashed
- B. The request failed validation and needs correction
- C. The request should always be retried

<details>
<summary>Show answer</summary>

**B. The request failed validation and needs correction**

Inspect the SOAP fault rather than treating every HTTP 500 alike.

</details>

**39. Does our Spring-WS consumer require the WSDL file at runtime?**

- A. Yes, always
- B. No, our configured consumer already knows the endpoint, data binding and SOAPAction
- C. Only when invoking Metro

<details>
<summary>Show answer</summary>

**B. No, our configured consumer already knows the endpoint, data binding and SOAPAction**

The client can use explicit invocation details and JAXB classes.

</details>


### F. Additional troubleshooting and enterprise scenarios

**40. A SOAP application returns 200 for ABC101 even though the XSD requires six digits. What should you investigate first?**

- A. Tomcat thread count
- B. Whether runtime XSD validation is enabled
- C. Whether the response prefix is ns2

<details>
<summary>Show answer</summary>

**B. Whether runtime XSD validation is enabled**

Generated classes and published schemas do not automatically enforce constraints.

</details>

**41. Where does a servlet filter execute relative to the SOAP endpoint interceptor?**

- A. Inside the generated JAXB setter
- B. At the HTTP servlet layer, outside SOAP endpoint processing
- C. Only on the consumer

<details>
<summary>Show answer</summary>

**B. At the HTTP servlet layer, outside SOAP endpoint processing**

Filters operate at servlet level; endpoint interceptors act in the SOAP framework.

</details>

**42. How can a Spring Boot client avoid starting Tomcat?**

- A. Set spring.main.web-application-type=none
- B. Change server.port to 0
- C. Remove the XML namespace

<details>
<summary>Show answer</summary>

**A. Set spring.main.web-application-type=none**

Non-web application type disables web server startup.

</details>

**43. What does Jaxb2Marshaller.setContextPath refer to in our example?**

- A. HTTP context root
- B. Java package holding JAXB classes
- C. XML namespace URI

<details>
<summary>Show answer</summary>

**B. Java package holding JAXB classes**

The JAXB context path identifies binding classes.

</details>

**44. Why did we set both marshaller and unmarshaller on WebServiceTemplate?**

- A. To generate WSDL twice
- B. To convert Java request to XML and XML response back to Java
- C. To enable TLS

<details>
<summary>Show answer</summary>

**B. To convert Java request to XML and XML response back to Java**

Both binding directions are needed.

</details>

**45. What does SoapActionCallback do?**

- A. Sets the outgoing SOAPAction
- B. Validates XML against XSD
- C. Creates a Tomcat servlet

<details>
<summary>Show answer</summary>

**A. Sets the outgoing SOAPAction**

It customizes the outbound SOAP message action.

</details>

**46. Why does the missing src/main/xjb message not fail our build?**

- A. External binding files are optional in this lab
- B. Maven ignores all errors
- C. The XSD is generated from Java instead

<details>
<summary>Show answer</summary>

**A. External binding files are optional in this lab**

No external binding customization is required.

</details>

**47. Why clean the Maven target directory after renaming the WSDL?**

- A. To delete source contracts
- B. To remove stale copied resources that may cause duplicate beans
- C. To change the XML namespace

<details>
<summary>Show answer</summary>

**B. To remove stale copied resources that may cause duplicate beans**

A resource rename need not remove the previous copied file.

</details>

**48. Why not enable allow-bean-definition-overriding to fix our collision?**

- A. It always disables Tomcat
- B. One definition may replace the other; both are needed
- C. It invalidates every SOAP request

<details>
<summary>Show answer</summary>

**B. One definition may replace the other; both are needed**

Fix the conflicting names rather than hiding the problem.

</details>

**49. The client prints SOAP Fault received and Maven prints BUILD SUCCESS. Why?**

- A. The SOAP request succeeded
- B. The caught exception did not cause a nonzero process exit
- C. The provider ignored the request

<details>
<summary>Show answer</summary>

**B. The caught exception did not cause a nonzero process exit**

A successful process exit is not the same as a successful business operation.

</details>

**50. A schema-valid account is requested by an unauthorized caller. Which control is missing?**

- A. XJC
- B. Authorization
- C. A namespace prefix

<details>
<summary>Show answer</summary>

**B. Authorization**

Check whether the caller may access the specific account.

</details>

**51. Does runtime XSD validation alone prevent XXE?**

- A. Yes
- B. No

<details>
<summary>Show answer</summary>

**B. No**

XML parser hardening must be addressed separately.

</details>

**52. A network read timeout occurs after submitting a payment. Should the client blindly retry?**

- A. Yes, always
- B. No; consider unknown execution outcome, idempotency and bounded retry policy
- C. Only if the SOAPAction is empty

<details>
<summary>Show answer</summary>

**B. No; consider unknown execution outcome, idempotency and bounded retry policy**

The request may have executed even if its response was lost.

</details>

**53. Which artifacts normally belong in Git?**

- A. Source, contract files and build configuration
- B. target/ and local classpath.txt only
- C. Production credentials and raw logs

<details>
<summary>Show answer</summary>

**A. Source, contract files and build configuration**

Keep reproducible source and contracts, not generated output or secrets.

</details>

**54. What is the best regression test after introducing schema validation?**

- A. Only test invalid data
- B. Only test application startup
- C. Test invalid rejection and valid success

<details>
<summary>Show answer</summary>

**C. Test invalid rejection and valid success**

Security fixes should preserve legitimate behavior.

</details>

**55. The WSDL GET returns 200. Does that establish that the business operation works?**

- A. Yes
- B. No, also invoke the SOAP operation

<details>
<summary>Show answer</summary>

**B. No, also invoke the SOAP operation**

Contract publication is different from execution and runtime binding.

</details>

**56. What does the first request initializing MessageDispatcherServlet demonstrate?**

- A. Lazy servlet initialization in the current configuration
- B. XJC compilation at runtime
- C. A failed Spring context

<details>
<summary>Show answer</summary>

**A. Lazy servlet initialization in the current configuration**

The servlet was initialized on demand in the observed logs.

</details>

**57. Which information should be considered when sanitizing SOAP Faults?**

- A. Only HTTP status
- B. Sensitive values, internal details and what the consumer needs to correct the error
- C. The choice of Java package only

<details>
<summary>Show answer</summary>

**B. Sensitive values, internal details and what the consumer needs to correct the error**

Expose enough useful information without unnecessary sensitive data.

</details>


**Total: 57 MCQs.**

### G. Interview-style revision (short answer)

1. **Explain contract-first SOAP development end to end.** Start from XSD and WSDL, generate Java artifacts, implement provider logic, configure transport and validation, generate/configure consumer independently, test wire compatibility and fault behavior.
2. **Explain global and local schema elements.** Global declarations are direct children of `xs:schema`; local declarations occur within types. Global elements in the target namespace are qualified; the form setting controls local elements.
3. **Explain how a Spring-WS request reaches a Java method.** Tomcat routes the URL to the SOAP servlet, message dispatcher selects an endpoint by payload QName, interceptors validate, adapter unmarshals and invokes the endpoint, response is marshalled to SOAP XML.
4. **How would you migrate an existing JAX-WS provider to Spring-WS?** Inventory contract, security and behavioral requirements; preserve schema and WSDL semantics; implement compatible endpoints; test old consumers, SOAPActions, faults and regressions; manage endpoint routing and rollout. The lab proves a single compatible operation, not a complete production migration.
5. **Why are the four projects independent?** The shared dependency is the wire contract, not provider Java code. Each application generates its own bindings and configures its own framework.
6. **Which aspects of our validation fix require further security review?** Parser hardening, authorization, fault sanitization, sensitive logs, request limits and regression coverage.
7. **Differentiate filters, interceptors and endpoint logic.** Filters handle servlet-level HTTP processing; interceptors handle mapped SOAP messages; endpoint logic implements the business operation.
8. **What would you configure before deploying a SOAP client to production?** TLS, authentication, connection/read timeouts, classified errors, bounded retry and idempotency where needed, observability, contract versioning and secure XML processing.

## 24. What remains after the basic track

Intermediate: SOAP 1.1 vs 1.2, custom business faults, SOAP headers, JAX-WS handlers and Spring-WS interceptors, JAXB customization, timeouts/retries, XXE prevention, automated tests and contract versioning. Advanced: WS-Security, XML signatures/encryption, WS-Addressing, MTOM attachments, advanced enterprise migration and security integration. These have not been implemented in the basic lab.

## Additional references

- [Spring Web Services reference documentation](https://docs.spring.io/spring-ws/reference/)
- [Spring Boot reference documentation](https://docs.spring.io/spring-boot/reference/)
- [MojoHaus JAXB Maven plugin](https://www.mojohaus.org/jaxb2-maven-plugin/)
- [Eclipse JAXB implementation](https://eclipse-ee4j.github.io/jaxb-ri/)
- [Maven lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [MITRE CWE](https://cwe.mitre.org/)

The reference records successful local experiments. It is not a production security certification or a claim that the pinned versions are current or free from vulnerabilities. Reassess dependency versions and configuration for real deployments.
