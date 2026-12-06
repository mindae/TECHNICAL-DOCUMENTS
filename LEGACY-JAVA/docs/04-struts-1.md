# Struts 1 — legacy recognition

[Master index](../README.md) | [Struts 2](05-struts-2.md)

Architecture-level coverage only. Lab built, deployment failed XML declaration parsing; no successful runtime verification recorded. Actual corporate target Struts 6.3, so deliberately deprioritized Struts 1 runtime work.

`~/legacy-java-lab/struts1-banking-app`, `org.apache.struts:struts-core:1.3.10`, javax.servlet-api 4.0.1 provided (Tomcat lab), JSTL 1.2. WAR finalName struts1-banking. Java release 8. Historical framework, local only.

Browser `/struts1-banking/search.do?id=1001` → web.xml `*.do` → ActionServlet → RequestProcessor → struts-config.xml `/search` → ActionForm input population → Action.execute → mapping.findForward("success") → JSP. Struts 1 Action instances normally shared; ActionForm scope request or session. Unlike Struts 2, request-specific Action instance fields unsafe. DispatchAction may select methods; validate effective permissions.

```java
package com.example.banking.form;
import org.apache.struts.action.ActionForm;
public class CustomerForm extends ActionForm {
    private String id;
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }
}
```

```java
package com.example.banking.action;
import com.example.banking.form.CustomerForm;
import org.apache.struts.action.*;
import javax.servlet.http.*;
public class CustomerAction extends Action {
    public ActionForward execute(ActionMapping mapping, ActionForm form,
        HttpServletRequest request, HttpServletResponse response) throws Exception {
        String id = ((CustomerForm) form).getId();
        request.setAttribute("customerName", "1001".equals(id) ? "Alice" : "Customer not found");
        return mapping.findForward("success");
    }
}
```

Illustrative reconstruction of mappings:

```xml
<!-- WEB-INF/web.xml entries -->
<servlet><servlet-name>action</servlet-name><servlet-class>org.apache.struts.action.ActionServlet</servlet-class>
<init-param><param-name>config</param-name><param-value>/WEB-INF/struts-config.xml</param-value></init-param>
<load-on-startup>1</load-on-startup></servlet>
<servlet-mapping><servlet-name>action</servlet-name><url-pattern>*.do</url-pattern></servlet-mapping>
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE struts-config PUBLIC "-//Apache Software Foundation//DTD Struts Configuration 1.3//EN" "http://struts.apache.org/dtds/struts-config_1_3.dtd">
<struts-config>
 <form-beans><form-bean name="customerForm" type="com.example.banking.form.CustomerForm"/></form-beans>
 <action-mappings><action path="/search" type="com.example.banking.action.CustomerAction" name="customerForm" scope="request" validate="false">
 <forward name="success" path="/WEB-INF/views/customer.jsp"/>
 </action></action-mappings>
</struts-config>
```

JSP example `<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>` then `<c:out value="${customerName}"/>`. Struts 1 tags commonly bean/html/logic. `bean:write filter="false"` can expose unescaped markup. Review form setters for mass assignment, `validate=false` and service controls, session-scoped form stale data, method enforcement, redirects and Action concurrency.

Actual Maven success; packaged classes and struts-config.xml verified. Transitive jars: antlr 2.7.2, commons-beanutils 1.8.0, commons-chain 1.2, commons-digester 1.8, commons-logging 1.0.4, commons-validator 1.3.1, oro 2.0.8; no commons-fileupload observed. Deployment error `The processing instruction target matching "[xX][mM][lL]" is not allowed` line 2 col 6, likely leading blank line before XML declaration. Inspect `cat -n` and `xmllint --noout` both descriptors, correct declaration, rebuild/redeploy; final runtime result pending.

## Review (reconstructed)

- Which file maps Action? struts-config.xml.
- Why request data not in Action instance field? Shared instances across concurrent requests.
- What maps *.do? web.xml ActionServlet mapping.
- What does ActionForward do? Logical forward mapping to configured resource/redirect.
