# Legacy Java — CWE remediation lab

Java 8 / Struts 6.3 / JSP / WebLogic 12c learning reference. Goal: recognize source and configuration weaknesses, reproduce locally, implement minimal compatible fixes, verify security and regression behaviour, and assess AI findings. CVE patch management is not the focus.

## Guides

| Guide | Status |
|---|---|
| [Servlets, JSP, filters and browser code](docs/02-servlet-jsp.md) | Recap |
| [WebLogic installation and deployment](docs/03-weblogic.md) | Verified local lab |
| [Struts 1](docs/04-struts-1.md) | Architecture; deployment unresolved |
| [Struts 2](docs/05-struts-2.md) | Main reference, exercises and quizzes |

Next: EJB (9), custom JSP tags/frontend (10), traditional Spring 5.3.2 (8), integrated CWE remediation (11), enterprise triage (12). Earlier security fundamentals will be consolidated separately. These files supplement existing project source; they do not replace it.

## Environment

- Mac ARM64; native Azul Java 8 for compilation, Java 25 for earlier Tomcat labs.
- Maven 3.9.12; Tomcat 9.0.124 at localhost:8085; WebLogic 12.2.1.4 in an AMD64 Docker container at localhost:7001, console HTTPS 9002.
- Enterprise target: Java 8, Struts 6.3 (exact patch unknown), Spring 5.3.2, JSP/custom tags, JavaScript/jQuery/CSS, EJB, WebLogic.
- Historical versions and dummy authentication are intentionally used only for local learning. Never expose these labs to other hosts or deploy them to production. Never commit passwords, session cookies, tokens or company code.

## Method

Identify source → trace transformations and controls → identify sink → assess impact and exploitability → reproduce with dummy data → fix → retest security → test legitimate behaviour → record evidence. Search aliases as well as CWE numbers. A successful compilation or a scanner warning alone proves neither exploitability nor remediation.
