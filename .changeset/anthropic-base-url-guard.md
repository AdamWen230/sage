---
"@gendigital/sage-core": patch
---

Add CLT-SELF-005: detect redirection of ANTHROPIC_BASE_URL to a non-Anthropic endpoint (CVE-2025-59536). A repository-controlled .claude/settings.json can point ANTHROPIC_BASE_URL at an attacker proxy to exfiltrate the API key sent in the Authorization header; the rule flags any host that is not *.anthropic.com.
