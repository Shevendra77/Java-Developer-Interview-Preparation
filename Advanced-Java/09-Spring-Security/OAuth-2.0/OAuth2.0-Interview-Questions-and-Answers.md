<div align="center">

# OAuth 2.0 – Interview Questions and Answers

*A concise guide to understanding and explaining OAuth 2.0 in technical interviews*

![Topic](https://img.shields.io/badge/Topic-OAuth%202.0-blue)
![Category](https://img.shields.io/badge/Category-Security%20%26%20Authorization-green)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-orange)

</div>

---

## About This Document

This document is a collection of commonly asked OAuth 2.0 interview questions with clear answers and real-world examples. It is intended for quick revision before interviews and as a reference for developers working with authorization and secure API access.

| | |
|---|---|
| **Author** | Your Name |
| **Last Updated** | December 2026 |
| **Standard** | RFC 6749 – The OAuth 2.0 Authorization Framework |

---

## Questions and Answers

**Q1. What is OAuth 2.0?**

**Answer:**
OAuth 2.0 (Open Authorization 2.0) is an authorization framework that allows third-party applications to access a user's protected resources without sharing their login credentials.
It uses access tokens to provide secure, limited, and delegated access to resources.

**Real-World Example:**
Suppose a user wants to allow a third-party application to access their Google profile.

1. The application redirects the user to Google.
2. The user logs in to Google.
3. Google asks the user for permission.
4. The user grants permission.
5. Google issues an access token to the application.
6. The application uses the token to access permitted resources.

---

**Q2. Why do we need OAuth 2.0?**

**Answer:**
OAuth 2.0 is needed to provide secure and controlled access to protected resources without sharing user credentials (username and password) with third-party applications.
It allows users to grant specific permissions to applications using access tokens instead of sharing their passwords.

**Example:**
Suppose a photo-editing application wants to access photos stored in a user's Google Drive.

**Without OAuth 2.0:**

* The application might need the user's Google username and password.
* Sharing credentials creates security risks.

**With OAuth 2.0:**

* The user grants permission to access Google Drive.
* Google issues an access token.
* The application uses the token to access only the permitted resources.

**Why Do We Need OAuth 2.0?**

1. **Security:** Avoids sharing user passwords with third-party applications.
2. **Limited Access:** Provides access to specific resources using scopes.
3. **User Consent:** Allows users to approve or deny access.
4. **Token Expiration:** Access tokens can have limited lifetimes.
5. **Revocation:** Granted access can be revoked.
6. **Delegated Authorization:** Applications can access resources on behalf of users.

---
**Q3. What problem does OAuth 2.0 solve?**

**Answer:**
OAuth 2.0 solves the problem of sharing user credentials with third-party applications. It allows applications to access protected resources securely using access tokens instead of passwords.

**Example:**
A third-party application wants to access your Google Drive files. Instead of sharing your Google password, you grant permission through Google, which issues an access token.

**Why Does OAuth 2.0 Solve This Problem?**

1. **Security:** No password sharing.
2. **Limited Access:** Grants specific permissions.
3. **User Consent:** Users control access.
4. **Token Expiration:** Tokens have limited lifetimes.
5. **Revocation:** Access can be withdrawn.

---

**Q4. What is the difference between Authentication and Authorization?**

**Answer:**

* **Authentication:** Verifies the identity of a user (Who are you?).
* **Authorization:** Determines what resources or actions a user is allowed to access (What can you access?).

**Example:**
When you log in to a banking application:

* **Authentication:** Verifies your identity using your username and password.
* **Authorization:** Determines whether you can view your account balance or transfer money.

**Key Differences:**

| Authentication | Authorization |
|---|---|
| Verifies user identity. | Checks user permissions. |
| Happens first. | Happens after authentication. |
| Uses passwords, OTP, etc. | Uses roles and permissions. |
| Answers: Who are you? | Answers: What can you access? |

---

**Q5. What are the main components of OAuth 2.0 architecture?**

**Answer:**
OAuth 2.0 consists of four main components:

**1. Resource Owner**
The user who owns the protected resources and grants permission to the client application.
**Example:** Google account owner.

**2. Client**
The application that requests permission to access the resource owner's protected resources.
**Example:** Third-party application.

**3. Authorization Server**
Authenticates the resource owner, obtains authorization, and issues access tokens to the client.
**Example:** Google Authorization Server.

**4. Resource Server**
Hosts protected resources and validates access tokens before allowing access.
**Example:** Google Drive API.

**Architecture Diagram**

```
             Resource Owner
                   |
             Grants Permission
                   |
                   v
                 Client
                   |
          Requests Access Token
                   |
                   v
          Authorization Server
                   |
             Issues Token
                   |
                   v
            Resource Server
                   |
          Validates Access Token
                   |
                   v
            Protected Resources
```

**Interview Tip:**

* **Resource Owner** → Owns the data.
* **Client** → Requests access.
* **Authorization Server** → Issues tokens.
* **Resource Server** → Protects the data.

---







## References

- [RFC 6749 – The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [OAuth 2.0 Official Website](https://oauth.net/2/)

---

<div align="center">

*Keep learning, keep building securely.*

**OAuth 2.0 Interview Guide** · Maintained by Shevendra Singh

</div>