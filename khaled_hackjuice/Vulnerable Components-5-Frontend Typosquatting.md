Methodology
Analysis of Loaded Frontend Resources

I inspected the resources loaded by the application on the client side to identify the libraries and dependencies in use.

Identification of an Abnormal Dependency

I noticed that a frontend library used by the application had a name very similar to a legitimate library, with only a minor typographical difference.

Comparison with the Official Dependency

I compared the loaded library name with the expected official library name, which allowed me to identify a case of typosquatting.

Challenge Validation

The use of a potentially malicious or untrusted third-party component allowed the challenge to be validated.

Techniques used:

Frontend dependency analysis

Client-side resource inspection

Typosquatting detection

Tools used:

Web browser

Browser developer tools

Vulnerabilities

Vulnerability name: Using Vulnerable Components

Affected components:

Frontend dependencies

Software supply chain

Severity level: High to Critical

The vulnerability is linked to the inclusion of a third-party component whose name mimics a legitimate library, exposing the application to untrusted or malicious code.

Risks

This vulnerability may lead to major business impacts:

Execution of malicious code on the client side

Theft of sensitive data (cookies, tokens, sessions)

Compromise of user accounts

Loss of user trust

Legal and reputational risks

Typosquatting is a technique commonly used in supply chain attacks.

Actions
Risk Mitigation Strategies

Strengthen dependency management and controls

Reduce exposure to external libraries

Recommended Fixes

Verify the name and source of dependencies systematically

Use trusted dependency managers

Lock the versions of used components

Remove any suspicious dependency

Best Security Practices

Conduct regular audits of dependencies

Use supply chain vulnerability detection tools

Maintain an official list of authorized components

Apply OWASP recommendations for third-party components