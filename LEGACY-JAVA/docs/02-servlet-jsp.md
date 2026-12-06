# Servlet, JSP and browser fundamentals

[Master index](../README.md)

Recap from completed lessons; reconstructed examples rather than exact source export. Lab `~/legacy-java-lab/legacy-banking-app`, Tomcat 9.0.124, localhost:8085, Java 25 runtime with release 8 compilation. Later WAR adjusted to Servlet 3.1 for WebLogic Java 8. JSTL 1.2; javax namespace. Tomcat 8085 chosen because Jenkins occupied 8080.

## Request flow

Browser/curl → container maps context and servlet/filter from web.xml → filter chain → servlet doGet/doPost → service → request attributes → RequestDispatcher.forward → JSP compiled to Servlet → HTML → browser loads CSS/JS. WEB-INF views cannot normally be directly fetched. Redirect sends 3xx and browser makes new request; forward retains request attributes. Session attributes survive requests within session; application attributes shared across users. JSP scriptlet `<% ... %>` code in generated service method; expression `<%= ... %>` emits value without automatic escaping; declaration `<%! ... %>` generated class member, shared state risk. EL `${customerName}` isn't automatically safe in every output context; JSTL `<c:out value="${customerName}"/>` escapes XML by default for appropriate HTML text context. Static include `<%@ include file="..." %>` translation time; `<jsp:include page="..."/>` request time.

## Minimal reference code

```java
package com.example.banking;
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.IOException;
public class WelcomeServlet extends HttpServlet {
  protected void doGet(HttpServletRequest req, HttpServletResponse res)
      throws ServletException, IOException {
    System.out.println("WelcomeServlet.doGet() invoked");
    req.getRequestDispatcher("/WEB-INF/views/welcome.jsp").forward(req,res);
  }
}
```

Example mapping (adapt to actual package/path):

```xml
<servlet><servlet-name>welcome</servlet-name><servlet-class>com.example.banking.WelcomeServlet</servlet-class></servlet>
<servlet-mapping><servlet-name>welcome</servlet-name><url-pattern>/welcome</url-pattern></servlet-mapping>
```

Servlet API dependency `javax.servlet:javax.servlet-api:3.1.0` provided for both containers; original Tomcat lab used 4.0.1. Maven compiler plugin 3.14.1 release 8, WAR plugin 3.4.0, finalName legacy-banking. JSTL `javax.servlet:jstl:1.2`. web.xml opening for WebLogic-compatible descriptor:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" version="3.1">
  <!-- mappings -->
</web-app>
```

## Filters and listeners

```java
public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
    throws IOException, ServletException {
    HttpServletResponse http = (HttpServletResponse) res;
    http.setHeader("X-Content-Type-Options", "nosniff");
    http.setHeader("X-Frame-Options", "DENY");
    http.setHeader("Referrer-Policy", "no-referrer");
    try { chain.doFilter(req,res); }
    finally { /* completion logging, no secrets */ }
}
```

Filter lifecycle init/doFilter/destroy; shared instance, use local variables. Mapping order and dispatcher types matter: REQUEST vs FORWARD; filter can short circuit (lab demoBlock=true returned 403). Listener contextInitialized/contextDestroyed for startup/cleanup, not per request authentication. Request/response wrappers can alter handling. Security constraints in web.xml may apply independently. Avoid mutable request data in servlet instance fields, JSP declarations, singleton beans (CWE-362/488).

## AJAX and browser security

Earlier CustomerApiServlet returned plain text; JavaScript fetch calls endpoint, `encodeURIComponent(id)` encodes a query component, not authorization or output safety. `innerHTML = value` interprets markup; `textContent = value` displays plain text. Local benign `<b>Hello Banking</b>` marker demonstrated difference. jQuery `.text` vs `.html`; `.append(string)` may interpret HTML. CSS untrusted values: allowlist classes or permitted values; URL scheme validation plus attribute encoding. Never rely on hidden UI/JS validation as server control. HTML encoding is context-specific.

## Commands / verified results

```bash
export CATALINA_HOME="$HOME/legacy-java-lab/tools/apache-tomcat-9.0.124"
# Existing server.xml connector configured to 127.0.0.1:8085.
"$CATALINA_HOME/bin/catalina.sh" run
# Separate terminal:
cd ~/legacy-java-lab/legacy-banking-app
mvn clean package
jar tf target/legacy-banking.war
cp target/legacy-banking.war "$CATALINA_HOME/webapps/"
curl -i http://127.0.0.1:8085/legacy-banking/welcome
curl -i 'http://127.0.0.1:8085/legacy-banking/customer?id=1001'
curl -i -d 'id=1002' http://127.0.0.1:8085/legacy-banking/customer
```

Verified welcome 200; Alice GET 1001, Bob POST 1002 in earlier lessons; protected JSP direct request 404; Tomcat cookie HttpOnly, path /legacy-banking. Cookies: curl -c jar saves, -b jar sends, -L follows redirect. No secrets in Git. Check session fixation, Secure in HTTPS, SameSite, CSRF separately. Tomcat remote debug used JPDA localhost:5005; configure IntelliJ Remote JVM Debug (only local). `lsof -nP -iTCP:8080 -sTCP:LISTEN` identifies conflicting process. `Invalid <url-pattern> [null]` resolved by correcting web.xml mapping. Native library and JDK startup warnings did not prevent verified lab startup.

## Review (reconstructed)

1. Forward vs redirect?
<details><summary>Answer</summary>Forward continues same request; redirect followed by client makes new request.</details>

2. Why avoid mutable JSP declarations?
<details><summary>Answer</summary>They become generated Servlet members, shared across requests.</details>

3. Which DOM sink renders plain text safely: innerHTML or textContent?
<details><summary>Answer</summary>textContent.</details>

4. Does HttpOnly prevent CSRF?
<details><summary>Answer</summary>No; it restricts script access to cookies.</details>

5. Does HTTP 200 establish that authorization is correct?
<details><summary>Answer</summary>No; test unauthorized identities and business side effects.</details>
