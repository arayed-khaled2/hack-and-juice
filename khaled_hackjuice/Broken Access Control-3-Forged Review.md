Methodology
Analysis of the Rating and Review Feature

I started by analyzing the feature that allows users to submit a product review (rating and comment). I observed the normal behavior by submitting a legitimate review using a standard user account.

Interception and Analysis of the HTTP Request

I intercepted the HTTP request sent when submitting a review using an interception proxy. I examined the parameters transmitted to the server to understand how the review author was identified.

Manual Request Modification

I noticed that some critical information, including the user identifier or review identifier, was controlled on the client side. I manually modified these parameters to forge a review on behalf of another user.

Vulnerability Confirmation

The modified request was accepted by the server without any additional authorization checks. The review was created with a forged identity, which validated the challenge.

Techniques used:

Application feature enumeration

HTTP request analysis and tampering

Tools used:

Web browser

HTTP interception proxy (Burp Suite)

Vulnerabilities

Vulnerability name: Broken Access Control

Affected components:

Product review system

Server-side authorization logic

Severity level: High

The vulnerability is caused by a lack of server-side verification to ensure that the authenticated user is authorized to create a review on their own behalf.

Risks

This vulnerability may lead to significant business impacts:

Creation of fake reviews or fake ratings

Manipulation of product perception

Loss of customer trust

Damage to the platform’s credibility

Legal risks related to the publication of fake reviews

In a real-world scenario, this flaw could be exploited to fraudulently influence user decisions.

Actions
Risk Mitigation Strategies

Do not trust data sent by the client

Enforce strict server-side access controls

Recommended Fixes

Identify the user exclusively through the server-side session

Ignore any identity-related fields provided by the client

Systematically verify permissions before allowing review creation

Best Security Practices

Apply the principle of least privilege

Centralize access control management

Implement server-side validation for every sensitive action

Regularly perform security audits on critical features