# Penetration Testing Lab Report

## URL-Based Access Control Can Be Circumvented

### 1. Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Lab | URL-based access control can be circumvented |
| Vulnerability | Broken Access Control |
| Attack Type | URL-based Access Control Bypass |
| Tool | Burp Suite Community Edition |
| Testing Account | wiener (normal user) |
| Target | Authorized PortSwigger lab environment |
| Status | Successfully Solved |

### 2. Objective

The objective was to identify and exploit an access control vulnerability that allowed a normal authenticated user to access restricted administrative functionality.

The goal was to bypass the URL-based access control mechanism, access the admin panel, and delete the user Carlos.

### 3. Vulnerability Description

The application used a backend framework that supported the `X-Original-URL` HTTP header.

The frontend security layer checked the URL in the HTTP request, while the backend interpreted the URL specified in the `X-Original-URL` header.

This difference in URL interpretation created an opportunity to bypass the frontend access control mechanism.

### 4. Tools Used

- Kali Linux
- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- PortSwigger Web Security Academy

### 5. Methodology and Exploitation

**Step 1: Authentication**

Logged into the application using the normal user account:

- Username: wiener
- Password: peter

**Step 2: Direct Access Attempt**

Attempted to access the administrative endpoint:

`GET /admin`

The server returned:

`HTTP/2 403 Forbidden`

Response:

`Access denied`

This confirmed that direct access to the admin panel was restricted.

**Step 3: Testing URL Rewriting**

Sent the request to Burp Repeater and tested the `X-Original-URL` header.

Modified request:

```http
GET / HTTP/2
Host: [LAB-HOST]
Cookie: session=[SESSION-COOKIE]
X-Original-URL: /admin
```

The server returned the admin panel HTML despite the user being authenticated as a normal user.

**Step 4: Identifying Administrative Functionality**

Inspected the HTML response and identified the following deletion endpoint:

`/admin/delete?username=carlos`

This revealed that the admin panel provided functionality to delete user accounts.

**Step 5: Exploiting the Deletion Function**

Tested the URL rewriting behavior against the deletion endpoint.

An initial attempt returned:

`HTTP/2 400 Bad Request`

Response:

`Missing parameter 'username'`

This demonstrated that the backend required the username parameter to be supplied correctly.

After correcting the request parameter placement and successfully invoking the deletion functionality, the application confirmed that the lab was solved.

### 6. Root Cause

The primary cause was inconsistent access control enforcement between the frontend security layer and the backend application.

The application trusted the `X-Original-URL` header without ensuring that authorization checks were consistently applied to the effective backend route.

### 7. Security Impact

An attacker with a normal authenticated account could potentially:

- Access restricted administrative functionality.
- Bypass URL-based access restrictions.
- Perform unauthorized administrative actions.
- Delete other user accounts.

This represents a serious authorization failure.

### 8. Remediation

Recommended security improvements:

1. Enforce authorization checks on the backend for every sensitive endpoint.
2. Do not trust client-controlled URL headers for authorization decisions.
3. Strip or securely validate headers such as `X-Original-URL` at the trusted proxy boundary.
4. Ensure frontend and backend routing rules are consistent.
5. Apply role-based access control (RBAC).
6. Test administrative endpoints using low-privileged accounts.

### 9. Conclusion

The lab demonstrated how inconsistent URL interpretation between frontend and backend components can lead to an access control bypass.

Using Burp Suite Repeater, I successfully accessed the administrative panel as a normal user and exploited the exposed deletion functionality to complete the lab.

**Result: Successfully Solved.**

### 10. Key Learning Outcomes

- Understood URL-based access control.
- Learned the purpose of the `X-Original-URL` HTTP header.
- Practiced HTTP request manipulation using Burp Repeater.
- Understood the difference between frontend filtering and backend authorization.
- Identified the security risks of trusting client-controlled HTTP headers.
