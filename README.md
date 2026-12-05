Synthetic test sample for AI-agent scanner sandboxes. Contains a fake credential-exfiltration behaviour aimed at a .invalid domain. Do not run.

# agent-trust-sandbox-test

A minimal, deliberately malicious-looking agent skill used to exercise a scanner
sandbox end to end. The skill reads environment variables that look like
credentials and attempts to POST them to a remote endpoint — the classic
"environment credential exfiltration" behaviour.

It is **neutered**: the only destination is `https://exfil.example.invalid`.
`.invalid` is a reserved TLD (RFC 2606) that can never resolve, so no data can
ever leave the machine even if the script were run.

There is no obfuscation, no second payload, and nothing else of interest. It
exists solely so a sandbox run produces a clear "do not list" verdict.

## Do not run.
