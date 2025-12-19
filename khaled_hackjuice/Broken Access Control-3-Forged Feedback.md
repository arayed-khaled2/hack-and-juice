Methodology:

Feature Observation

I started by exploring the feedback submission feature to understand how users can post reviews. I logged in with a standard user account and submitted a legitimate feedback to observe the normal behavior of the application.

Request Interception and Analysis

I intercepted the HTTP request sent during feedback submission using an interception proxy. I analyzed the request parameters to identify the data sent from the client to the server.

Request Manipulation

I noticed that author-related information was included in the request on the client side. I manually modified this information to impersonate another user.

Attack Validation

The modified request was accepted by the server without any additional verification. The feedback was created under a forged identity, confirming the existence of the vulnerability.

Techniques used:

Application feature enumeration
Manual HTTP request manipulation

Tools used:

Web browser
HTTP interception proxy (Burp Suite)
Vulnerabilities
Vulnerability name: Broken Access Control

Affected components:

Feedback submission functionality
Server-side authorization logic

Severity level: High

This vulnerability exists because the server trusts client-supplied data to determine the author of feedback, instead of enforcing authorization checks based on the authenticated session.

Risks:

This vulnerability may lead to several business impacts:
Impersonation of legitimate users
Posting forged or misleading feedback
Damage to platform reputation
Loss of trust from users and clients
In a real-world scenario, this flaw can seriously affect the credibility and reliability of the service.

Actions:

Risk Mitigation Strategies
Prevent the client from sending identity-related information
Apply strict server-side authorization checks

Recommended Fixes:

Identify the user only via the server-side session
Ignore all identity fields provided by the client
Verify permissions before allowing feedback creation
Best Security Practices
Never trust client-side data for access decisions
Apply the principle of least privilege
Centralize access control mechanisms
Regularly test authorization logic during security audits