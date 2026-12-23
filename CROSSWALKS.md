# External crosswalks for the v2.0 draft

These are informative links for reviewers. Each row identifies a related question, the [scorecard criteria](SCORECARD-v2.0-draft.md) to inspect and a check or limitation. None establishes equivalence, adoption, compliance or endorsement.

## Agent Baseline

Source [Agent Baseline draft controls at 10521d5](https://github.com/agentbaseline/agentbaseline/blob/10521d56088e1f3b0b4a91603c2c0e07d7250822/whitepaper/controls.yaml). This comparison covers all 35 controls at that revision. An issue proposing a control does not establish its inclusion. The mapping updates the earlier comparison in [issue 56](https://github.com/agentbaseline/agentbaseline/issues/56) for this draft only.

| Control | Related criteria | Review question or residual |
|---|---|---|
| DIS-01 | EQ-1.2 | Identify each agent. Check deployment identifiers separately. |
| DIS-02 | EQ-1.2 | Accountability overlaps. Record business purpose and risk classification separately. |
| DIS-03 | EQ-1.2, EQ-6.2 | Attribution alone leaves exception status, owner and expiry open. |
| DIS-04 | EQ-6.5 | Instruction intake covers only a subset of the component inventory. |
| DIS-05 | EQ-1.3, EQ-6.5 | Dependency and intake evidence omit some approved versus observed component comparisons. |
| DIS-06 | EQ-3.5, EQ-4.4 | Task authority evidence does not enumerate all available credentials and access. |
| DIS-07 | No direct mapping | No explicit reconciliation across discovery sources. |
| CON-01 | EQ-6.5 | Instruction admission is narrower than deployment admission. |
| CON-02 | EQ-4.6 | Check cumulative effects. Capability combination analysis before use needs separate evidence. |
| CON-03 | EQ-4.2 | Non-bypassability does not establish isolation from the host or other projects. |
| CON-04 | EQ-4.4 | Task bounds leave the detailed runtime confinement profile open. |
| AUT-01 | EQ-1.2, EQ-3.2, EQ-3.5 | Demonstrate a distinct executing identity and its relationship to the initiator. |
| AUT-02 | EQ-4.3, EQ-4.4, EQ-4.6 | Check purpose, target and parameters at the gate. The cumulative ledger adds a separate check. |
| AUT-03 | EQ-2.2, EQ-4.5, EQ-4.6 | Follow origin and downstream grants. Verify every delegate’s authority is bounded by its caller. |
| AUT-04 | EQ-4.4 | Task scope alone provides no evidence of just-in-time issuance or secret handling. |
| AUT-05 | EQ-4.3, EQ-5.3, EQ-5.5 | Review the approval binding and independence. Confirm threshold selection and separation of roles. |
| AUT-06 | EQ-1.5, EQ-4.3, EQ-4.6 | Coverage includes missing evidence, context and reservations. Test all circuit-breaking conditions separately. |
| AUT-07 | EQ-3.5, EQ-5.3 | Identity evidence and approval alone leave step-up conditions open. |
| AUT-08 | EQ-4.4, EQ-5.3 | Temporary elevation, expiry and grant withdrawal need additional evidence. |
| AUT-09 | EQ-3.5 | Recorded identity strength alone cannot demonstrate sender-constrained use. |
| OBS-01 | EQ-2.1, EQ-3.1, EQ-3.2 | Inspect telemetry fields against each deployment, component and tool requirement. |
| OBS-02 | EQ-2.2, EQ-3.2 | Verify stable end-to-end correlation across all participating services. |
| OBS-03 | EQ-6.4 | Drift monitoring overlaps. Compare detection scope and thresholds. |
| OBS-04 | EQ-4.8, EQ-6.4 | An outcome discrepancy may expose misuse. Check timely detection of permitted yet harmful activity separately. |
| OBS-05 | EQ-2.1, EQ-3.4, EQ-4.8 | Reconstruct intent, authority and effect. Verify the complete evidence chain for each material outcome. |
| OBS-06 | EQ-3.1, EQ-3.3, EQ-3.4 | Integrity and scoped completeness overlap. Check redaction, retention, encryption and access policy separately. |
| VAL-01 | EQ-4.7 | Agent testing covers intended context, adversarial cases, expectations and change triggers. Inspect cases for each deployed configuration. |
| VAL-02 | EQ-4.7 | Component release testing has its own scope. Require results for every releasable first-party version. |
| VAL-03 | EQ-3.6 | Artifact assurance uses the human work baseline. Inspect applicable security, quality and licensing results. |
| VAL-04 | EQ-4.8 | Validate business outputs after completion. For high-impact or irreversible actions inspect the additional check before finalization. |
| RES-01 | EQ-1.1, EQ-1.4, EQ-4.3 | Check containment availability and measure revocation latency for all sessions and grants. |
| RES-02 | EQ-6.5 | Admission controls alone leave quarantine of deployed component versions open. |
| RES-03 | EQ-1.3, EQ-3.4 | Dependency and verification records support investigation. Confirm affected customers, resources and transactions separately. |
| RES-04 | EQ-4.3, EQ-5.2 | Stopping unsafe releases does not demonstrate a functioning non-agent fallback. |
| RES-05 | EQ-6.5 | Re-admission covers changed instructions. Check other kinds of component changes separately. |

No direct reverse mapping is claimed here for EQ-2.3, EQ-2.4, EQ-4.1, EQ-5.1, EQ-5.4, EQ-6.1, EQ-6.3. EQ-5.4 addresses earned autonomy within this scorecard.

## NIST SI RMF 2.0

Source [NIST SP 2400-101 initial public draft, 9 December 2026](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf). These selected references use the draft’s own section and subcategory numbers. The implementation checks in the right column are our interpretation.

| Draft location | Related criteria | Scope and limits |
|---|---|---|
| §3.3 | EQ-3.5, EQ-4.3, EQ-4.4, EQ-4.6 | Compare permissions and traceability. Test per-event reservations, identity strength and release ordering separately. |
| GOVERN 3.2, MAP 2.2, MAP 3.5 | EQ-5.2, EQ-5.3, EQ-5.5 | Oversight roles inform the review. Check actual authority, time, information and ability to intervene. |
| MEASURE 2.1, 2.3, 2.7 | EQ-3.6, EQ-4.7 | Testing methods, operating conditions and security evaluation inform the tests. Require version-specific results. |
| MEASURE 2.4, 2.5 | EQ-4.8, EQ-6.4 | Monitoring and validity connect to outcome checks. Validate each business effect in scope separately. |
| MEASURE 2.8, 2.9 | EQ-2.1, EQ-2.2, EQ-3.4 | Transparency and explanation inform decision records. Independent population reconciliation requires additional evidence. |
| MANAGE 2.4 | EQ-1.4, EQ-4.3 | Disengagement relates to containment. Demonstrate that the stop path survives a capture outage. |

## New York State Department of Financial Services

Source [Request for Information Regarding Consumer-Facing Agentic AI, 3 December 2026](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI). These selected question numbers help organize evidence for a response. The RFI asks for information. The scorecard supplies no determination of regulatory standing.

| Request | Related criteria | Evidence and limits |
|---|---|---|
| 10 | EQ-2.1, EQ-6.5 | Request retention. Identify actual data holders, use, retention and access conditions separately. |
| 11 | EQ-3.2, EQ-3.5 | Distinguish human and agent actions and show how attribution was verified. |
| 12 | EQ-2.1, EQ-2.2, EQ-3.4 | Reconstruct the decision basis and inspection limits. A model explanation alone is insufficient. |
| 13 | EQ-4.3, EQ-4.4, EQ-4.6 | Bind consumer authority to the permitted acts and their cumulative effect. |
| 14 | EQ-5.5, EQ-4.8 | Check information available to the consumer. An internal reviewer may have different information and authority. |
| 15 | EQ-3.4, EQ-3.5, EQ-5.3 | Trace permission from grant through transmission and retention. Evaluate the consumer-facing process separately. |
| 17 | EQ-1.4, EQ-4.3, EQ-4.6 | Identify who in the stack can prevent unauthorized activity and test intervention. |
| 18 | EQ-4.7, EQ-6.5 | Test misleading content. Technical tests alone cannot explain commercial incentives or all conflicts of interest. |
| 19 to 21 | EQ-1.2, EQ-1.3, EQ-4.5 | Trace external and embedded agents. Identify vendor-specific limits on observation and intervention. |
| 23 | EQ-3.6, EQ-4.7 | Testing supplies evidence for selected mitigations. Consumer cyber risk needs a wider assessment. |
