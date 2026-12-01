# 2FA Simple Bypass

## Lab Information
- Platform: PortSwigger Web Security Academy
- Category: Authentication
- Difficulty: Apprentice
- Status: SOLVED
- Vulnerability: Broken 2FA Implementation

## Objective

Access an account page without completing the second authentication factor.

## Investigation

### 1. Authentication flow

Observed a two-stage login process:

Stage 1:
- Username and password verification.

Stage 2:
- Additional verification code.

### 2. Behaviour observed

The application allowed access to the account page before the second verification stage had been completed.

I manually navigated to the account page and changed the account identifier in the URL.

The application returned Carlos's account page.

The lab confirmed successful completion.

## Root Cause

The application failed to enforce completion of the second authentication factor before granting access to a protected resource.

The session was effectively treated as fully authenticated after the initial credential check.

## Security Lessons

1. Completing password verification does not mean MFA is complete.
2. Client-side navigation must not determine authentication state.
3. Protected endpoints must enforce full authentication server-side.
4. Account identity must be securely associated with the authenticated server-side session.

## Defensive Recommendations

- Track pending MFA and completed authentication as separate session states.
- Deny protected resources until MFA verification succeeds.
- Enforce authentication checks on every protected endpoint.
- Derive account identity from trusted server-side session data.

## What I Learned

I discovered that an authentication process can appear to require two factors while the server actually grants access after only the first.

I also learned that changing a URL is not automatically a vulnerability. The underlying issue is the server's failure to enforce the required security checks.

## Skills Practiced

- Authentication flow analysis
- Session-state reasoning
- URL and request inspection
- Access-control reasoning
- Security logic analysis

## Ethics

Testing performed exclusively in the PortSwigger Web Security Academy lab environment.
