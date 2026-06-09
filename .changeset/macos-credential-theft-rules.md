---
"@gendigital/sage-core": patch
---

Add two macOS credential-theft rules: CLT-MAC-FILE-011 flags access to Chromium/Firefox browser credential stores (Login Data, logins.json, Cookies) — mirroring the existing Windows rule CLT-WIN-FILE-010, since macOS previously covered Safari only — and CLT-MAC-CRED-009 flags copying a Keychain file via a file-copy command (cp/rsync/mv/scp/ditto) as exfiltration prep.
