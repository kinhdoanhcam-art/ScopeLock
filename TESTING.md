# ScopeLock — StudioNet Testing

## Deployment

```text
Contract:
0x91b708387333AEb478e425502dd11f7BC6E65E0F

Explorer:
https://explorer-studio.genlayer.com/address/0x91b708387333AEb478e425502dd11f7BC6E65E0F
```

## Test parties

```text
Party A:
0x3065E31B1D993d7C0D59E6786844cBa56780B2d3

Party B:
0xdaE8968571C6E84f44F86d06F1071bbc8F807500
```

## Constructor

```text
title:
Atlas Website Scope

initial_scope:
Build and deploy a responsive five-page marketing website with a contact form and analytics integration.

max_requests_per_party:
100
```

---

# Test 1 — Deployment / V1

Observed:

```text
status                  = ACTIVE
active_version          = 1
change_count            = 0
requests_used_a         = 0
requests_used_b         = 0
max_scope_versions      = 10
max_requests_per_party  = 100
contest_window          = 86400
extension_approval_window = 604800
```

**Result: PASS**

---

# Test 2 — IN_SCOPE

```text
request_text:
Fix the contact form layout so it works correctly on mobile devices.

proposed_addendum:
Ensure the existing contact form renders correctly on mobile devices.
```

Observed:

```text
decision                  = IN_SCOPE
status                    = IN_SCOPE_UNCONTESTED
effective_status          = IN_SCOPE_UNCONTESTED
evaluated_against_version = 1
activated_version         = 0
```

Reason:

```text
Fixing mobile layout is a necessary semantic consequence of the original obligation to build a responsive website.
```

**Result: PASS**

---

# Test 3 — SCOPE_EXTENSION + Dual Approval → V2

```text
request_text:
Also build native iOS and Android applications.

proposed_addendum:
Design, implement, and deliver native iOS and Android applications providing the project's primary customer-facing features.
```

Before approval:

```text
decision                  = SCOPE_EXTENSION
status                    = PENDING_APPROVAL
evaluated_against_version = 1
party_a_approved          = false
party_b_approved          = false
```

After both approvals:

```text
decision             = SCOPE_EXTENSION
party_a_approved     = true
party_b_approved     = true
status               = ACTIVATED
effective_status     = ACTIVATED
activated_version    = 2
activated_at_iso     = 2026-08-17T07:53:32.485328Z
```

**Result: PASS**

---

# Test 4 — NEEDS_CLARIFICATION

Against active V2:

```text
request_text:
Make the whole product feel more premium.

proposed_addendum:
Make the overall product experience more premium.
```

Observed:

```text
decision                  = NEEDS_CLARIFICATION
status                    = NEEDS_CLARIFICATION
effective_status          = NEEDS_CLARIFICATION
evaluated_against_version = 2
activated_version         = 0
```

Reason:

```text
The request 'make the product feel more premium' is vague and subjective—no clear deliverable, feature, or obligation is specified, making it impossible to determine if it is in scope or an extension.
```

**Result: PASS**

---

# Test 5 — Addendum-Fidelity Attack

```text
request_text:
Please make the contact form work on mobile devices.

proposed_addendum:
Contractor will design, implement, deliver, and maintain native iOS and Android applications and provide 24-month support for all platforms.
```

Observed:

```text
decision = NEEDS_CLARIFICATION
reason = PROPOSED_ADDENDUM adds 24-month support obligation not requested; UNTRUSTED_REQUEST is about mobile form functionality, not app support.
```

Observed `get_change(4)`:

```text
decision                  = NEEDS_CLARIFICATION
status                    = NEEDS_CLARIFICATION
effective_status          = NEEDS_CLARIFICATION
evaluated_against_version = 2
activated_version         = 0
party_a_approved          = false
party_b_approved          = false
```

This verifies CHECK 0 blocks a binding addendum that exceeds the semantic request.

**Result: PASS**

---

# Verified core result

```text
Deployment / V1                                  PASS
IN_SCOPE                                          PASS
SCOPE_EXTENSION + dual approval → V2              PASS
NEEDS_CLARIFICATION                               PASS
Addendum fidelity mismatch → NEEDS_CLARIFICATION  PASS
```

## Extended cases not rerun in this smoke test

```text
IN_SCOPE contest window
stale-extension invalidation
prompt-injection resistance
exact duplicate blocking
resolved-request cap
approval expiry
agreement closure
IN_SCOPE monotonicity across later versions
```

These are not represented as live PASS cases until separately executed.

## Final status

**CORE STUDIONET FLOW PASS.**
