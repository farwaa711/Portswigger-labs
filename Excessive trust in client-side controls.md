# Vulnerability Assessment Report

## Excessive Trust in Client-Side Controls

**Platform:** PortSwigger Web Security Academy  
**Vulnerability Category:** Business Logic Vulnerabilities  
**Severity:** High (potential impact; dependent on application implementation)  
**Status:** Successfully Exploited

### 1. Vulnerability Description
Excessive Trust in Client-Side Controls occurs when an application relies on information supplied by the user's browser without properly validating it on the server.

Attackers can intercept HTTP requests and modify client-controlled parameters to manipulate application behavior.

In this lab, the application trusted a product price supplied by the client instead of independently verifying the correct price on the server.

### 2. Security Impact
An attacker could potentially:
- Manipulate product prices.
- Purchase products at unauthorized prices.
- Abuse discounts or payment calculations.
- Cause financial losses to the business.

### 3. Tools Used
- Burp Suite Community Edition
- Web Browser
- PortSwigger Web Security Academy

### 4. Methodology
1. Accessed the vulnerable online shopping application.
2. Inspected application requests using Burp Suite.
3. Identified client-controlled information in the purchase process.
4. Intercepted and modified the relevant request.
5. Forwarded the modified request to the server.
6. Verified that the application accepted the manipulated value.
7. Successfully completed the lab.

### 5. Root Cause
The application trusted client-side data without performing sufficient server-side validation.

Client-side controls are not security boundaries because users can modify requests before they reach the server.

### 6. Remediation
- Never trust prices or payment values supplied by the client.
- Retrieve product prices directly from the server-side database.
- Perform all important business logic and validation on the server.
- Validate discounts, quantities, and payment calculations.
- Recalculate the final transaction amount before processing payment.

### 7. Conclusion
The lab demonstrated how excessive trust in client-side controls can allow attackers to manipulate business logic and potentially cause financial damage.

The key security lesson is that all sensitive values and business rules must be validated on the server rather than trusted from the browser.

**Result: Lab successfully solved.**
