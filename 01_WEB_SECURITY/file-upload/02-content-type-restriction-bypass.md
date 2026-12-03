# Web Shell Upload via Content-Type Restriction Bypass

## Lab Information
- Platform: PortSwigger Web Security Academy
- Category: File Upload Vulnerabilities
- Difficulty: Apprentice
- Status: SOLVED

## Objective
Understand how trusting client-controlled Content-Type headers can undermine file-upload restrictions.

## Vulnerability

The application used the uploaded file's Content-Type header as part of its file-type validation.

However, this header is supplied by the client and cannot independently prove what the file actually contains.

## Root Cause

The application relied on an untrusted declaration instead of adequately validating the uploaded file's actual contents.

## Security Lessons

1. Client-provided MIME types are not trustworthy.
2. File extensions are not proof of file type.
3. File signatures provide useful evidence but are not sufficient alone.
4. Uploaded files should be validated using multiple independent checks.
5. Uploaded content should not be executable by the web server.

## Defensive Recommendations

- Apply strict file-type allowlists.
- Verify actual file contents.
- Decode and re-encode supported image formats.
- Store uploads outside executable directories.
- Disable script execution in upload locations.
- Apply appropriate file permissions and size restrictions.

## What I Learned

I learned that checking a file's declared Content-Type does not establish that its contents are genuinely an image.

The server must independently validate uploaded content.

## Ethics
Testing performed exclusively in PortSwigger Web Security Academy.
