# XML and XSD — Fundamentals and Hands-on Revision

A standalone offline reference for Java developers working with XML, SOAP, WSDL and enterprise integrations. Examples use fictional banking data and standard example namespaces. No access to a running service is needed for the core exercises.

## Contents

1. [XML basics](#1-xml-basics)
2. [Well-formedness and CLI checks](#2-well-formedness-and-cli-checks)
3. [Namespaces](#3-namespaces)
4. [XSD fundamentals](#4-xsd-fundamentals)
5. [First schema and validation](#5-first-schema-and-validation)
6. [Complete banking contract](#6-complete-banking-contract)
7. [Global and local declarations](#7-global-and-local-declarations)
8. [Namespace qualification in XSD](#8-namespace-qualification-in-xsd)
9. [Types, constraints and cardinality](#9-types-constraints-and-cardinality)
10. [Schema composition and schema locations](#10-schema-composition-and-schema-locations)
11. [Schema compilation and schema for schemas](#11-schema-compilation-and-schema-for-schemas)
12. [SOAP, WSDL and Java runtime validation](#12-soap-wsdl-and-java-runtime-validation)
13. [Common errors and troubleshooting](#13-common-errors-and-troubleshooting)
14. [Revision exercises and answers](#14-revision-exercises-and-answers)
15. [Quick reference](#15-quick-reference)

## 1. XML basics

XML stands for Extensible Markup Language. It represents structured information using named elements, attributes and text. XML is a syntax, not a transport protocol or a programming language. Unlike HTML, an application can define its own vocabulary.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<account status="ACTIVE">
    <accountNumber>000101</accountNumber>
    <balance>5000.00</balance>
    <currency>INR</currency>
</account>
```

| Part | Meaning |
|---|---|
| `<?xml ...?>` | Optional XML declaration; encoding describes the byte encoding |
| `account` | Root element |
| `status="ACTIVE"` | Attribute on the account element |
| `accountNumber` | Child element |
| `000101` | Text content; XML itself does not infer a numeric data type |
| `</account>` | Closing tag |

An element can contain text, child elements, both (mixed content), or neither. `<header/>` and `<header></header>` represent equivalent empty elements. Empty does not necessarily mean null. XML is case-sensitive: `Account` and `account` are different names.

### Special characters, comments and CDATA

| Literal character | XML entity reference |
|---|---|
| `&` | `&amp;` |
| `<` | `&lt;` |
| `>` | `&gt;` (usually optional in text) |
| `"` | `&quot;` (needed inside double-quoted attributes) |
| `'` | `&apos;` (needed inside single-quoted attributes) |

```xml
<message>Balance &lt; 1000 &amp; account active</message>
<!-- An XML comment -->
<expression><![CDATA[a < b && b > c]]></expression>
```

CDATA allows literal markup-like text; it cannot contain the terminating sequence `]]>`. Comments cannot contain `--`. Avoid using DTDs or external entities with untrusted documents; secure parser configuration is a separate concern from schema validation.

## 2. Well-formedness and CLI checks

Well-formed XML follows XML syntax: exactly one document root, matching and correctly nested tags, quoted attribute values, declared namespace prefixes, and properly escaped special characters.

```xml
<!-- Well-formed -->
<account><accountNumber>101</accountNumber></account>
```

```xml
<!-- Not well-formed: mismatched closing tag -->
<account><accountNumber>101</account></accountNumber>
```

Well-formedness says nothing about whether `101` is an allowed account number. Schema validity is an additional check against a particular schema.

### Local lab setup

```bash
mkdir -p ~/xml-xsd-lab
cd ~/xml-xsd-lab
xmllint --version
```

`mkdir -p` creates missing parent directories; `xmllint` is a libxml2 command-line XML tool. If unavailable, install libxml2 through your platform package manager (on macOS, Homebrew provides `brew install libxml2`; its executable may require an explicit path).

Save an XML example as `account.xml`, using any text editor.

```bash
xmllint --noout account.xml
echo $?
xmllint --format account.xml
```

- `--noout`: suppress normal XML document output; diagnostics still appear.
- `--format`: pretty-print XML to standard output without changing the file.
- `echo $?`: show the exit status of the immediately preceding command; zero means success.

## 3. Namespaces

Different XML vocabularies may use the same local name. Namespaces distinguish those vocabularies.

```xml
<document xmlns:bank="http://example.com/banking"
          xmlns:hr="http://example.com/hr">
    <bank:id>000101</bank:id>
    <hr:id>EMP101</hr:id>
</document>
```

An expanded XML name is identified by **namespace URI + local name**. The prefix is merely a scoped alias.

| Expression | Namespace URI | Local name |
|---|---|---|
| `bank:id` | `http://example.com/banking` | `id` |
| `hr:id` | `http://example.com/hr` | `id` |

### Prefix change does not change identity

These two documents have equivalent element names and values:

```xml
<bank:getAccountBalanceRequest xmlns:bank="http://example.com/banking">
    <bank:accountNumber>000101</bank:accountNumber>
</bank:getAccountBalanceRequest>
```

```xml
<b:getAccountBalanceRequest xmlns:b="http://example.com/banking">
    <b:accountNumber>000101</b:accountNumber>
</b:getAccountBalanceRequest>
```

Changing the namespace URI, even while keeping the same prefix, changes the expanded name. Namespace URIs are compared as strings; a trailing slash or different case can matter. A namespace URI need not host a webpage or an XSD. It is an identifier.

### Default namespace and scope

```xml
<getAccountBalanceRequest xmlns="http://example.com/banking">
    <accountNumber>000101</accountNumber>
</getAccountBalanceRequest>
```

This is namespace-equivalent to the two prefixed examples. The default namespace applies to unprefixed element names within its scope, but not unprefixed attributes.

```xml
<account xmlns="http://example.com/banking"
         xmlns:b="http://example.com/banking"
         status="ACTIVE" b:category="SAVINGS">
    <accountNumber>000101</accountNumber>
    <note xmlns="">No namespace here</note>
</account>
```

Here `account` and `accountNumber` are in the banking namespace, `status` has no namespace, `b:category` is in the banking namespace and `note` resets the default namespace. Prefix declarations can also be overridden in nested scope.

### Java packages versus XML namespaces

Java class identity uses Java package/class names (and classloader identity). XML element identity uses namespace/local name. A Java package such as `com.example.consumer.generated` does not have to match the provider package or the XML namespace. JAXB mapping annotations bridge the two worlds.

## 4. XSD fundamentals

XSD stands for XML Schema Definition. It defines which XML documents are acceptable for a vocabulary: element and attribute names, data types, child ordering, occurrence counts and constraints.

XSD is itself written in XML. The namespace `http://www.w3.org/2001/XMLSchema` identifies the schema language vocabulary. `xs` and `xsd` are interchangeable aliases if bound to that same URI.

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="accountNumber" type="xs:string"/>
</xs:schema>
```

- `xs:schema`: document root of this schema.
- `xs:element`: declaration of an allowed instance element.
- `name`: the instance element's local name.
- `type`: reference to an existing type (`xs:string` here).

The schema is a definition, not an instance. An instance is an actual XML document containing data.

## 5. First schema and validation

Save as `account-number.xsd`:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="accountNumber">
        <xs:simpleType>
            <xs:restriction base="xs:string">
                <xs:pattern value="[0-9]{6}"/>
            </xs:restriction>
        </xs:simpleType>
    </xs:element>
</xs:schema>
```

Save as `account-number.xml`:

```xml
<accountNumber>000101</accountNumber>
```

```bash
xmllint --noout account-number.xsd
xmllint --noout --schema account-number.xsd account-number.xml
echo $?
```

`--schema` selects an XSD, compiles it and validates the supplied instance. Expected: `account-number.xml validates`, exit status 0.

Create a separate invalid instance `account-number-invalid.xml`:

```xml
<accountNumber>ABC123</accountNumber>
```

```bash
xmllint --noout account-number-invalid.xml
xmllint --noout --schema account-number.xsd account-number-invalid.xml
echo $?
```

The syntax check passes; schema validation fails (commonly exit 3 in xmllint). `[0-9]{6}` requires six ASCII digits in this XSD pattern. XSD regex syntax differs from Java regex; do not add Java-style `^` and `$` anchors. An account identifier is a string, not a quantity; leading zeros matter.

## 6. Complete banking contract

Save as `banking.xsd`:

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

Save as `banking-request.xml`:

```xml
<bank:getAccountBalanceRequest xmlns:bank="http://example.com/banking">
    <bank:accountNumber>000101</bank:accountNumber>
</bank:getAccountBalanceRequest>
```

Save as `banking-response.xml`:

```xml
<bank:getAccountBalanceResponse xmlns:bank="http://example.com/banking">
    <bank:balance>5000.00</bank:balance>
    <bank:currency>INR</bank:currency>
</bank:getAccountBalanceResponse>
```

```bash
xmllint --noout --schema banking.xsd banking-request.xml
xmllint --noout --schema banking.xsd banking-response.xml
```

Both should validate. `xs:sequence` requires the declared order; exchanging balance and currency fails validation. `xs:decimal` represents decimal numbers, but this schema does not require exactly two fractional digits or constrain currency to approved codes.

## 7. Global and local declarations

Global elements are declared directly inside `xs:schema`. They can be instance document roots and can be referenced from other declarations. Local elements are declared within a complex type and describe children in that context.

In the banking schema, `getAccountBalanceRequest` and `getAccountBalanceResponse` are global; `accountNumber`, `balance` and `currency` are local. An `accountNumber` document alone cannot validate against this banking schema because it has no corresponding global declaration there.

### Named versus anonymous types

The inline `xs:simpleType` in the banking schema is anonymous. A named global type can be reused:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:bank="http://example.com/banking"
           targetNamespace="http://example.com/banking"
           elementFormDefault="qualified">
    <xs:simpleType name="AccountNumberType">
        <xs:restriction base="xs:string">
            <xs:pattern value="[0-9]{6}"/>
        </xs:restriction>
    </xs:simpleType>
    <xs:element name="getAccountBalanceRequest">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="accountNumber" type="bank:AccountNumberType"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

A type defines permitted content; an element declaration associates a name with a type. Declaring a type does not by itself declare an instance element. `type="bank:AccountNumberType"` references a named type; `ref="bank:accountNumber"` would reference a global element declaration, if one exists. These are not interchangeable.

## 8. Namespace qualification in XSD

| Declaration | Meaning |
|---|---|
| `xmlns:xs` | Alias for the XSD language vocabulary |
| `xmlns:bank` | Alias for the banking vocabulary, used in QName references |
| `targetNamespace` | Namespace assigned to global schema components |
| `elementFormDefault="qualified"` | Local element declarations require namespace qualification by default |
| `attributeFormDefault="unqualified"` | Local attributes have no namespace by default (also the default if omitted) |

`xmlns:bank` does not itself assign a target namespace; `targetNamespace` does not itself declare a usable prefix. Both have different jobs.

For the banking schema, all three forms below illustrate the difference:

```xml
<!-- Valid: both names qualified -->
<b:getAccountBalanceRequest xmlns:b="http://example.com/banking">
    <b:accountNumber>000101</b:accountNumber>
</b:getAccountBalanceRequest>
```

```xml
<!-- Valid: default namespace qualifies both -->
<getAccountBalanceRequest xmlns="http://example.com/banking">
    <accountNumber>000101</accountNumber>
</getAccountBalanceRequest>
```

```xml
<!-- Invalid: child has no namespace -->
<b:getAccountBalanceRequest xmlns:b="http://example.com/banking">
    <accountNumber>000101</accountNumber>
</b:getAccountBalanceRequest>
```

If `elementFormDefault` were `unqualified` (the default), the third form would be valid for this structure and the qualified child forms would not, unless a local declaration overrides `form`. Global elements still belong to the target namespace. The rule controls local declarations, not whether prefixes must visibly appear in the instance.

## 9. Types, constraints and cardinality

This section extends the basic banking example for revision.

| Built-in type | Example | Typical use |
|---|---|---|
| `xs:string` | `000101` | Identifiers and text |
| `xs:integer` | `42` | Whole numbers |
| `xs:int` | `42` | Bounded 32-bit signed integer |
| `xs:decimal` | `5000.00` | Exact decimal quantities |
| `xs:boolean` | `true`, `false`, `1`, `0` | Boolean values |
| `xs:date` | `2026-01-01` | Calendar date |
| `xs:dateTime` | `2026-01-01T12:00:00Z` | Date and time |

Simple types describe atomic values, lists or unions and do not themselves permit child elements or attributes. Complex types describe structural content and/or attributes; a complex type can also have simple text content plus attributes.

### Common restriction facets

```xml
<xs:simpleType name="CurrencyType">
    <xs:restriction base="xs:string">
        <xs:enumeration value="INR"/>
        <xs:enumeration value="USD"/>
    </xs:restriction>
</xs:simpleType>
<xs:simpleType name="AmountType">
    <xs:restriction base="xs:decimal">
        <xs:minInclusive value="0"/>
        <xs:totalDigits value="12"/>
        <xs:fractionDigits value="2"/>
    </xs:restriction>
</xs:simpleType>
```

`fractionDigits` limits fractional precision; it does not require exactly two digits in the lexical text. Other facets include `length`, `minLength`, `maxLength`, `pattern`, `minExclusive`, `maxInclusive`, `maxExclusive` and `whiteSpace`, subject to the base type.

### Compositors and occurrence counts

| Construct | Meaning |
|---|---|
| `xs:sequence` | Children appear in declared order |
| `xs:choice` | Select one alternative per occurrence of the choice |
| `xs:all` | Children can occur in any order, subject to XSD version-specific restrictions |
| `minOccurs="0"` | Optional element |
| `maxOccurs="unbounded"` | No schema-defined upper occurrence limit |
| omitted occurrence attributes | Both default to 1 for element particles |

```xml
<xs:sequence>
    <xs:element name="accountNumber" type="xs:string"/>
    <xs:element name="note" type="xs:string" minOccurs="0"/>
    <xs:element name="tag" type="xs:string" minOccurs="0" maxOccurs="unbounded"/>
</xs:sequence>
```

Attributes use `use="required"` or `use="optional"` rather than `minOccurs`. Missing, empty and nil are different: `minOccurs="0"` permits absence; an empty element has empty content; `xsi:nil="true"` requires a declaration with `nillable="true"` and no element/text content.

## 10. Schema composition and schema locations

Large contracts may be split across files.

```xml
<xs:include schemaLocation="common-types.xsd"/>
<xs:import namespace="http://example.com/banking"
           schemaLocation="banking.xsd"/>
```

`include` combines schemas in the same target namespace (or incorporates a schema without a target namespace). `import` references components in a different namespace, or components without a namespace using an import with no namespace attribute. Relative schema locations resolve against the containing document's base URI.

An XML instance may optionally provide a hint:

```xml
<bank:getAccountBalanceRequest
    xmlns:bank="http://example.com/banking"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://example.com/banking banking.xsd">
    <bank:accountNumber>000101</bank:accountNumber>
</bank:getAccountBalanceRequest>
```

`xsi:schemaLocation` contains namespace/location pairs; `xsi:noNamespaceSchemaLocation` is for a schema with no target namespace. These are hints, not commands that force validation. A validator may use an explicitly supplied schema instead, as xmllint does with `--schema`.

Namespace identity and physical location are separate. A namespace URI can stay unchanged while a schema moves from a file to an HTTP address.

## 11. Schema compilation and schema for schemas

There are three separate checks:

1. Parse the XSD as well-formed XML.
2. Compile the schema: resolve imports/types and check XSD component rules.
3. Validate an XML instance against the compiled schema.

The schema language itself has a vocabulary and a schema (often called the schema for schemas). The XSD namespace identifies that vocabulary, not a requirement to download the W3C schema on each validation. A schema processor implements additional semantic rules that cannot all be established by ordinary XML structure checks alone.

Try a broken schema saved as `broken.xsd`:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="accountNumber" type="xs:nonexistentType"/>
</xs:schema>
```

```bash
xmllint --noout broken.xsd
xmllint --noout --schema broken.xsd account-number.xml
```

The first command succeeds; the second fails to compile the schema because the referenced type does not exist. This is different from a valid schema rejecting an invalid instance.

### Java standard validation API

This supplemental example demonstrates schema compilation and instance validation in Java without SOAP or third-party dependencies:

```java
import java.io.File;
import javax.xml.XMLConstants;
import javax.xml.transform.stream.StreamSource;
import javax.xml.validation.SchemaFactory;

public class ValidateXml {
    public static void main(String[] args) throws Exception {
        var factory = SchemaFactory.newInstance(
                XMLConstants.W3C_XML_SCHEMA_NS_URI);
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "");
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
        var schema = factory.newSchema(new File(args[0]));
        var validator = schema.newValidator();
        validator.validate(new StreamSource(new File(args[1])));
        System.out.println("Valid XML");
    }
}
```

Save as `ValidateXml.java`, then run on a modern JDK:

```bash
java ValidateXml.java banking.xsd banking-request.xml
```

This simple example blocks external schema and DTD access; schemas that need external imports require an explicit trusted resolution strategy. Production handling of untrusted XML requires broader parser hardening. `javax.xml.validation` is a Java SE API and retains its `javax` package name; Jakarta JAXB/JAX-WS use `jakarta.xml.bind` and `jakarta.xml.ws` in modern versions.

## 12. SOAP, WSDL and Java runtime validation

SOAP adds an envelope around an application payload. WSDL describes the operations, messages, binding and endpoint; it can import the XSD that defines the payload.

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

Save as `balance-request.xml`. The envelope namespace identifies SOAP 1.1. The banking namespace identifies the payload. The two namespaces serve distinct roles.

```bash
xmllint --noout balance-request.xml
```

This verifies syntax only. The banking XSD declares the banking request and response, not the SOAP `Envelope`; validate the standalone `banking-request.xml` against `banking.xsd`, rather than the whole SOAP document. A SOAP runtime can validate the payload in its envelope context.

Example WSDL fragment (not a complete WSDL):

```xml
<wsdl:types xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
            xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:schema>
        <xs:import namespace="http://example.com/banking"
                   schemaLocation="banking.xsd"/>
    </xs:schema>
</wsdl:types>
```

### What happens in Java?

```text
XML/XSD + WSDL -- wsimport --> Java DTOs and service interface

Incoming SOAP request
    -> SOAP processing
    -> XSD validation (if configured)
    -> JAXB unmarshalling
    -> Java business method
    -> JAXB marshalling
    -> SOAP response
```

JAXB maps XML to/from Java objects. It does not automatically enforce every XSD facet just because Java classes were generated from a schema. A Java String can hold both `000101` and `ABC101`.

In the standalone JAX-WS/Metro lab, inbound validation was enabled explicitly:

```java
import jakarta.xml.ws.Endpoint;
import com.sun.xml.ws.developer.SchemaValidationFeature;

// Within the server startup method, using the existing endpoint implementation:
Endpoint endpoint = Endpoint.create(
        new BankingEndpoint(),
        new SchemaValidationFeature(true, false));
// Associate the service WSDL/XSD metadata before publishing the endpoint.
```

This feature is Metro-specific. The two arguments enable inbound and disable outbound validation respectively. The endpoint setup is a fragment, not a standalone program.

| Experiment | Result |
|---|---|
| Invalid `ABC101`, validation disabled | Service returned its hardcoded balance |
| Invalid `ABC101`, validation enabled | Schema rejection before the business method |
| Valid `000101`, validation enabled | Normal balance response |

With the runtime configured correctly, the invalid request produced HTTP 500 and a SOAP 1.1 `Client` fault. A separate JAXB provider discovery issue occurred when generating faults under Maven Exec; launching the same application with its runtime classpath directly in Java resolved that observed issue. The precise classloader mechanism was not established. See the companion web-services guide for the complete provider and client lab.

### Four different responsibilities

| Check | Example |
|---|---|
| XML syntax | Matching opening and closing tags |
| XSD validation | Account number is six digits |
| Data binding | Account number becomes a Java String |
| Business validation | Account exists and caller may access it |

Schema validation does not replace authorization, business validation, secure XML parsing, or resource limits. Avoid exposing detailed internal validation exceptions and sensitive request values to external clients or logs in production.

## 13. Common errors and troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Opening and ending tag mismatch | Malformed XML | Tag spelling, nesting, case |
| Namespace prefix not defined | Unbound prefix | `xmlns:prefix` in scope |
| No matching global declaration | Incorrect root name or namespace | Global `xs:element` and `targetNamespace` |
| Unexpected child element | Namespace, order or occurrence mismatch | `elementFormDefault`, sequence and cardinality |
| `cvc-pattern-valid` | Pattern facet violation (Java validator terminology) | Value and XSD restriction |
| Type reference cannot be resolved | Schema compilation failure | Named types, QName prefixes, imports |
| Failed to load schema | Missing file or unresolved URI | Relative paths and resolver settings |
| Invalid XML accepted by service | Schema validation may not be enabled | Runtime configuration and actual payload |

Troubleshoot from the outside in:

```bash
# 1. Is the schema syntactically correct XML?
xmllint --noout banking.xsd
# 2. Is the instance syntactically correct XML?
xmllint --noout banking-request.xml
# 3. Can the schema compile and validate the instance?
xmllint --noout --schema banking.xsd banking-request.xml
# 4. Check the immediately preceding command's exit status.
echo $?
```

Common xmllint exit statuses: 0 (success), 1 (unclassified error, often malformed document), 3 (validation error), 5 (schema compilation error). Exact diagnostics can vary with tool version and failure mode; read the error message rather than relying only on the numeric exit code.

## 14. Revision exercises and answers

Try the exercises independently before expanding the answers. Reuse the files from sections 5 and 6. Do not overwrite the working originals: copy them into separate test files first.

| Exercise | Change to make |
|---|---|
| 1 | Change `bank:` to `b:` everywhere, retaining the namespace URI |
| 2 | Retain `bank:` but append a slash to its namespace URI |
| 3 | Remove the prefix from the child `accountNumber`, without adding a default namespace |
| 4 | Rewrite the request using a default namespace |
| 5 | Replace the account number with `ABC123` |
| 6 | Replace the account number with `12345` |
| 7 | Replace the account number with `1234567` |
| 8 | Remove `accountNumber` completely |
| 9 | Swap the order of `balance` and `currency` in the response |
| 10 | Change `balance` to `five thousand` |
| 11 | Validate the whole SOAP envelope directly against `banking.xsd` |
| 12 | Change a schema type to `xs:nonexistentType` and run both XML and schema checks |
| 13 | Try a six-digit account number that may not exist in a real account database |

For each test, predict: (a) XML well-formedness, (b) XSD validity and (c) why.

<details>
<summary>Show answers</summary>

| Exercise | Expected result | Reason |
|---|---|---|
| 1 | Valid | Prefix alias is not namespace identity |
| 2 | Invalid | Namespace URI changed |
| 3 | Invalid | Qualified local child is required |
| 4 | Valid | Default namespace qualifies the elements |
| 5 | Invalid | Letters violate digit pattern |
| 6 | Invalid | Too few digits |
| 7 | Invalid | Too many digits |
| 8 | Invalid | Required child is missing |
| 9 | Invalid | Sequence order is wrong |
| 10 | Invalid | Not a decimal value |
| 11 | Invalid against banking XSD | Envelope is not a declared banking root |
| 12 | XML syntax passes; schema compilation fails | Unknown XSD type |
| 13 | Schema-valid if exactly six digits | Account existence is a business rule |

All changed instances in exercises 1–11 and 13 remain well-formed if edits preserve XML syntax. Exercise 12 changes the schema itself.

</details>

### Conceptual self-check

1. Is `xmlns:bank` the same as `targetNamespace`?
2. Must a namespace URI point to a live web server?
3. Can a schema be well-formed XML yet fail schema compilation?
4. Does a type declaration alone permit an instance root with that name?
5. Is an unprefixed element necessarily outside a namespace?
6. Why use `xs:string` for an account identifier instead of `xs:int`?
7. Does JAXB code generation enforce the pattern at runtime?
8. Does a local WSDL need a live provider to resolve its entirely local XSD imports?

<details>
<summary>Show answers</summary>

1. No. One binds an alias; the other assigns the namespace of schema components.
2. No. Namespace identity is distinct from a physical document location.
3. Yes. Schema component constraints and type resolution are additional checks.
4. No. An element declaration is also needed.
5. No. It may inherit a default namespace.
6. It preserves leading zeros and treats the value as an identifier, not a quantity.
7. No, not automatically; configure runtime validation as needed.
8. No, not in the lab where all contract resources resolve locally. Remote imports would change that.

</details>

## 15. Quick reference

| Term | Remember |
|---|---|
| XML | Syntax for structured information |
| Well-formed | Satisfies XML syntax |
| Schema-valid | Satisfies a selected, successfully compiled schema |
| Namespace | Vocabulary identity |
| Prefix | Scoped namespace alias |
| QName | Qualified name, resolved using namespace context |
| XSD | Schema describing valid XML |
| Global declaration | Direct child of schema, reusable by reference |
| Local declaration | Declared within a type/model context |
| Simple type | Value constraints |
| Complex type | Structural and/or attribute constraints |
| Facet | Constraint on a simple type |
| `targetNamespace` | Namespace of global components |
| `elementFormDefault` | Default namespace requirement for locally declared elements |
| `schemaLocation` | Schema document location or hint, depending on context |
| JAXB | XML/Java data binding |
| WSDL | Web service contract |
| SOAP | Messaging protocol |

### Further reading (optional, not needed for offline exercises)

- W3C XML 1.0: https://www.w3.org/TR/xml/
- Namespaces in XML: https://www.w3.org/TR/xml-names/
- XML Schema Part 0: Primer: https://www.w3.org/TR/xmlschema-0/
- XML Schema Part 1: Structures: https://www.w3.org/TR/xmlschema-1/
- XML Schema Part 2: Datatypes: https://www.w3.org/TR/xmlschema-2/

The exercises focus on XSD 1.0 concepts compatible with the original libxml2/Metro learning lab. Advanced XML processing (XPath, XSLT, StAX/SAX/DOM APIs), XSD 1.1 assertions, schema evolution and production XML security are separate topics.

Companion guide: [Java Web Services — XML, WSDL, SOAP and JAX-WS](../WEB-SERVICES/README.md) (when stored in sibling topic directories).
