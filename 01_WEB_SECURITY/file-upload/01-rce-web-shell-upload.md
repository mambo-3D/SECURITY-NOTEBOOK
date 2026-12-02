# Remote Code Execution via Web Shell Upload

## Lab Information

- Platform: PortSwigger Web Security Academy
- Category: File Upload Vulnerabilities
- Difficulty: Apprentice
- Status: SOLVED
- Date: 2 December 2026

## 1. Objective

Understand how insecure file-upload functionality can allow server-side code execution.

## 2. Initial Investigation

The application provided an avatar-upload feature.

I uploaded an image and returned to the account page.

A preview of the uploaded image appeared on the page.

This demonstrated two operations:

1. Uploading and storing a file.
2. Retrieving the stored file for display.

## 3. Technical Observation

The browser displays uploaded images by requesting the stored resource.

The important distinction is that the server must decide how to handle the requested file.

A normal image should be returned as static content.

A server-side script may instead be interpreted and executed if the server is configured to handle that file type.

## 4. Vulnerability

The lab demonstrated Remote Code Execution through insecure file-upload handling.

The application failed to adequately validate uploaded files and allowed server-side code to be executed from the upload location.

## 5. Root Cause

Two security failures contributed:

- Insufficient validation of uploaded file types.
- An upload environment that permitted execution of uploaded server-side scripts.

## 6. Security Lessons

1. File extensions alone cannot establish file authenticity.
2. Client-provided MIME types should not be trusted.
3. File storage and file execution are separate operations.
4. User-uploaded content should not be executable.
5. A file preview is not evidence that the upload mechanism is secure.

## 7. Defensive Recommendations

- Use strict file-type allowlists.
- Validate actual file contents.
- Decode and re-encode supported image formats.
- Generate server-controlled filenames.
- Store uploads outside executable web directories where possible.
- Disable script execution in upload locations.
- Restrict file sizes and permissions.
- Serve uploaded content using safe content types.

## 8. What I Learned

I learned that accepting an uploaded image is only one part of the application lifecycle.

The server must also safely store, retrieve and serve uploaded content.

The most important lesson was understanding the difference between returning a file and executing it.

## 9. Skills Practiced

- File-upload analysis
- HTTP request/response inspection
- Burp Suite
- File-handling security
- Server-side execution concepts
- Defensive web application design

## 10. Ethics

Testing performed exclusively in the intentionally vulnerable PortSwigger Web Security Academy environment.
