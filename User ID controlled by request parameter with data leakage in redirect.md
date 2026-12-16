# Lab Report: User ID Controlled by Request Parameter with Data Leakage in Redirect

**Platform:** PortSwigger Web Security Academy  
**Category:** Access Control  
**Vulnerability:** IDOR (Insecure Direct Object Reference)  
**Difficulty:** Apprentice  
**Status:** Successfully Solved

## 1. Objective

The objective was to access another user's account and obtain their API key by exploiting an IDOR vulnerability.

## 2. Vulnerability Explanation

IDOR occurs when a website allows users to access another user's information without properly checking their permissions.

In this lab, the website used a user ID parameter to identify accounts. It also returned a redirect response that contained sensitive information in its response body.

## 3. Tools Used

- Burp Suite
- Web Browser
- PortSwigger Web Security Academy

## 4. Steps Performed

**Step 1: Open the lab**

Opened the PortSwigger lab and logged in using the provided credentials.

**Step 2: Find the account request**

Opened Burp Suite and navigated to Proxy → HTTP history.

Located the account request and identified the user ID parameter.

**Step 3: Send the request to Repeater**

Right-clicked the account request and selected Send to Repeater.

**Step 4: Modify the user ID**

Replaced my own user ID with the target user's ID to request their account information.

**Step 5: Inspect the response**

Clicked Send in Repeater and inspected the server's response.

The server returned an HTTP 302 redirect response.

**Step 6: Find the leaked information**

Inspected the original response body and found the target user's API key, even though the server was redirecting the request.

**Step 7: Submit the solution**

Copied the API key and submitted it through the PortSwigger Submit Solution option.

The lab was successfully completed.

## 5. Impact

An attacker could access another user's sensitive information without permission.

This could result in:
- Exposure of private account information.
- Unauthorized access to API keys.
- Potential misuse of exposed credentials.

## 6. Mitigation

- Implement proper server-side authorization checks.
- Verify that users can only access their own accounts.
- Never expose sensitive information in unauthorized responses.
- Protect sensitive data in redirect responses as well.
- Apply access control checks to every endpoint.

## 7. Key Learning

I learned that an HTTP 302 redirect does not mean the server's response body is empty.

Sensitive information can still be exposed in the original response body, even when the browser is redirected to another page.

I also learned how to use Burp Suite Repeater to inspect HTTP responses and identify information disclosure vulnerabilities.

**Result:** Successfully exploited an IDOR vulnerability and retrieved another user's API key.
