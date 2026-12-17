PortSwigger Lab Report – User ID Controlled by Request Parameter with Password Disclosure
Solved
Apprentice
Access Control

1. Lab Overview
Lab Name: User ID Controlled by Request Parameter with Password Disclosure

Vulnerability: IDOR + Sensitive Information Disclosure

Tool Used: Burp Suite

Objective: Access the administrator's account by changing the user ID parameter and discovering the administrator's password.
2. Concept
The website uses a user ID in the URL to identify which account should be displayed.

For example:
/my-account?id=wiener


The problem is that the website does not properly check whether the logged-in user is authorized to access the requested account.

An attacker can change wiener to administrator and access another user's account information.

In this lab, the administrator's password was also exposed on the account page.
3. Steps Performed
1. Opened the PortSwigger lab.
2. Logged in using the provided credentials:
   - Username: wiener
   - Password: peter
3. Opened the My Account page.
4. Intercepted the account request using Burp Suite.
5. Sent the request to Repeater.
6. Changed the user ID parameter from wiener to administrator.
   
   Original request:
   GET /my-account?id=wiener
   
   
   Modified request:
   GET /my-account?id=administrator
7. Clicked Send and inspected the server response.
8. Found the administrator's password exposed in the response.
9. Used the discovered password to log in as administrator.
10. Successfully solved the lab.
4. Vulnerability Explanation
The application had two security problems:
- Broken Access Control (IDOR): It allowed a user to access another user's account by modifying the ID parameter.
- Password Disclosure: It exposed the administrator's password in the HTTP response.
These weaknesses allowed unauthorized access to the administrator account.
5. Impact
An attacker could:
- Access another user's private account information.
- Obtain sensitive login credentials.
- Log in as an administrator.
- Potentially gain unauthorized administrative access.
6. Recommended Mitigation
- Implement proper server-side authorization checks.
- Verify that users can only access accounts they are authorized to view.
- Never expose passwords in HTTP responses.
- Store passwords using secure salted password hashing.
- Apply least-privilege access controls.
7. Key Learning
This lab taught me:
- How IDOR vulnerabilities work.
- How changing URL parameters can expose unauthorized data.
- How to use Burp Suite Repeater to modify HTTP requests.
- How sensitive information can leak through server responses.
- Why server-side authorization is important.
8. Conclusion
Successfully exploited an IDOR vulnerability combined with password disclosure by modifying the user ID parameter and retrieving the administrator's password.

Lab Status: Solved.

Category: Web Security – Access Control

Platform: PortSwigger Web Security Academ
