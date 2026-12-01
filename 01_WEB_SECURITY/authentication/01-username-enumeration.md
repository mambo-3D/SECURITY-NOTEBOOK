# Username Enumeration via Different Responses

## Lab Information
- Platform: PortSwigger Web Security Academy
- Category: Authentication
- Difficulty: Apprentice
- Status: SOLVED
- Vulnerability: Username Enumeration

## Objective

Identify a valid username by observing differences in server responses to failed login attempts.

## Investigation

### 1. Request interception

Used Burp Suite Proxy to capture the login request.

Observed:
- HTTP method: POST
- Endpoint: /login
- Content-Type: application/x-www-form-urlencoded
- Parameters: username and password

### 2. Baseline response

Submitted an invalid username.

Observed:
- HTTP status: 200 OK
- Response message: Invalid username

### 3. Username investigation

Used Burp Intruder with the supplied candidate username list.

Observed:
- Most candidates returned Invalid username.
- One candidate produced a different response.
- The candidate was identified as `asia`.
- The response changed to Invalid password.
- Response length differed by 2 bytes.

### 4. Password investigation

Kept the username fixed and tested the supplied candidate password list.

Successfully authenticated and accessed the account page.

## Root Cause

The application revealed whether a username existed through differences in its login responses.

## Security Lessons

1. Login errors should not reveal whether an account exists.
2. HTTP status codes alone are insufficient when testing authentication.
3. Response bodies and lengths can reveal differences.
4. Test one variable at a time to isolate the cause.

## Defensive Recommendations

- Use generic authentication error messages.
- Normalize responses where practical.
- Apply appropriate rate limiting.
- Monitor suspicious authentication activity.

## What I Learned

I learned how to capture login requests, inspect HTTP responses, compare response lengths, and identify username enumeration.

Most importantly, I learned to establish a baseline before investigating anomalies.

## Skills Practiced

- Burp Suite Proxy
- Burp Suite Intruder
- HTTP request/response analysis
- Authentication testing
- Controlled testing

## Ethics

Testing performed exclusively in the PortSwigger Web Security Academy lab environment.
