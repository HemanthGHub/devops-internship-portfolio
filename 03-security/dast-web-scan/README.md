# DAST Workflow using Burp Suite and Acunetix

## What is DAST?
Dynamic Application Security Testing (DAST) tests a running web application from the outside, using its requests and responses.

> This page describes the workflow only. It contains no target details, screenshots or findings. Test only applications that you own or have written permission to test.

## Tools
| Tool | Used for |
|------|----------|
| Burp Suite Community Edition (Proxy, HTTP history) | Viewing and reviewing web requests and responses |
| Burp Sequencer | Analysing the randomness of session tokens |
| Acunetix | Automated web vulnerability scanning and reporting |

## Workflow
1. **Agree the scope:** get permission and agree the target, timing and limits.
2. **Map the application:** browse it through Burp Proxy and review the HTTP history.
3. **Review responses:** check cookie settings and security headers.
4. **Analyse session tokens:** capture a sample in Sequencer and review the results.
5. **Run an automated scan:** choose a suitable Acunetix scan profile.
6. **Validate alerts:** treat scanner alerts as items to verify.
7. **Report privately:** record severity, evidence, limitations and fixes.
8. **Retest:** check again after the fixes.

## What I Learned
- A scanner alert is not the same as a verified vulnerability
- A scan with no high-severity alerts does not prove that an application is secure
- Statistical token tests show randomness, not complete session security
- Cookies, tokens and client findings must be kept private
