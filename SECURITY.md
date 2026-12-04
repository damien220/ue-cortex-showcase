# Security

## Reporting

Report problems privately through GitHub's "Report a vulnerability" (private security advisories). Do not open a public issue.

## In scope

- The plugin's tool policy and approval gate
- Handling of untrusted log and tool output
- Readiness checks
- Anything that lets a `cortex_*` call do more than documented

## Out of scope

- Epic's Unreal MCP server and toolsets (report to Epic)
- Your assistant (report to its maker)

## Facts about the design

The plugin opens no port of its own, makes no model calls and has no write tool.

## What happens next

The report is acknowledged, fixed in a Fab update, and the reporter is credited if they want. This repository contains no secrets; if you find one, report it the same way.
