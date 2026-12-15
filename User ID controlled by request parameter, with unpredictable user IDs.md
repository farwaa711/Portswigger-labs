# Lab Report: User ID Controlled by Request Parameter, with Unpredictable User IDs

**Category:** Access Control  
**Vulnerability:** IDOR (Insecure Direct Object Reference)  
**Difficulty:** Apprentice  
**Status:** Solved

## 1. Objective
The objective was to access another user's account by exploiting an IDOR vulnerability, even though the application used unpredictable GUIDs instead of simple usernames or numeric IDs.

## 2. Vulnerability Explanation
IDOR occurs when an application allows users to access resources belonging to other users without properly checking authorization.

In this lab, the application used GUIDs to identify users. Although GUIDs are difficult to guess, the application did not properly verify whether the logged-in user was authorized to access the requested account.

## 3. Tools Used
- Burp Suite
- Browser
- PortSwigger Web Security Academy

## 4. Steps Performed

**Step 1: Browse the application**

Logged into the lab and explored the blog section.

**Step 2: Discover Carlos's GUID**

Opened a blog post written by Carlos and clicked his author name.

Found his GUID in the URL:

```http
userId=a150f93d-24ad-4e1b-9b57-cc51768fafc1
```

**Step 3: Capture the account request**

Opened My Account and intercepted the account request using Burp Suite.

**Step 4: Modify the GUID**

Sent the request to Burp Repeater and replaced my own GUID with Carlos's GUID.

**Step 5: Access Carlos's account**

Sent the modified request. The application returned Carlos's account information, including his API key.

**Step 6: Submit the API key**

Copied Carlos's API key and submitted it through the lab's Submit Solution option.

The lab was successfully solved.

## 5. Impact
An attacker could access another user's private account information by obtaining their GUID and modifying the account request.

This could lead to unauthorized disclosure of sensitive user information.

## 6. Mitigation
- Implement server-side authorization checks for every account request.
- Verify that the authenticated user owns the requested resource.
- Never rely on unpredictable GUIDs as a replacement for access control.
- Apply object-level authorization consistently across all endpoints.

## 7. Key Learning
I learned that unpredictable identifiers do not prevent IDOR vulnerabilities. Even when a website uses GUIDs, missing authorization checks can allow unauthorized access to other users' accounts.

**Result:** Successfully exploited an IDOR vulnerability and accessed Carlos's API key.
