# Basic SSRF Against Another Back-end System

## Lab Information

- Platform: PortSwigger Web Security Academy
- Category: Server-Side Request Forgery (SSRF)
- Difficulty: Apprentice
- Status: SOLVED
- Date: 2 December 2026

## Objective

Understand how a vulnerable application can make requests to other internal back-end systems that are not directly accessible to external users.

## 1. Initial Investigation

The application provided a stock-check feature.

The stock-check functionality accepted a URL through the `stockApi` parameter and used it to retrieve information from another service.

## 2. Architecture

The investigation demonstrated that the main application could communicate with a separate internal system.

Conceptual architecture:

```text
EXTERNAL USER
     |
     v
MAIN WEB APPLICATION
     |
     v
INTERNAL NETWORK
     |
     v
SEPARATE BACK-END SYSTEM
     |
     v
ADMINISTRATIVE INTERFACE
```

## 3. Vulnerability

The application did not sufficiently restrict user-controlled server-side requests.

This allowed the backend to interact with another internal system.

Unlike the previous lab, the administrative interface was hosted on a separate back-end system rather than the application's own localhost environment.

## 4. Root Cause

The application trusted user-controlled destination information when making server-side requests.

The internal network also contained administrative functionality that was insufficiently protected against requests originating through this vulnerable application.

## 5. Technical Concepts Learned

### Internal Network Addressing

Internal services can use private IP addresses and may not be directly reachable from external networks.

### SSRF Across Back-end Systems

A vulnerable application can become a bridge between an external user and other systems accessible from its server-side network position.

### Burp Suite

This investigation reinforced the roles of:

- Proxy: Capture and inspect requests.
- Intruder: Automate controlled variations.
- Repeater: Manually investigate individual requests.

## 6. Defensive Recommendations

- Restrict outbound requests to approved destinations.
- Validate URL schemes, hostnames and ports.
- Apply network-level egress restrictions.
- Require authentication and authorization for internal administrative services.
- Avoid trusting requests based solely on their network origin.
- Monitor unusual server-side request patterns.

## 7. What I Learned

The previous lab demonstrated that SSRF can expose the application server itself.

This lab expanded that understanding: the same weakness can expose other back-end systems.

The key lesson is that network accessibility should never be treated as proof of authorization.

## 8. Ethics

Testing performed exclusively in the intentionally vulnerable PortSwigger Web Security Academy environment.
