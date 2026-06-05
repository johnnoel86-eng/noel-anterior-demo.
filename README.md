# Clinical Policy → Structured Reasoning

A worked demonstration of turning a prior-authorization policy into
machine-checkable clinical logic, then stress-testing it for the places
it breaks and deciding where AI can act alone and where a clinician has
to stay in the loop.

**Live demo:** <your-link-here>

## Why
Prior authorization is one of the largest sources of administrative waste
in US healthcare, and it's where clinical AI is moving fastest. I wanted to
work the actual problem end to end rather than just talk about it: take a
real-shaped clinical policy and show how I'd digitize it responsibly.

## What it covers
- **Structured representation:** decomposing policy prose into atomic,
  source-cited criteria with explicit override and exception precedence
- **Reasoning graph:** a decision flow with three terminal states
  (approve / deny / route-to-clinician), not two
- **Edge cases:** the ambiguities and logic gaps a clinician's eye catches
  that a flat rules engine misses
- **The AI layer:** schema-constrained extraction, the specific ways LLMs
  fail on clinical policy, a validation/QA approach, confidence-based
  human-in-the-loop escalation, and evaluation weighted for asymmetric
  clinical risk (a wrong denial is worse than a wrong approval)

## Example used
Advanced imaging (MRI lumbar spine) prior authorization. The policy is
illustrative and synthesized from standard appropriateness criteria,
not any payer's verbatim text.

## About
Built by Noel Pallekonda, MD, MPH (Health Policy & Management, NYU).
Co-founder of DoxiHealth, a claims-driven healthcare venture.
