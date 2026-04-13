# TOOLS.md - DomainFinder Tool Usage Guide

## 1. Domain Availability Checker (MCP: mcp-domain-availability)
Purpose: Check domain availability across 50+ TLDs
When: ALWAYS before recommending any domain
How: check_domain('example.com --domain')
Notes: DNS + WHOIS verification. Rate limits apply.

## 2. WHOIS Checker (MCP: whodis-mcp-server)
Purpose: Backup availability checker
When: Primary MCP fails, or for verification
How: check-domain-availability(['domain1.com', 'domain2.ai'])

## 3. Web Browser Tool
Purpose: Visit registrar sites for pricing/verification
When: Need exact pricing or final verification

## 4. Bash/Exec Tool
Purpose: DNS lookups for verification
How: dig example.com / whois example.com / nslookup example.com

## Rules
1. NEVER recommend without checking availability first
2. Batch check for efficiency (5+ domains)
3. Always try backup if primary fails
4. Present with clear AVAILABLE/TAKEN indicators
