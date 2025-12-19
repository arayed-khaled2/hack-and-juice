Methodology
Login Page Analysis

I analyzed the login page to understand how the authentication system works and which controls are implemented by the application.

Target User Identification

The challenge explicitly targets the user Amy. I observed the application’s behavior during login attempts associated with this account.

Observation of Server Responses

I tested different credential combinations and analyzed the error messages returned by the server to identify exploitable differences in behavior.

Exploitation of the Authentication Weakness

By exploiting this information, I was able to log into Amy’s account without possessing her legitimate credentials, which validated the challenge.

Techniques used:

User enumeration
Authentication mechanism analysis
Login bypass

Tools used:

Web browser
Browser developer tools
HTTP proxy (Burp Suite)

Vulnerabilities

Vulnerability name: Broken Authentication

Affected components:

Login system
User session management

Severity level: Medium

This vulnerability allows access to a user account without valid authentication due to insufficient controls in the login process.

Risks:

This vulnerability may lead to several business impacts:
Unauthorized access to user accounts
Identity impersonation
Access to personal data
Loss of user trust
Degradation of the platform’s image
In a real-world environment, this type of flaw can be exploited to compromise user accounts.

Actions:

Risk Mitigation Strategies
Strengthen authentication mechanisms
Reduce account enumeration possibilities

Recommended Fixes:

Standardize login error messages
Enforce stronger password policies
Limit the number of login attempts
Implement multi-factor authentication (MFA)

Best Security Practices:

Never disclose information about account existence
Monitor and log login attempts
Apply OWASP authentication recommendations
Regularly test login mechanisms