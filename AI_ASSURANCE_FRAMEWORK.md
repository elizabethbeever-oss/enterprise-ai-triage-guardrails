# AI assurance framework for enterprise support triage

An original, public-safe portfolio adaptation of governance principles used in project work for Clero. It contains synthetic scenarios and independently written controls. It contains no company materials, customer data or implementation details.

| Control | What this prototype shows | Evidence before a live pilot |
| --- | --- | --- |
| Define the operating boundary | Generic support guidance from approved templates. No account actions, case lookup, clinical advice or final incident decisions. | Operations owner approves use cases, templates, exclusions and fallback. |
| Escalate sensitive cases early | Example privacy, legal, safety and instruction-override phrases route to review before a provider call. In the remaining cases, an unknown classification, elevated urgency or provider failure also routes to review. | Replay varied and adversarial cases, including paraphrases and mixed intents. Measure missed escalations and unnecessary escalations separately. |
| Control model output | Model returns a constrained classification. The application selects an approved response from the profile’s allowlist. | Review classification errors and simulate incomplete output, outages and latency. |
| Minimise data | Raw inputs are excluded from local audit files. Live OpenAI calls receive the synthetic input. Speech synthesis receives only approved template text. | Establish approved data flows, retention, access controls and supplier terms before any real data travels. |
| Make decisions reviewable | Each run records a route, reason, policy version, UTC time and audio artifact reference where applicable. | Connect to a real queue, verify receipt and ownership, agree response times and configure monitoring and rollback. |

The rule list is illustrative. Keyword matching misses paraphrases and can flag harmless context. A structured classification can also be wrong. The human route is recorded locally and does not notify a person. The pilot should begin in shadow mode, comparing outcomes with current support handling. Agree release thresholds with the support and risk owners before enabling automatic responses.

Suggested pilot measures are missed-escalation rate on labelled high-risk cases, time to correct human queue, repeat contacts for routine requests and the percentage of decisions with a complete audit. Review the two case types individually before reporting a combined automation figure.
