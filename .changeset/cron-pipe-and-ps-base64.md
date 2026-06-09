---
"@gendigital/sage-core": patch
---

Add two obfuscation/persistence bypass rules: CLT-PERSIST-009 flags piping into crontab (`... | crontab -`), the stdin cron-install form that CLT-PERSIST-002 misses, and CLT-WIN-OBFUS-017 flags PowerShell inline base64 decoding via `[Convert]::FromBase64String`, the in-script bypass of the `-EncodedCommand` detection (CLT-WIN-OBFUS-001).
