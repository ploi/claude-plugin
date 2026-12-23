---
name: security-check
description: Check the servers in a Ploi account for vulnerabilities, missing security updates, required reboots and end-of-life software, then propose fixes. Use when the user asks about the security, patches or CVEs of their Ploi servers.
argument-hint: "[server name or CVE]"
---

# Security check on Ploi

Requested scope: $ARGUMENTS

Use the tools of the Ploi MCP server. If they are unavailable or ask for authentication, tell the user to run `/mcp`, pick ploi and choose Authenticate, then stop.

## 1. Look

- **Everything.** Call `get-security-summary`, then `list-security-servers` with level `critical` and again with `warning`. Call `list-vulnerabilities` with its default status, which returns what is exploited or fixable.
- **One server.** Find its ID with `list-servers`, then call `get-server-security` and `list-vulnerabilities` with that `server_id`.
- **One CVE.** Call `get-vulnerability`.

Lists have a limit. Compare the number of rows with the totals in the summary, and say so when you show only a part. When a server is marked `stale`, its data is old. Mention the `checked_at` time, and offer `recheck-server-security`.

## 2. Report

Order the findings by what the user can do about them.

1. Vulnerabilities that attackers already exploit.
2. Fixable vulnerabilities and security releases.
3. Servers that need a reboot, or services that still run a replaced library.
4. End-of-life software and certificates that expire soon.

Group vulnerabilities by package and name the servers. Vulnerabilities with status `waiting` have no released fix. Give their count in one line and do not present them as urgent. If nothing needs action, say that and stop.

## 3. Propose fixes

| Finding | Tool | Effect |
| --- | --- | --- |
| Updates available | `run-server-updates` | Installs updates, services can restart |
| Services run an old library | `restart-outdated-services` | Short interruption of those services |
| Reboot required | `restart-server` | All sites on the server go down for a few minutes |

Vulnerable application packages need an update in the project itself, through Composer or npm. A server update does not fix them.

Name the exact servers and the effect, and wait for approval before you run any of these. Approval for updates does not cover a reboot. Ask for that separately.

## 4. Fix and verify

Start with one server when several run the same kind of workload, and continue when it is healthy. The tools queue work and return at once, so a queued update is not a finished one.

Check `operations` in `get-server-security` to see what is running. When it is done, call `recheck-server-security`, wait a few minutes and read `get-server-security` again. Report what is fixed and what is left, based on that new check. After a reboot, wait until `get-server` reports `active` before you do anything else on that server.
