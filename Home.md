Web AppSec -

****1) Serialization and Deserialization** -** Serialization is a mechanism of writing the state of an object into a byte-stream. Deserialization is self explanatory now. 

For more info refer - https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html.

Burp Plugin - https://securiumsolutions.com/blog/5-common-burpsuite-extension-automation-for-deserialization

**2) Attack Surface Analysis -** https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html

**3) SSRF -** In a Server-Side Request Forgery (SSRF) attack, the attacker can abuse functionality on the server to read or update internal resources. By carefully selecting the URLs, the attacker may be able to read server configuration such as AWS metadata, connect to internal services like HTTP-enabled databases or perform POST requests towards internal services that are not intended to be exposed.

Fix - Whitelisting, Blacklisting, 302 redirect validation, Semgrep rule (https://semgrep.dev/s/salecharohit:owasp_java_ssrf)

Burp Plugin - SSRF King - https://github.com/ethicalhackingplayground/ssrf-king

**4) XXE -** XML external entity injection (also known as XXE) is a web security vulnerability that allows an attacker to interfere with an application's processing of XML data. It often allows an attacker to view files on the application server filesystem, and to interact with any back-end or external systems that the application itself can access.

Prevention - https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html

Burp Plugin -

**1) Office OpenXML Editor -** Burp extension that add a tab to edit Office Open XML document (xlsx,docx,pptx).

**2) Content Type Converter -** Burp extension to convert XML to JSON, JSON to XML, x-www-form-urlencoded to XML, and x-www-form-urlencoded to JSON.

**4) Race Condition -** A race condition occurs when multiple threads simultaneously access the same shared code/resource without locking or synchronization. 

Example - https://www.mcafee.com/blogs/enterprise/testing-race-conditions-web-applications/ 

**5) Docker Security -** 
https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
https://blog.aquasec.com/docker-security-best-practices

**6) GraphQL - **
https://the-bilal-rizwan.medium.com/graphql-common-vulnerabilities-how-to-exploit-them-464f9fdce696
https://book.hacktricks.xyz/pentesting/pentesting-web/graphql
https://escaped.com/graphql-resources-for-penentration-testers

**7) Headers -** https://blog.vnaik.com/posts/web-attacks.html

**8) JWT -** https://blog.pentesteracademy.com/hacking-jwt-tokens-dictionary-attack-on-symmetric-signing-algorithms-f807dd64f1b5

**9) Oauth -** https://infosecwriteups.com/oauth-2-0-hacking-simplified-part-2-vulnerabilities-and-mitigation-d01dd6d5fa2c

**References - **

**1) CSP -**
https://stackoverflow.com/questions/30280370/how-does-content-security-policy-csp-work
https://developers.google.com/web/fundamentals/security/csp
https://content-security-policy.com/default-src/

