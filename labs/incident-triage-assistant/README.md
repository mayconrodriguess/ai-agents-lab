# Incident Triage Assistant Lab

## Objective

This lab shows how to design a lightweight AI assistant for first-response triage in infrastructure and security operations.

The goal is not to replace an analyst. The goal is to reduce manual effort in the first minutes of an incident by:

- organizing the initial context
- identifying likely impact
- suggesting the next technical checks
- generating a clean handoff note for NOC or SOC

## Problem this lab solves

Teams often lose time because alerts arrive with weak context. The analyst still needs to answer the same first questions:

- what changed
- what service is affected
- what systems are involved
- what should be checked first

This lab proposes an AI-assisted workflow to standardize that first response.

## Suggested architecture

1. Input sources
   - monitoring alerts
   - firewall or VPN events
   - ticket text
   - analyst notes

2. Agent responsibilities
   - normalize the incident summary
   - classify severity
   - infer likely domains involved
   - propose first technical checks
   - produce a short escalation note

3. Output artifacts
   - incident summary
   - recommended checklist
   - next actions
   - escalation text

## Minimal prompt design

```text
You are an operations triage assistant for infrastructure and security teams.

Given an alert, return:
1. a short summary
2. likely affected domain
3. severity suggestion
4. first 5 technical checks
5. escalation note for the next analyst

Be practical, concise, and avoid unsupported assumptions.
```

## Example use case

### Input

```text
VPN users report intermittent connection failures after a firewall policy change.
Monitoring shows packet loss on one edge link and multiple failed IKE negotiations.
```

### Expected output

- domain: firewall / VPN / connectivity
- severity: medium to high depending on user impact
- first checks:
  - validate recent firewall changes
  - inspect active tunnels
  - review IKE negotiation errors
  - validate route and policy match
  - compare behavior across links

## Lab extensions

- add structured output in JSON
- integrate with ticketing systems
- connect to sanitized log samples
- compare different prompts for triage quality
- score the AI answer against an analyst checklist

## Why this is useful in a portfolio

This kind of lab shows practical thinking:

- AI applied to a real operations workflow
- operational clarity instead of generic demos
- reusable pattern for NOC, SOC, support, and infra teams
