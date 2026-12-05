# OS Command Injection — Simple Case

## Lab Information
- Platform: PortSwigger Web Security Academy
- Category: OS Command Injection
- Difficulty: Apprentice
- Status: SOLVED

## Investigation

Captured a stock-check request using Burp Suite Proxy.

Endpoint:
POST /product/stock

The request contained product and store parameters.

## Technical Observation

The application incorporated user-controlled input into an operating-system command.

Testing demonstrated that unintended command execution was possible.

The `whoami` command returned the username of the operating-system account executing the process.

## Root Cause

The application improperly handled user input before passing it to the operating-system shell.

## Security Lessons

1. User input must not be treated as trusted shell instructions.
2. Avoid constructing operating-system commands through string concatenation.
3. Prefer safe APIs that separate executable names and arguments.
4. Apply strict input validation.
5. Run applications with minimum necessary permissions.
6. Avoid returning sensitive command output to users.

## Tools Used

- Burp Suite Proxy
- Burp Suite Repeater
- HTTP request/response analysis

## What I Learned

I learned how user-controlled input can influence operating-system commands and how command execution can expose information about the server's execution environment.

## Ethics

Testing performed exclusively in PortSwigger Web Security Academy.
