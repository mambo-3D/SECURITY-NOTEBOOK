# Basic SSRF Against the Local Server

## Lab Information

- Platform: PortSwigger Web Security Academy
- Category: Server-Side Request Forgery (SSRF)
- Difficulty: Apprentice
- Status: SOLVED
- Date: 2 December 2026

## Objective

Understand how a web application can be manipulated into making server-side requests to resources that are not directly accessible to external users.

## 1. Initial Investigation

The application contained a stock-check feature.

When requesting stock information, the browser submitted a request containing a parameter named:

`stockApi`

The parameter contained a URL pointing to an internal stock-check service.

This revealed that the application was making an additional HTTP request on behalf of the user.

## 2. Architecture Discovery

The observed architecture was:

```text
Browser
   |
   v
Web Application
   |
   v
Stock-check service
   |
   v
Internal resources
```

The critical discovery was that the backend had a different network position from the browser.

## 3. Vulnerability

The application accepted a user-controlled destination URL without adequate restrictions.

This created a Server-Side Request Forgery vulnerability.

The lab demonstrated that the backend could reach its own internal administrative interface even though the browser could not access it directly.

## 4. Root Cause

Two security weaknesses contributed:

1. Insufficient validation and restriction of user-controlled URLs.
2. An administrative interface that trusted requests originating from the local environment.

The application effectively allowed a user to influence where its backend made requests.

## 5. Technical Concepts Learned

### Localhost

`localhost` refers to the loopback interface of the network environment making the request.

It does not automatically refer to the user's computer.

### Network Trust Boundaries

Internal services may have network access that external users do not possess.

Trusting a request merely because it originates from an internal network is dangerous.

### URL Encoding

Percent-encoding represents special characters in URLs.

Examples:

| Character | Encoding |
|---|---|
| `:` | `%3A` |
| `/` | `%2F` |
| `?` | `%3F` |
| `&` | `%26` |

URL encoding is not encryption.

## 6. Defensive Recommendations

- Restrict outbound requests to explicitly approved destinations.
- Validate URL schemes, hosts and ports.
- Enforce network-level egress restrictions.
- Protect administrative interfaces with proper authentication and authorization.
- Validate redirect destinations.
- Avoid trusting requests solely because they originate locally.

## 7. What I Learned

I learned that a server can have network access that an external browser does not.

I also learned that accepting unrestricted URLs can allow an application to become an unintended bridge into internal infrastructure.

The most important lesson was understanding that localhost is relative to the environment making the request.

## 8. Skills Practiced

- Burp Suite Proxy
- HTTP request inspection
- URL and parameter analysis
- Network architecture reasoning
- SSRF identification
- Security boundary analysis

## 9. Ethics

Testing performed exclusively in the intentionally vulnerable PortSwigger Web Security Academy environment.
