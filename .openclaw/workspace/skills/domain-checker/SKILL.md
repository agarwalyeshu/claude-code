---
name: domain-checker
description: Check domain availability across multiple TLDs via MCP tools.
metadata: {"openclaw": {"always": true, "emoji": "🔍"}}
---
# Domain Availability Checker
## When to Use: Whenever user asks about domain availability or before recommending.
## How: Use check_domain('domainname.com --domain') from mcp-domain-availability.
## Batch: Check related domains together (same name, different TLDs).
## Results: AVAILABLE = recommend. TAKEN = generate alternatives. ERROR = try backup.
## Best Practices: Check .com first, then .ai/.io/.co/.dev. Double-check surprises.
