# Struts 2 / 6.3 — architecture, labs and CWE remediation

[Master index](../README.md) | [WebLogic](03-weblogic.md) | [Struts 1](04-struts-1.md)

## Scope and evidence

Historical lab: Struts **6.3.0.2**, Java 8, Servlet 3.1, WebLogic 12.2.1.4. Exact corporate patch version unknown. The examples below are consolidated from lessons 7A–7D, with minor editorial improvements. They are not a byte-for-byte export of the local source tree. Basic Action lifecycle, mass assignment (learner confirmed), and authorization (actual HTTP/log evidence) are verified. Later validation, HTTP method and XSS tests are documented with expected results; individual raw outputs were not supplied. Dummy login is intentionally insecure and must remain local. No real banking data or operations.

## 1. Architecture and end-to-end flow

```mermaid
flowchart TD
  A[Browser or curl] --> B[WebLogic context routing]
  B --> C[Filter mapping from web.xml]
  C --> D[StrutsPrepareAndExecuteFilter]
  D --> E[ActionMapper and loaded struts.xml]
  E --> F[ActionProxy / ActionInvocation and Action instance]
  F --> G[Interceptor stack]
  G --> H[Parameter binding and validation]
  H --> I{Errors?}
  I -->|No| J[execute method]
  I -->|Yes| K[input result]
  J --> L[success or error result]
  G --> M[Early security result when denied]
  K --> N[Result configuration lookup]
  L --> N
  M --> N
  N --> O[JSP rendering or redirect or HTTP status]
  O --> P[Unwind interceptors and filters]
  P --> Q[HTTP response]
```

**Deployment time:** Maven reads pom.xml and builds WAR; WebLogic reads WEB-INF/web.xml, initializes the filter; Struts loads default.properties, struts-default.xml and struts.xml from classpath. A bad mapping can prevent the entire filter from initializing. These configuration files normally are not reread from disk for each request.

**Request time:** `curl -i 'http://localhost:7001/struts2-banking/customer.action?id=1001'` uses port 7001, context `/struts2-banking`, namespace `/`, action `customer`, extension `.action`, query parameter `id`. The filter is mapped to `/*`; DefaultActionMapper resolves namespace and action name, then configuration selects class, method and stack. A normal Action instance is created per invocation and placed on ValueStack. ParametersInterceptor calls `setId("1001")`; validation/workflow checks input; `execute()` sets customerName to Alice and returns SUCCESS. Result resolution selects `/WEB-INF/views/customer.jsp`; dispatcher forwards internally, not a new browser request. JSP tag handler evaluates `customerName` against ValueStack using OGNL and invokes getter. JSP emits ordinary HTML. Interceptors unwind; HTTP response returns. Submitting the generated form creates a new request and typically a new Action.

### Four files and their roles

| File | Responsibility |
|---|---|
| web.xml | Maps Servlet filter to requests |
| struts.xml | Action namespace/name/class/method, interceptor selection, Result destinations |
| CustomerAction.java | Input properties, validation, business processing and logical result |
| customer.jsp | HTML rendering, form URL generation and property lookup |
| default.properties | Framework default settings, including action extensions |
| struts-default.xml | Bundled interceptor definitions, stacks, Result types |

### Why `.action` and lowercase `success`?

`<action name="customer" class="...CustomerAction">` defines the logical URL name. It is not inferred from the class in this XML-based lab. `struts.action.extension=action,,` is the bundled default (also supports extensionless mappings under normal configuration). Verify installed version:

```bash
JAR="$HOME/.m2/repository/org/apache/struts/struts2-core/6.3.0.2/struts2-core-6.3.0.2.jar"
unzip -p "$JAR" org/apache/struts2/default.properties | grep '^struts.action.extension'
unzip -p "$JAR" struts-default.xml | less
```

Renaming the mapping to `search` changes endpoint to `/search.action`, not the Java class. Namespace `/admin` produces `/admin/customer.action`; it does not enforce admin access. Overriding `struts.action.extension` to `do` changes the extension; do not change it in the lab. `s:form action="customer"` uses framework URL generation to produce the correct context and extension.

`ActionSupport` implements Action. `Action.SUCCESS = "success"`, ERROR = "error", INPUT = "input", LOGIN = "login", NONE = "none". `return SUCCESS;` equals `return "success";`. `return "SUCCESS";` does not match `<result name="success">` (case-sensitive). Constants are identifiers, not uppercase String values. IntelliJ navigate to declaration: Cmd+B on Mac, Ctrl+B on Windows.

| Scenario | Who returns result | JSP or response |
|---|---|---|
| Valid ID 1001 | execute returns success | customer.jsp, Alice |
| Valid ID 9999 | original execute returns success | customer.jsp, Customer not found |
| Invalid ID ABC | workflow returns input | customer.jsp with errors; execute skipped |
| Hypothetical business error | execute returns ERROR | error.jsp only if error mapping added |
| Unauthorized | custom interceptor returns forbidden | HTTP 403 via httpheader |
| Exception | exception interceptor if mapped | configured error result |

Logical result strings are not HTTP status codes. INPUT may render a form with HTTP 200; ERROR does not automatically mean 500. A missing result may cause a configuration/runtime error. The hypothetical error mapping is not required in current lab.

### Comparisons

| Responsibility | Struts 1 | Struts 2 | Spring MVC |
|---|---|---|---|
| Entry point | ActionServlet | Struts filter | DispatcherServlet |
| Mapping | struts-config.xml | struts.xml | request mapping annotations/config |
| Handler | Action | Action | Controller |
| Input | ActionForm | properties/model | arguments and binding |
| Handler lifecycle | shared Action | ordinarily per invocation | ordinarily singleton controller |
| Cross-cutting | RequestProcessor | interceptors | MVC interceptors/filters |
| Return | ActionForward | String result | view name or response |
| View data | form/request attributes | ValueStack | Model |

## 2. Build the base app (7A)

**Do:** create minimum files, compile and deploy. **Do not:** expose ports publicly. **Stop:** Alice/Bob responses and lifecycle logs.

```bash
cd ~/legacy-java-lab
mkdir -p struts2-banking-app/src/main/{java/com/example/banking/action,resources,webapp/WEB-INF/views}
cd struts2-banking-app
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)
export PATH="$JAVA_HOME/bin:$PATH"
mvn -version
```

`pom.xml`:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example.banking</groupId>
  <artifactId>struts2-banking-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>war</packaging>
  <properties>
    <maven.compiler.release>8</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <struts.version>6.3.0.2</struts.version>
  </properties>
  <dependencies>
    <dependency><groupId>org.apache.struts</groupId><artifactId>struts2-core</artifactId><version>${struts.version}</version></dependency>
    <dependency><groupId>javax.servlet</groupId><artifactId>javax.servlet-api</artifactId><version>3.1.0</version><scope>provided</scope></dependency>
  </dependencies>
  <build><finalName>struts2-banking</finalName><plugins>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-compiler-plugin</artifactId><version>3.14.1</version></plugin>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-war-plugin</artifactId><version>3.4.0</version></plugin>
  </plugins></build>
</project>
```

`src/main/webapp/WEB-INF/web.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" version="3.1">
  <display-name>Struts 2 Banking</display-name>
  <filter><filter-name>struts2</filter-name><filter-class>org.apache.struts2.dispatcher.filter.StrutsPrepareAndExecuteFilter</filter-class></filter>
  <filter-mapping><filter-name>struts2</filter-name><url-pattern>/*</url-pattern></filter-mapping>
</web-app>
```

`src/main/resources/struts.xml` (initial version):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE struts PUBLIC "-//Apache Software Foundation//DTD Struts Configuration 6.0//EN" "https://struts.apache.org/dtds/struts-6.0.dtd">
<struts>
  <constant name="struts.devMode" value="false"/>
  <package name="banking" namespace="/" extends="struts-default">
    <action name="customer" class="com.example.banking.action.CustomerAction" method="execute">
      <result name="success">/WEB-INF/views/customer.jsp</result>
    </action>
  </package>
</struts>
```

`src/main/java/com/example/banking/action/CustomerAction.java`:

```java
package com.example.banking.action;
import com.opensymphony.xwork2.ActionSupport;
public class CustomerAction extends ActionSupport {
    private String id;
    private String customerName;
    public CustomerAction() {
        System.out.println("CustomerAction instance: " + System.identityHashCode(this));
    }
    public void setId(String id) { System.out.println("setId() invoked"); this.id = id; }
    public String getId() { return id; }
    public String getCustomerName() { return customerName; }
    @Override public String execute() {
        System.out.println("CustomerAction.execute() invoked");
        if ("1001".equals(id)) customerName = "Alice";
        else if ("1002".equals(id)) customerName = "Bob";
        else customerName = "Customer not found";
        return SUCCESS;
    }
}
```

`src/main/webapp/WEB-INF/views/customer.jsp`:

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<%@ taglib prefix="s" uri="/struts-tags" %>
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8"><title>Struts 2 Banking</title></head>
<body><h1>Struts 2 Customer Search</h1>
<s:form action="customer" method="get">
  <s:textfield name="id" label="Customer ID"/>
  <s:submit value="Search"/>
</s:form>
<hr><p>Customer: <s:property value="customerName" escapeHtml="true"/></p>
</body></html>
```

### Repeatable deployment workflow

```bash
xmllint --noout src/main/resources/struts.xml
xmllint --noout src/main/webapp/WEB-INF/web.xml
mvn clean package
jar tf target/struts2-banking.war | grep -E 'struts.xml|web.xml|CustomerAction|struts2-core|ognl'
docker ps --filter name=weblogic-lab
# If stopped: docker start weblogic-lab; check RUNNING in logs.
docker cp target/struts2-banking.war weblogic-lab:/tmp/deployments/struts2-banking.war
```

Console https://localhost:9002/console → Deployments → Install (first time) or Update (later) → select WAR → AdminServer → Finish → Active. Copy alone is not redeployment. `provided` means container supplies API; don't bundle Servlet API. struts.xml is packaged in WEB-INF/classes, not directly WEB-INF.

```bash
for id in 1001 1002 9999; do
  curl -s -o /dev/null -w 'HTTP %{http_code}\n' "http://localhost:7001/struts2-banking/customer.action?id=$id"
done
docker logs --tail 150 weblogic-lab 2>&1 | grep -E 'CustomerAction|setId'
```

Actual logs: distinct identity hashes 905254795, 1488470950, 485286855, etc.; each followed by setId() and execute(). Different hashes are evidence of separate objects, not a uniqueness guarantee. Shell loop must use same variable name (`for id ... $id`, not `for i ... $id`). `-s` silent, `-o /dev/null` discards body, `-w` prints status.

## 3. Interceptors and lifecycle

Servlet filter `chain.doFilter(req,res)` vs Struts interceptor `invocation.invoke()`. Filter applies to mapped requests; interceptor applies to Action invocation. Interceptors normally shared; Action normally new per invocation (custom factories/Spring scopes can alter this). `init()`, `intercept()`, `destroy()`. `try/finally` for after processing. Returning a result without invoke short-circuits business execution. Result rendering usually occurs before the delegated invocation returns.

| Built-in | Purpose |
|---|---|
| params | Parameter binding |
| prepare | Preparation |
| modelDriven | Push model onto stack |
| servletConfig | Servlet context interfaces |
| conversionError | Conversion failures |
| validation | Declarative validation |
| workflow | Programmatic validation and error checking in this generation |
| exception | Exception mappings |
| token | Token validation, duplicate submission |
| fileUpload | Legacy upload processing in 6.3 |

Inspect actual defaultStack in installed JAR; do not assume current documentation matches historical release. Action-specific interceptor-ref can replace inherited default. A missing authorization interceptor is a finding only if equivalent checks elsewhere are absent. Shared mutable interceptor fields cause possible race conditions/CWE-362 and wrong-session exposure/CWE-488. Use method-local values, not shared request-specific state. A mutable ordinary Action field alone is not proof of a race.

## 4. OGNL, ValueStack and mass assignment (7B)

OGNL = Object-Graph Navigation Language. `customer.address.city` corresponds to getters; `customers[0].name` collection access; `#session`, `#request`, `#application`, `#parameters` context access (subject to restrictions). `%{...}` explicit evaluation in applicable tag attributes. ValueStack resolves properties top down. ActionContext contains invocation context; ActionInvocation coordinates chain; ActionProxy represents invocation; ActionSupport supplies errors and logical result constants. JSP EL `${...}`, Spring SpEL `#{...}`, XPath `/customer/name` are distinct languages.

Create `src/main/java/com/example/banking/model/Customer.java`:

```java
package com.example.banking.model;
public class Customer {
    private String id, name, city;
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getCity() { return city; }
    public void setCity(String city) { this.city = city; }
}
```

`action/ProfileAction.java` (intentionally vulnerable lab baseline):

```java
package com.example.banking.action;
import com.opensymphony.xwork2.ActionSupport;
import com.example.banking.model.Customer;
public class ProfileAction extends ActionSupport {
    private final Customer customer = new Customer();
    private boolean approved = false;
    public Customer getCustomer() { return customer; }
    public boolean isApproved() { return approved; }
    public void setApproved(boolean approved) { this.approved = approved; }
    @Override public String execute() { return SUCCESS; }
}
```

Add inside package:

```xml
<action name="profile" class="com.example.banking.action.ProfileAction">
  <result name="success">/WEB-INF/views/profile.jsp</result>
</action>
```

`WEB-INF/views/profile.jsp`:

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<%@ taglib prefix="s" uri="/struts-tags" %>
<!DOCTYPE html><html><head><title>Customer Profile</title></head><body>
<h1>Customer Profile</h1>
<s:form action="profile" method="post">
 <s:textfield name="customer.id" label="Customer ID"/>
 <s:textfield name="customer.name" label="Customer Name"/>
 <s:textfield name="customer.city" label="City"/>
 <s:submit value="Submit"/>
</s:form><hr>
<p>ID: <s:property value="customer.id"/></p>
<p>Name: <s:property value="customer.name"/></p>
<p>City: <s:property value="customer.city"/></p>
<p>Approved: <s:property value="approved"/></p>
</body></html>
```

Build/redeploy. `customer.name` parameter navigates getCustomer() → setName(); a getter exposing a mutable nested object is sufficient for this pattern, no setCustomer needed.

```bash
curl -s --data-urlencode 'customer.id=1001' --data-urlencode 'customer.name=Alice' --data-urlencode 'customer.city=Delhi' http://localhost:7001/struts2-banking/profile.action
curl -s --data-urlencode 'customer.id=1001' --data-urlencode 'customer.name=Alice' --data-urlencode 'customer.city=Delhi' --data-urlencode 'approved=true' http://localhost:7001/struts2-banking/profile.action | grep 'Approved:'
```

Before: approved=true accepted; after removing setApproved, rebuild/redeploy and repeat: approved remains false (learner confirmed both). Verify all legitimate fields still work. This is CWE-915: mass assignment/over-posting/unsafe autobinding. No actual privileged operation in this example. Production state must come from a trusted service. Alternatives: dedicated input DTO, narrow parameter allowlists, separate models, authorization. Example `params.acceptParamNames` inside defaultStack ref: `^customer\.(id|name|city)$`; inspect version-specific restrictions and avoid weakening framework defaults. Hidden form fields are not security controls.

ModelDriven recognition: `implements ModelDriven<Customer>` and `getModel()` returning customer; interceptor pushes model onto ValueStack, allowing `name` instead of `customer.name`. Large mutable domain objects expose more potential writable paths.

### CWE-917 — expression injection vs CWE-915 vs XSS

- Mass assignment: unwanted writable property changes on server.
- Expression injection: untrusted text evaluated as expression on server, e.g. `valueStack.findValue(untrustedExpression)`; replace with fixed getters or switch on explicitly allowed field identifiers.
- XSS: untrusted data interpreted as browser markup/script; contextual output encoding and safe sinks.

Search `findValue`, `setValue`, `Ognl.getValue`, `Ognl.setValue`, `%{`, `getText`, `getValueStack`. A developer-defined expression is not inherently vulnerable. Forced/double evaluation, dynamic expression interpreter and OGNL injection are scanner aliases. HTML escaping alone does not fix expression injection.

## 5. Authorization lab (7C.1)

**Local dummy login only.** No password verification; anyone can choose either simulated identity. Do not expose outside localhost. Guest should receive 401, CUSTOMER 403, APPROVER 200. Before installing interceptor, dummy approval is unprotected.

`action/DemoLoginAction.java`:

```java
package com.example.banking.action;
import com.opensymphony.xwork2.ActionSupport;
import org.apache.struts2.ServletActionContext;
import javax.servlet.http.*;
public class DemoLoginAction extends ActionSupport {
    private String user;
    public void setUser(String user) { this.user = user; }
    @Override public String execute() {
        String role;
        if ("alice".equals(user)) role = "CUSTOMER";
        else if ("bob".equals(user)) role = "APPROVER";
        else return ERROR;
        HttpServletRequest request = ServletActionContext.getRequest();
        HttpSession old = request.getSession(false);
        if (old != null) old.invalidate();
        HttpSession session = request.getSession(true);
        session.setAttribute("username", user);
        session.setAttribute("role", role);
        return SUCCESS;
    }
}
```

`action/ApprovePaymentAction.java`:

```java
package com.example.banking.action;
import com.opensymphony.xwork2.ActionSupport;
public class ApprovePaymentAction extends ActionSupport {
    private String message;
    public String getMessage() { return message; }
    @Override public String execute() {
        System.out.println("[BUSINESS] ApprovePaymentAction executed");
        message = "Demo payment approval successful";
        return SUCCESS;
    }
}
```

`WEB-INF/views/approval.jsp`:

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<%@ taglib prefix="s" uri="/struts-tags" %>
<!DOCTYPE html><html><head><title>Payment Approval</title></head>
<body><h1>Payment Approval</h1><p><s:property value="message"/></p></body></html>
```

Add mappings in package (initial vulnerable baseline):

```xml
<action name="demoLogin" class="com.example.banking.action.DemoLoginAction">
  <result name="success" type="httpheader"><param name="status">200</param></result>
  <result name="error" type="httpheader"><param name="status">401</param></result>
</action>
<action name="approvePayment" class="com.example.banking.action.ApprovePaymentAction">
  <result name="success">/WEB-INF/views/approval.jsp</result>
</action>
```

Build/deploy, `curl -i -X POST http://localhost:7001/struts2-banking/approvePayment.action` should show 200 before fix. Baseline was taught; raw before-fix output was not supplied.

`src/main/java/com/example/banking/interceptor/AuthorizationInterceptor.java`:

```java
package com.example.banking.interceptor;
import com.opensymphony.xwork2.ActionInvocation;
import com.opensymphony.xwork2.interceptor.AbstractInterceptor;
import org.apache.struts2.ServletActionContext;
import javax.servlet.http.*;
public class AuthorizationInterceptor extends AbstractInterceptor {
    @Override public String intercept(ActionInvocation invocation) throws Exception {
        System.out.println("[AUTH] Before Action");
        HttpSession session = ServletActionContext.getRequest().getSession(false);
        if (session == null || session.getAttribute("username") == null) {
            System.out.println("[AUTH] Authentication required");
            return "unauthenticated";
        }
        if (!"APPROVER".equals(session.getAttribute("role"))) {
            System.out.println("[AUTH] Permission denied");
            return "forbidden";
        }
        System.out.println("[AUTH] Permission granted");
        try { return invocation.invoke(); }
        finally { System.out.println("[AUTH] After invocation"); }
    }
}
```

Before action mappings in package:

```xml
<interceptors>
  <interceptor name="authorization" class="com.example.banking.interceptor.AuthorizationInterceptor"/>
  <interceptor-stack name="securedStack">
    <interceptor-ref name="authorization"/>
    <interceptor-ref name="defaultStack"/>
  </interceptor-stack>
</interceptors>
```

Replace approval mapping:

```xml
<action name="approvePayment" class="com.example.banking.action.ApprovePaymentAction">
  <interceptor-ref name="securedStack"/>
  <result name="success">/WEB-INF/views/approval.jsp</result>
  <result name="unauthenticated" type="httpheader"><param name="status">401</param></result>
  <result name="forbidden" type="httpheader"><param name="status">403</param></result>
</action>
```

Rebuild/redeploy. Test using private temporary cookie jars, never commit or share cookie values:

```bash
BASE=http://localhost:7001/struts2-banking
COOKIE_DIR=$(mktemp -d)
curl -i -X POST "$BASE/approvePayment.action"
for user in alice bob; do
  curl -s -o /dev/null -w 'Login HTTP %{http_code}\n' -c "$COOKIE_DIR/$user.cookies" --data-urlencode "user=$user" "$BASE/demoLogin.action"
  curl -s -o /dev/null -w 'Approval HTTP %{http_code}\n' -b "$COOKIE_DIR/$user.cookies" -X POST "$BASE/approvePayment.action"
done
docker logs --since 10m weblogic-lab 2>&1 | grep -E '\[AUTH\]|\[BUSINESS\]'
curl -i "$BASE/customer.action?id=1001"
rm -f "$COOKIE_DIR/alice.cookies" "$COOKIE_DIR/bob.cookies"
rmdir "$COOKIE_DIR"
```

Actual Dec 6 results: guest 401, Alice login 200/approval 403, Bob login 200/approval 200 with success page; existing customer 200/Alice. Log excerpt:

```text
[AUTH] Before Action
[AUTH] Permission denied
[AUTH] Before Action
[AUTH] Permission granted
[BUSINESS] ApprovePaymentAction executed
[AUTH] After invocation
```

Guest fell outside 10-minute log window. Profile regression not separately shown. In production 401 requires an applicable WWW-Authenticate challenge; this is a status-only dummy exercise.

Security review: CWE-306 missing authentication; CWE-862 missing authorization; CWE-863 incorrect authorization; CWE-639 user-controlled resource key (IDOR/BOLA). RBAC checks function privileges but not ownership. Horizontal escalation = another user's resources; vertical = more privileged operations. Check before invoke, never after. Server-side identity, not request role or hidden field. Preserve defaultStack when adding interceptors. UI-only restriction not enough (CWE-602 where server relies on client controls). Check alternate mappings and service/EJB authorization. `getSession(false)` does not create a session. Fresh session at login or `changeSessionId()` mitigates fixation (CWE-384).

### Actual response observations

- `JSESSIONID` HttpOnly, Path=/; Secure and explicit SameSite absent on local HTTP. Not proof of production vulnerability. Cookie path is not a security boundary.
- Form action contained `;jsessionid=...` (URL rewriting). Potential leakage through logs/history/referrers. Path parameter is not query string; CWE-598 not exact here; investigate CWE-200/522 as appropriate.
- Allowed responses had COOP same-origin, COEP-Report-Only require-corp, CSP-Report-Only (nonce, strict-dynamic, object-src none, base-uri none), Vary Sec-Fetch headers. Denied responses lacked these. Likely early authorization return before defaultStack; inspect actual interceptors to confirm. Report-only does not enforce policy. CSP is defence in depth, not encoding replacement.

## 6. Validation, workflow and HTTP methods (7C.2)

Add to CustomerAction:

```java
@Override public void validate() {
    System.out.println("[VALIDATION] CustomerAction.validate() invoked");
    if (id == null || !id.matches("[0-9]{4}"))
        addFieldError("id", "Customer ID must contain exactly four digits");
}
```

Add customer mapping `<result name="input">/WEB-INF/views/customer.jsp</result>` and JSP `<s:actionerror/><s:fielderror/>` after heading. Theme may already render field errors. Rebuild/deploy.

```bash
for id in 1001 1002 9999 ABC 12345 ''; do
  echo "Testing [$id]"
  curl -sG --data-urlencode "id=$id" http://localhost:7001/struts2-banking/customer.action | grep -E 'Customer:|exactly four digits'
done
docker logs --since 5m weblogic-lab 2>&1 | grep -E 'CustomerAction|setId|VALIDATION'
```

Expected valid 1001/1002/9999 execute; 9999 not found (format vs business validity). ABC/12345/empty → input, no execute. `-G` uses query string. Logical input result typically HTTP 200 when displaying form. Workflow checks errors and may short circuit. Programmatic validate() in workflow in this version; declarative validation interceptor evaluates XML/annotation rules. Inspect bundled configuration and source for exact ordering.

XML recognition: `src/main/resources/com/example/banking/action/CustomerAction-validation.xml` alongside Action on classpath. Example (not added to lab):

```xml
<!DOCTYPE validators PUBLIC "-//Apache Struts//XWork Validator 1.0.3//EN" "https://struts.apache.org/dtds/xwork-validator-1.0.3.dtd">
<validators><field name="id">
  <field-validator type="requiredstring"><message>Customer ID required</message></field-validator>
  <field-validator type="regex"><param name="regex">[0-9]{4}</param><message>Four digits required</message></field-validator>
</field></validators>
```

Other validators: required, stringlength, int, double, email, url, fieldexpression, expression; annotation example @RequiredStringValidator. URL format does not prevent SSRF. `validation.excludeMethods`, `workflow.excludeMethods`, includeMethods refer to Java Action methods, not HTTP verbs. Investigate missing workflow and sensitive method exclusions. Strict Method Invocation restricts Java methods; `strict-method-invocation="true"`, `<allowed-methods>view</allowed-methods>` (inherited global methods also matter). DMI historical `payment!approve.action`; prefer `struts.enable.DynamicMethodInvocation=false` unless necessary. SMI ≠ HTTP method restriction ≠ authorization ≠ CSRF.

### HTTP method interceptor

Before fix, simulated Bob GET may execute dummy approval. Add `interceptor/PostOnlyInterceptor.java`:

```java
package com.example.banking.interceptor;
import com.opensymphony.xwork2.ActionInvocation;
import com.opensymphony.xwork2.interceptor.AbstractInterceptor;
import org.apache.struts2.ServletActionContext;
public class PostOnlyInterceptor extends AbstractInterceptor {
    @Override public String intercept(ActionInvocation invocation) throws Exception {
        if (!"POST".equals(ServletActionContext.getRequest().getMethod())) {
            ServletActionContext.getResponse().setHeader("Allow", "POST");
            System.out.println("[METHOD] Request method rejected");
            return "methodNotAllowed";
        }
        return invocation.invoke();
    }
}
```

Final interceptors block (register individual interceptors before stacks):

```xml
<interceptors>
  <interceptor name="authorization" class="com.example.banking.interceptor.AuthorizationInterceptor"/>
  <interceptor name="postOnly" class="com.example.banking.interceptor.PostOnlyInterceptor"/>
  <interceptor-stack name="securedStack">
    <interceptor-ref name="authorization"/><interceptor-ref name="defaultStack"/>
  </interceptor-stack>
  <interceptor-stack name="securedPostStack">
    <interceptor-ref name="postOnly"/><interceptor-ref name="securedStack"/>
  </interceptor-stack>
</interceptors>
```

Change approval ref to securedPostStack; add `<result name="methodNotAllowed" type="httpheader"><param name="status">405</param></result>`. Keep other results. Redeploy, create fresh session:

```bash
BASE=http://localhost:7001/struts2-banking
COOKIE_DIR=$(mktemp -d)
curl -s -c "$COOKIE_DIR/bob.cookies" --data-urlencode 'user=bob' "$BASE/demoLogin.action"
for method in GET PUT DELETE POST; do
  echo "$method"
  curl -s -o /dev/null -w 'HTTP %{http_code}\n' -b "$COOKIE_DIR/bob.cookies" -X "$method" "$BASE/approvePayment.action"
done
curl -i -X POST "$BASE/approvePayment.action"
docker logs --since 5m weblogic-lab 2>&1 | grep -E '\[METHOD\]|\[AUTH\]|\[BUSINESS\]'
rm -f "$COOKIE_DIR/bob.cookies"; rmdir "$COOKIE_DIR"
```

Expected 405/405/405/200, guest POST 401; retest Alice POST 403. Method-first ordering yields 405 even for guest non-POST. Verify no business execution for denied calls and normal customer/profile still work. POST alone does not prevent CSRF. Dummy login remains insecure; not production-ready.

CWE-117 log injection: parameterized logging alone doesn't neutralize CR/LF. Use appropriate log encoder/structured logging, or for simple text `id.replace("\r", "\\r").replace("\n", "\\n")`; avoid sensitive data. Validation after logging doesn't protect earlier sink. Validation accepts/rejects; normalization canonicalizes; sanitization removes disallowed content; encoding matches output context; parameterization separates instructions from data; authorization checks permissions.

## 7. JSP tags and remaining patterns (7D)

Taglib `<%@ taglib prefix="s" uri="/struts-tags" %>`. `s:property` HTML escaping defaults true; `s:textfield`, `s:form`, `s:submit`, `s:hidden`, `s:password`, `s:select` generate HTML; `s:if`/`s:else` conditional rendering; `s:iterator` pushes current item on ValueStack; `s:url`/`s:a` URL generation; `s:token` token generation; `s:set`, `s:push`, `s:text`, `s:debug` expression/message/debugging surfaces. Hidden fields and UI conditions do not authorize.

### CWE-79 safe local markup demonstration

In profile.jsp set `<s:property value="customer.name" escapeHtml="false"/>` in Name paragraph, build/redeploy. Submit harmless markup:

```bash
curl -s --data-urlencode 'customer.id=1001' --data-urlencode 'customer.name=<b>Alice</b>' --data-urlencode 'customer.city=Delhi' http://localhost:7001/struts2-banking/profile.action | grep 'Name:'
```

Expected raw `<b>Alice</b>`; restore `escapeHtml="true"` (or omit), rebuild/redeploy, expected `&lt;b&gt;Alice&lt;/b&gt;`. Verify Alice, Alice & Bob, O'Connor still display correctly. This proves markup injection if reproduced, not script execution. If JSP split across lines, inspect full response rather than grep. No executable payload needed.

HTML body escaping does not generally secure JS/URL/CSS contexts. Prefer `<span id="customerName"><s:property value="customer.name"/></span>` then `document.getElementById("customerName").textContent` rather than inserting untrusted value into script. For URL validate scheme/destination and encode for attribute context; CSS use predefined classes/allowlisted colours. jQuery `.text(value)` rather than `.html(value)` for plain text.

### Open redirect CWE-601

Investigate `<result type="redirect">${returnUrl}</result>` if returnUrl is user-controlled, or sendRedirect/nextUrl. Prefer fixed result names selected by allowlisted identifiers, e.g. profile → `<result name="profile" type="redirectAction">profile</result>`, home → customer. Validate destination, not just HTML encoding. redirect creates new browser request; dispatcher is internal forward. Other result types stream (file/content), httpheader (status), redirectAction.

### Error disclosure CWE-209 / sensitive logging CWE-532

Avoid rendering exception or exceptionStack to users. Exception interceptor + `<global-results>` and `<global-exception-mappings>` maps exceptions to generic error JSP with appropriate status. Protected logs with correlation ID, no credentials/tokens. `struts.devMode=false`, don't expose debug tags. Oracle DMS ECID can correlate requests. Generic errors do not prove absence of sensitive logs.

### CSRF CWE-352

`<s:form action="approvePayment" method="post"><s:token/>...</s:form>` generates token fields; must validate server-side. Recognition example stack postOnly → authorization → token → defaultStack; configure `invalid.token` result (e.g. httpheader 403). Validate effective session binding, unpredictability, coverage and token lifecycle. Token interceptor commonly prevents duplicate submissions; evaluate actual CSRF suitability. Not implemented in current lab. POST, hidden token, HttpOnly, or role checks alone do not prevent CSRF.

## 8. Troubleshooting and actual evidence

| Symptom | Root cause / response |
|---|---|
| Both customer and profile returned 404 after update | Struts dispatcher init failed; one incorrect Action mapping blocked entire app |
| `Action class [com.example.banking.ProfileAction] not found` at struts.xml:17:74 | Correct FQCN to `com.example.banking.action.ProfileAction`; compare package and jar tf |
| `Could not load user defined filter` / `Unable to load configuration` | Downstream errors from incorrect mapping, not missing filter dependency |
| Log4j2 StatusLogger missing implementation; using SimpleLogger | Separate logging issue; not root cause; no unrelated dependency changes |
| docker cp target/struts-banking.war no such file | Actual filename struts2-banking.war |
| XML declaration error (Struts 1) | Check declaration at first line, xmllint; deployment verification pending |
| BUILD SUCCESS but runtime error | Maven compiles Java; it doesn't resolve every XML class reference |

```bash
jar tf target/struts2-banking.war | grep -E 'ProfileAction|CustomerAction|struts.xml|profile.jsp'
unzip -p target/struts2-banking.war WEB-INF/classes/struts.xml
xmllint --noout src/main/resources/struts.xml
docker logs --tail 300 weblogic-lab 2>&1 | grep -iE 'error|exception|failed|caused by|struts|deploy'
```

Check console Active/Health OK; Prepared → Start servicing all requests. Check old legacy-banking endpoint separately to distinguish container failure. Copying a WAR alone isn't Update. Read root `Caused by`, not just first ERROR. Regression all affected mappings.

## 9. Scanner clues / code-to-fix index

| CWE | Search clues | Fix direction |
|---|---|---|
| 20 | validate, workflow, excludeMethods | server validation before use |
| 79 | escapeHtml=false, innerHTML, .html | context-aware encoding / safe DOM sinks |
| 89 | concatenated SQL | PreparedStatement |
| 117 | log forging, CRLF, logger | neutralize output, structured encoding |
| 209 | exceptionStack, devMode | generic response, protected diagnostics |
| 295 | trust-all, hostname verifier | proper TLS identity checks |
| 306 | missing authentication | verified identity |
| 327 | DES/DESede | approved modern crypto, migration plan |
| 352 | token, missing CSRF | server token validation and coverage |
| 362/488 | race, shared mutable state, cross-user leakage | request-local state, lifecycle analysis |
| 384 | session fixation | rotate identifier after auth |
| 434 | fileUpload | restrict type/size/name/storage, safe access |
| 532 | tokens/passwords in logs | redact or omit |
| 601 | redirect, returnUrl | fixed destinations |
| 613 | insufficient session expiration | appropriate idle/absolute limits, logout |
| 614 | Secure cookie absent in HTTPS | set Secure in TLS deployment |
| 639 | IDOR/BOLA, user-controlled ID | resource permission checks |
| 862/863 | missing/incorrect authorization, BFLA | trusted checks before operation |
| 915 | over-posting, autobinding | DTO/allowlist/remove writable privileged fields |
| 917 | OGNL, forced/double evaluation | fixed expressions, no untrusted expression execution |
| 918 | SSRF, server URL fetch | destination allowlist and network controls |
| 1004 | HttpOnly absent | HttpOnly session cookie |
| 1275 | SameSite | appropriate cookie policy |
| 1021 | clickjacking | frame-ancestors / X-Frame-Options |

```bash
grep -RnE 'interceptor-ref|excludeMethods|allowed-methods|devMode|DynamicMethodInvocation|acceptParamNames|excludeParams' src/main/resources
grep -RnE 'escapeHtml|s:property|s:hidden|s:token|exceptionStack|s:debug' src/main/webapp
grep -RnE 'ServletActionContext|ActionContext|extends ActionSupport|findValue|setValue|extends AbstractInterceptor' src/main/java
```

Search clues are not findings. Confirm actual data flow, effective inherited config, runtime lifecycle, permission checks, impact and regression. Inspect web.xml, weblogic.xml, included struts XML files and properties. In a shared interceptor, method-local request values are appropriate; normal Action mutable fields alone aren't proof of race. HTML escaping is not SQL/OGNL fix; POST isn't CSRF; validation isn't authorization; parameterized logging isn't necessarily log neutralization.

## 10. References

- [Apache Struts documentation](https://struts.apache.org/)
- [Core developers guide](https://struts.apache.org/core-developers/)
- [Tag developers guide](https://struts.apache.org/tag-developers/)
- [Security guidance](https://struts.apache.org/security/)
- [MITRE CWE](https://cwe.mitre.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

Documentation may describe newer versions. Installed 6.3.0.2 JAR is the authoritative local configuration for our lab; verify any proposed production change against corporate version.

## 11. Cumulative MCQs (answer-first)

All 50 questions from the five main Struts quizzes are represented below, compactly reworded, plus six new end-to-end questions. Choose before opening each answer. Earlier non-Struts quizzes are summarized in their own guides, not reproduced verbatim.

### 7A — architecture and interceptors

**1. Struts 2 front controller?**

- A. `ActionServlet`
- B. `DispatcherServlet`
- C. `StrutsPrepareAndExecuteFilter`
- D. `CustomerAction`

<details>
<summary>Answer</summary>

**C. StrutsPrepareAndExecuteFilter** — Filter prepares and executes Action requests.

</details>

**2. Which component populates writable properties from HTTP parameters?**

- A. `ParametersInterceptor`
- B. `JSP compiler`
- C. `Node Manager`
- D. `ActionForward`

<details>
<summary>Answer</summary>

**A. ParametersInterceptor** — Binding is subject to framework restrictions.

</details>

**3. Normal Action and interceptor lifecycles?**

- A. `Both request scoped`
- B. `Both singleton`
- C. `Action shared, interceptor request scoped`
- D. `Action per invocation, interceptor shared`

<details>
<summary>Answer</summary>

**D. Action per invocation, interceptor shared** — Custom factories can change Action lifecycle.

</details>

**4. Purpose of invocation.invoke()?**

- A. `Create domain`
- B. `Continue invocation chain`
- C. `Compile JSP`
- D. `Invalidate session`

<details>
<summary>Answer</summary>

**B. Continue invocation chain** — Delegates to remaining interceptors, Action and Result.

</details>

**5. Admin Action selects defaultStack instead of securedStack. Investigate?**

- A. `CSS`
- B. `SQL syntax`
- C. `Omitted authorization controls`
- D. `JDK vendor`

<details>
<summary>Answer</summary>

**C. Omitted authorization controls** — Check other effective security controls too.

</details>

**6. What does SUCCESS mean?**

- A. `Logical result name`
- B. `Automatic 200`
- C. `Automatic commit`
- D. `New session`

<details>
<summary>Answer</summary>

**A. Logical result name** — Result configuration maps the string.

</details>

**7. Sensitive cookie in HTTPS without Secure?**

- A. `CWE-1004`
- B. `CWE-295`
- C. `CWE-79`
- D. `CWE-614`

<details>
<summary>Answer</summary>

**D. CWE-614** — 614 Secure; 1004 HttpOnly.

</details>

**8. Which JSP syntax can create shared member fields?**

- A. `<%= ... %>`
- B. `<%! ... %>`
- C. `${...}`
- D. `<c:out/>`

<details>
<summary>Answer</summary>

**B. <%! ... %>** — Declarations become members of generated Servlet.

</details>

**9. Safer jQuery plain text rendering?**

- A. `.text(value)`
- B. `.append(value)`
- C. `eval(value)`
- D. `document.write(value)`

<details>
<summary>Answer</summary>

**A. .text(value)** — Text is not interpreted as HTML.

</details>

**10. AI reports mutable Struts 2 Action field as race. First step?**

- A. `Accept`
- B. `Make static`
- C. `Check actual lifecycle and sharing`
- D. `Upgrade server`

<details>
<summary>Answer</summary>

**C. Check actual lifecycle and sharing** — Ordinary Actions are not normally shared.

</details>

### 7B — OGNL and binding

**1. What does customer.address.city do?**

- A. `SQL`
- B. `Navigate object properties`
- C. `Create session`
- D. `Locate JSP`

<details>
<summary>Answer</summary>

**B. Navigate object properties** — Navigates nested getters.

</details>

**2. How does s:property resolve customerName?**

- A. `pom.xml`
- B. `Direct EJB`
- C. `Database automatically`
- D. `Evaluate against ValueStack`

<details>
<summary>Answer</summary>

**D. Evaluate against ValueStack** — Property is resolved against stack objects.

</details>

**3. Form omits approved but setter exists. Is it necessarily protected?**

- A. `No, extra parameters can be sent`
- B. `Yes hidden`
- C. `Yes boolean`
- D. `Yes JSP`

<details>
<summary>Answer</summary>

**A. No, extra parameters can be sent** — Writable properties may be bound.

</details>

**4. Clearest expression injection concern?**

- A. `customer.getName()`
- B. `return SUCCESS`
- C. `valueStack.findValue(request.getParameter("expression"))`
- D. `Fixed customer.name`

<details>
<summary>Answer</summary>

**C. valueStack.findValue(request.getParameter("expression"))** — Untrusted input controls expression.

</details>

**5. ModelDriven interceptor does what with getModel()?**

- A. `Persists`
- B. `Pushes on stack`
- C. `Converts to Servlet`
- D. `Stores in application forever`

<details>
<summary>Answer</summary>

**B. Pushes on stack** — Enables direct model property resolution.

</details>

**6. HTML encoding all input proposed as OGNL fix. Assessment?**

- A. `Accept`
- B. `Disable tags`
- C. `Upgrade Java`
- D. `Prevent untrusted expression evaluation instead`

<details>
<summary>Answer</summary>

**D. Prevent untrusted expression evaluation instead** — Encoding is context specific.

</details>

**7. Normally shared Struts component?**

- A. `Interceptor`
- B. `Ordinary Action`
- C. `Method-local variable`
- D. `Request model`

<details>
<summary>Answer</summary>

**A. Interceptor** — Shared interceptor must be thread-safe.

</details>

**8. Does /admin namespace guarantee admin-only access?**

- A. `Yes`
- B. `Only WebLogic`
- C. `No`
- D. `Only POST`

<details>
<summary>Answer</summary>

**C. No** — Namespace is routing, not authorization.

</details>

**9. Plain text jQuery replacement for .html?**

- A. `.append`
- B. `.text`
- C. `eval`
- D. `document.write`

<details>
<summary>Answer</summary>

**B. .text** — Safe text sink.

</details>

**10. DES/DESede for sensitive encryption: CWE?**

- A. `488`
- B. `614`
- C. `917`
- D. `327`

<details>
<summary>Answer</summary>

**D. 327** — Broken/risky crypto.

</details>

### 7C.1 — authorization

**1. Interceptor returns forbidden without invoke. Effect?**

- A. `Action runs`
- B. `Remaining chain and Action skipped`
- C. `Session invalidated`
- D. `Server restarts`

<details>
<summary>Answer</summary>

**B. Remaining chain and Action skipped** — Short circuit.

</details>

**2. Authenticated user lacks permission. Status?**

- A. `200`
- B. `500`
- C. `401`
- D. `403`

<details>
<summary>Answer</summary>

**D. 403** — Authenticated but forbidden.

</details>

**3. Permission check after invocation.invoke()?**

- A. `Business side effect may already occur`
- B. `JSP cannot use OGNL`
- C. `Cookie larger`
- D. `Compilation fails`

<details>
<summary>Answer</summary>

**A. Business side effect may already occur** — Check before protected action.

</details>

**4. Replace defaultStack with only authorization interceptor. Risk?**

- A. `Java inheritance`
- B. `WAR filename`
- C. `Omitted binding/validation/other processing`
- D. `CSS`

<details>
<summary>Answer</summary>

**C. Omitted binding/validation/other processing** — Preserve required standard processing.

</details>

**5. Alice CUSTOMER views Bob CUSTOMER account by ID. Specific weakness?**

- A. `XXE`
- B. `IDOR/BOLA`
- C. `Weak crypto`
- D. `Log injection`

<details>
<summary>Answer</summary>

**B. IDOR/BOLA** — Resource-level authorization missing.

</details>

**6. After 403, additional evidence?**

- A. `IDE theme`
- B. `WAR size`
- C. `Uppercase input`
- D. `No business execution or side effects`

<details>
<summary>Answer</summary>

**D. No business execution or side effects** — Response alone insufficient.

</details>

**7. Expression injection pattern?**

- A. `findValue(untrustedExpression)`
- B. `getName()`
- C. `Fixed customer.name`
- D. `Read-only getter`

<details>
<summary>Answer</summary>

**A. findValue(untrustedExpression)** — Untrusted expression evaluated.

</details>

**8. Writable server approval flag absent from JSP. CWE?**

- A. `295`
- B. `79 only`
- C. `915`
- D. `XXE`

<details>
<summary>Answer</summary>

**C. 915** — Mass assignment.

</details>

**9. Where store request username in shared interceptor?**

- A. `Static field`
- B. `Method-local`
- C. `Shared instance field`
- D. `System property`

<details>
<summary>Answer</summary>

**B. Method-local** — Avoid cross-request state.

</details>

**10. Login retains attacker-known pre-auth session ID. CWE?**

- A. `327`
- B. `89`
- C. `917`
- D. `384`

<details>
<summary>Answer</summary>

**D. 384** — Session fixation: rotate identifier.

</details>

### 7C.2 — validation and method restrictions

**1. XML validation present but workflow omitted. Investigate?**

- A. `Maven XML support`
- B. `Business execution despite errors`
- C. `JavaScript`
- D. `Port 7001`

<details>
<summary>Answer</summary>

**B. Business execution despite errors** — Workflow checks validation errors.

</details>

**2. 9999 valid format but no record. Shows?**

- A. `SQL injection`
- B. `Format invalid`
- C. `Session fixation`
- D. `Format vs business validation`

<details>
<summary>Answer</summary>

**D. Format vs business validation** — Different validation boundaries.

</details>

**3. SMI restricts what?**

- A. `Java Action methods`
- B. `Database commits`
- C. `GET encryption`
- D. `Browser`

<details>
<summary>Answer</summary>

**A. Java Action methods** — Not HTTP verbs.

</details>

**4. POST-only payment operation. What else?**

- A. `No authorization needed`
- B. `CSRF impossible`
- C. `Authorization and CSRF controls still needed`
- D. `Remove validation`

<details>
<summary>Answer</summary>

**C. Authorization and CSRF controls still needed** — Independent protections.

</details>

**5. Can parameterized logger still allow log injection?**

- A. `No`
- B. `Yes, depending on output format and newline handling`
- C. `EJB only`
- D. `Java 25 only`

<details>
<summary>Answer</summary>

**B. Yes, depending on output format and newline handling** — Placeholders do not necessarily neutralize newlines.

</details>

**6. approvePayment excluded from validation. First action?**

- A. `Delete stack`
- B. `Assume safe`
- C. `Use GET`
- D. `Check equivalent validation elsewhere`

<details>
<summary>Answer</summary>

**D. Check equivalent validation elsewhere** — Exclusions can be legitimate.

</details>

**7. Forbidden after invoke completes?**

- A. `Side effects may have happened`
- B. `Package invalid`
- C. `ValueStack inaccessible`
- D. `Request becomes GET`

<details>
<summary>Answer</summary>

**A. Side effects may have happened** — Check beforehand.

</details>

**8. Untrusted findValue expression: best fix?**

- A. `HTML encode`
- B. `Store session`
- C. `Fixed or permitted operations`
- D. `Change theme`

<details>
<summary>Answer</summary>

**C. Fixed or permitted operations** — Do not evaluate untrusted syntax.

</details>

**9. Normal Action mutable field flagged. Verify?**

- A. `Private modifier`
- B. `Actual lifecycle/sharing`
- C. `CSS`
- D. `Oracle database`

<details>
<summary>Answer</summary>

**B. Actual lifecycle/sharing** — Not necessarily shared.

</details>

**10. Attacker-known session ID retained at login: CWE?**

- A. `89`
- B. `614`
- C. `327`
- D. `384`

<details>
<summary>Answer</summary>

**D. 384** — Session fixation.

</details>

### 7D — JSP and remaining patterns

**1. s:property escapeHtml=false for request input. Concern?**

- A. `Fixation`
- B. `Unsafe markup/potential XSS`
- C. `Weak encryption`
- D. `JDBC transaction`

<details>
<summary>Answer</summary>

**B. Unsafe markup/potential XSS** — Untrusted markup can be interpreted.

</details>

**2. HTML escaping sufficient for JS and URL contexts?**

- A. `Accept`
- B. `Only WebLogic`
- C. `Remove JS`
- D. `No, match context`

<details>
<summary>Answer</summary>

**D. No, match context** — Different parsing rules.

</details>

**3. User-controlled redirect destination: CWE?**

- A. `601`
- B. `384`
- C. `327`
- D. `117`

<details>
<summary>Answer</summary>

**A. 601** — Open redirect.

</details>

**4. Public error page displays exceptionStack. Concern?**

- A. `CSRF`
- B. `Mass assignment`
- C. `Sensitive error disclosure`
- D. `HTTP method restriction`

<details>
<summary>Answer</summary>

**C. Sensitive error disclosure** — Internal details exposed.

</details>

**5. s:token present but no validation. Conclusion?**

- A. `Complete CSRF`
- B. `Server protection not established`
- C. `Cannot POST`
- D. `Automatic rejection`

<details>
<summary>Answer</summary>

**B. Server protection not established** — Token must be validated.

</details>

**6. Three permitted redirect destinations. Best design?**

- A. `Arbitrary URL + HTML encode`
- B. `Block one domain`
- C. `Trust hidden field`
- D. `Map identifiers to fixed destinations`

<details>
<summary>Answer</summary>

**D. Map identifiers to fixed destinations** — Avoid arbitrary destination.

</details>

**7. Shared interceptor stores authenticated user in field. Concern?**

- A. `Race/cross-request contamination`
- B. `XML only`
- C. `Weak AES`
- D. `Redirect`

<details>
<summary>Answer</summary>

**A. Race/cross-request contamination** — Shared mutable state.

</details>

**8. Writable approval flag absent from form: CWE?**

- A. `295`
- B. `209`
- C. `915`
- D. `117`

<details>
<summary>Answer</summary>

**C. 915** — Autobinding risk.

</details>

**9. Stack validation but no workflow. Investigate?**

- A. `JSP tags`
- B. `Execution despite errors`
- C. `HTTPS`
- D. `WAR name`

<details>
<summary>Answer</summary>

**B. Execution despite errors** — Workflow may stop execution.

</details>

**10. Attacker-known session ID unchanged after login: CWE?**

- A. `327`
- B. `89`
- C. `614`
- D. `384`

<details>
<summary>Answer</summary>

**D. 384** — 384 fixation; 327 crypto; 614 Secure cookie.

</details>

### Additional end-to-end review

**1. What sets customer in customer.action?**

- A. `Java class name`
- B. `struts.xml action name`
- C. `JSP file name`
- D. `WAR name`

<details>
<summary>Answer</summary>

**B. struts.xml action name** — Explicit logical name in XML.

</details>

**2. Where does .action originate?**

- A. `web.xml *.action`
- B. `Java constant`
- C. `Framework default.properties`
- D. `JSP tag prefix`

<details>
<summary>Answer</summary>

**C. Framework default.properties** — struts.action.extension default.

</details>

**3. Does return "SUCCESS" match name="success"?**

- A. `Yes`
- B. `No, case-sensitive`
- C. `Only on WebLogic`
- D. `Only GET`

<details>
<summary>Answer</summary>

**B. No, case-sensitive** — Constant SUCCESS is lowercase string success.

</details>

**4. When are web.xml and struts.xml normally read?**

- A. `Every request from disk`
- B. `At deployment/init`
- C. `Only JSP compilation`
- D. `After response`

<details>
<summary>Answer</summary>

**B. At deployment/init** — Loaded configuration consulted at runtime.

</details>

**5. Invalid ID triggers input. Who skips execute?**

- A. `JSP`
- B. `Workflow interceptor`
- C. `Maven`
- D. `Browser`

<details>
<summary>Answer</summary>

**B. Workflow interceptor** — Errors detected before business execution.

</details>

**6. ERROR returned automatically means HTTP 500?**

- A. `Yes`
- B. `No`
- C. `Only POST`
- D. `Only Struts 1`

<details>
<summary>Answer</summary>

**B. No** — Logical result independent of status.

</details>
