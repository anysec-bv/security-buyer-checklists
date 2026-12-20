# DDoS stress test authorization checklist

A search for "DDoS stress test" returns two kinds of seller: firms that run authorized tests against infrastructure you own, and booter or stresser services that sell attack traffic to whoever pays. The traffic can look alike. Authorization, control and the deliverable are what differ.

Aiming attack traffic at infrastructure you do not own, or have not been authorized to test, is unlawful in most jurisdictions. This checklist is a buyer's framework, not legal advice, and it does not describe how to run an attack.

## Provider or booter?

| Check | Legitimate provider | Warning sign |
|---|---|---|
| Ownership | Asks who controls the domains, IP ranges and cloud accounts, and wants it in writing | Accepts any target you type in |
| Written authorization | Signed authorization and rules of engagement before any traffic | Payment and a target form are the whole process |
| Defined scope | Names targets, attack layers and exclusions | "Unlimited tests", no exclusions |
| Controls | Traffic ceiling, ramp steps, test windows, a named person who can stop it | A start button and a duration |
| Deliverable | A report on how your defenses behaved | A dashboard of traffic sent |

## What the quote must contain

- [ ] **Scope**: hostnames, IP ranges and layers (network, transport, application) in and out.
- [ ] **Authorization and ownership**: who signs for the assets; how CDN, cloud and payment components owned by others are handled.
- [ ] **Coordination** with your mitigation and hosting providers, whose testing policies may require advance notice.
- [ ] **Safety controls**: traffic ceiling, stepped ramp-up, test window outside peak, stop conditions with a named person on each side.
- [ ] **Traffic source**: generated from infrastructure the provider controls, touching nothing beyond the agreed targets.
- [ ] **Data handling**: what is captured, where it is stored, when it is deleted.
- [ ] **Deliverable**: per vector, what reached the origin, what mitigation absorbed, how long detection and mitigation took, and remediation priorities.

A quote missing authorization, coordination or safety controls is incomplete, not cheap.

## Questions for the first call

- Who has to sign before the first packet is sent, and how do you confirm they can?
- Which of our third-party components need permission, and who requests it?
- What is the largest step in your ramp, and what makes you stop?
- If our mitigation vendor raises an alert, who talks to them?
- What does your report show that a traffic graph does not?

Full guide: [Choosing a DDoS stress testing provider: authorized test or booter?](https://xanysec.com/blog/ddos-stress-testing-provider-authorized-test-vs-booter/)

---
© AnySec B.V · [CC BY 4.0](../LICENSE) · https://xanysec.com/
