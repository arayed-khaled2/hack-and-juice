Methodology:
Shopping Basket Analysis

I started by analyzing the shopping basket feature to understand how products are added, modified, and removed. I added a product to the basket using a standard user account to observe normal application behavior.

HTTP Request Interception

I intercepted the HTTP request sent when modifying the basket using an interception proxy. I analyzed the parameters sent to the server, particularly those related to product ID and quantity.

Client-Side Parameter Manipulation

I manually modified certain HTTP request parameters, such as product ID or quantity, to test whether the server enforced consistency and authorization checks.

Vulnerability Validation

The server accepted the modified values without proper validation. It was possible to manipulate the basket contents in an unintended way, which validated the challenge.

Techniques used:

Feature enumeration
HTTP parameter analysis and manipulation

Tools used:

Web browser
HTTP interception proxy (Burp Suite)

Vulnerabilities:

Vulnerability name: Broken Access Control

Affected components:

Shopping basket functionality
Server-side validation and authorization logic

Severity level: Medium to High

The vulnerability exists because the server trusts client-supplied parameters without verifying their legitimacy or consistency with the actual basket state.

Risks:

This vulnerability may lead to several business impacts:
Fraudulent modification of basket contents
Unauthorized addition or removal of products
Alteration of payable amounts
Financial losses for the company
Degradation of order system reliability
In a real-world environment, this flaw could be exploited to bypass business rules.

Actions:

Risk Mitigation Strategies
Never trust client-supplied data
Implement strict server-side controls

Recommended Fixes:

Always verify product IDs and quantities on the server
Associate the basket only with the authenticated user session
Reject any inconsistent or unauthorized basket modifications

Best Security Practices:

Implement robust server-side validation
Apply the principle of least privilege
Centralize sensitive business logic on the backend
Regularly test critical features during security audits