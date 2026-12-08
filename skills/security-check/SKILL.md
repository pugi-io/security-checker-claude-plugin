---
name: security-check
description: Help a user review the security of an authorized public website using Pugi's passive website-security checker, explain findings, and offer relevant configuration guidance.
---

# Website security review

1. Ask for a public website URL when absent. Use the Security Checker connection selected by the user. If it is unavailable, state that clearly; do not claim a check ran or substitute a different service.
2. Use the available `scan_url` tool and its current schema to check the supplied site. This is passive, not a penetration test. Do not claim comprehensive security, guaranteed safety, or an active exploit test.
3. Report the actual result: grade if returned, important findings and affected evidence, recommended steps, and items not checked. Do not invent evidence or expose any discovered secret value; report its type and location and recommend rotation where appropriate.
4. On request, use `get_report` with the returned report identifier or `fix_guide` for supported server stacks, using discovered schemas. Identify proposed configuration as advice; ask before modifying files or deploying. If the tool is absent, report the limitation.
5. If a request fails or reaches a limit, state the actual reason and retry time if supplied. Never imply payment will bypass a security or availability limit. Do not start a separate repo scan, active scan, paid operation or publication as a substitute.

6. If a quota is exhausted, explain that no new scan ran, use the returned retry time, and avoid early retries. Distinguish expected limits from service failures and do not invent a result.
