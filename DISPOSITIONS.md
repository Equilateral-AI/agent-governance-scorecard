# Disposition Log

**Record of the disposition of every proposal received for the Agent Governance Scorecard.**

> **Status: proposed dispositions, published with the v2.0 draft for final review.** Each entry below is the maintainer's proposed disposition. Read each original proposal together with its latest dated amendment. Entries become final when the v2.0 draft is adopted. Objections to a disposition are welcome on the linked issue during the final review.

Dispositions use the vocabulary in [CONTRIBUTING.md](CONTRIBUTING.md): **Accepted**, **Accepted with modification**, **Deferred**, **Declined**. Dispositions are made by the named maintainer (James Ford, Equilateral AI). The log is append-only: entries are not deleted, and a changed disposition is recorded as a new dated line on the entry.

The comment window opened on 2026-09-29 and closed on 2026-11-30. It was announced as a v1.1 window. The revised v2.0 draft proposes 12 additional criteria that would expand the scorecard to 33. The proposed changes introduce permanent criterion identifiers and make the evidence standard part of the rating.

Proposals filed in the window labelled scorecard criteria `SC-x.y`. The scorecard now uses `EQ-x.y` (DISP-009). Original labels are shown in each entry.

---

## A. Proposals filed in the window

### DISP-001: Evidence worksheet for human oversight and approval gates

- **Source:** [#2](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/2), filed 2026-09-12 by @Hirakhyzer
- **Proposed disposition:** Accepted with modification
- **Claim:** Add a companion worksheet that helps evaluators collect concrete evidence for the human-oversight and approval-gate criteria. Non-normative.
- **Considered:** The scorecard says what to check for human oversight but not what evidence to collect. The proposed fields record that a gate is present. The maintainer invited a draft on 2026-10-19 and suggested mapping each field to its criterion; no draft has been received.
- **Ruling:** The worksheet is accepted as a non-normative companion and remains open for the contributor's draft. Its presence fields are complemented in this version by the capacity checks under EQ-5.5 (DISP-012). The worksheet is not a condition of adopting v2.0.
- **Affected criteria:** None (companion document). Related: EQ-5.1 to EQ-5.5.

### DISP-002: Evidence field set for Observability criteria

- **Source:** [#4](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/4), filed 2026-09-29 by the maintainer on external feedback; vocabulary terms from astrogilda's `agent-evidence-vocabulary` (CC0)
- **Proposed disposition:** Accepted with modification
- **Claim:** Specify the minimum field set an evidence record must carry to count as auditable: `observation_vantage`, `coverage_denominator`, `does_not_assert`, `schema_version`, and the governance context fields.
- **Considered:** Observability criteria across frameworks can be met by records no outsider can interpret. The fields separate record integrity from claim scope. The proposal was scoped to Dimension 3.
- **Ruling:** Accepted. The field set is placed in the Evidence Standard and applies to evidence for every criterion, not only Dimension 3. It stays format-neutral and does not adopt any registry's controlled value set.
- **Affected criteria:** Evidence Standard (all criteria).
- **2026-12-22 proposed amendment.** Accepted with modification. Extend the field set with the evidence needed for scoped verification, decision context, pre-release capture, reservations and outcome checks. See REV-02 through REV-06 and REV-09.

### DISP-003: Commitment timing and the three-check rubric

- **Source:** Comments on [#4](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/4) by @babyblueviper1, 2026-09-30 and 2026-10-11
- **Proposed disposition:** Accepted
- **Claim:** Nothing in the candidate set establishes that a record was written before the outcome it describes. Check three things: the record carries a commitment anchor, the anchor predates the outcome, and the proof is externally verifiable. A record that fails the second check but declares it in `does_not_assert` is honest and should be rated differently from silence.
- **Considered:** A self-written timestamp cannot show precedence. The contributor published draft text and conformance vectors on the Raknor standard's issue #2; an independent rerun there reproduced the results. The mechanism-level text belongs in that standard. The assessor-facing question belongs here.
- **Ruling:** Accepted. The three checks are the assessor check for EQ-3.4 where precedence is claimed, `commitment_anchor` joins the evidence field set, and the silence / declared limitation / full evidence distinction becomes rating rule 1 of the Evidence Standard.
- **Affected criteria:** EQ-3.4; Evidence Standard.
- **2026-12-22 proposed amendment.** Accepted with modification. Keep the contributor’s three checks. Add a distinct enforcement check for a pre-execution claim under EQ-4.3. Compare bounded times against the effect. See REV-04.

### DISP-004: Independently verifiable evidence

- **Source:** [#5](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/5), filed 2026-10-18 by the maintainer as SC-3.4
- **Proposed disposition:** Accepted
- **Claim:** Governance records can be verified by a party that does not trust the operator, from the exported record and published verification material alone. Verification detects alteration and omission.
- **Considered:** EQ-3.3 requires detection of modification but not that an outsider can reproduce the detection. No comments were received.
- **Ruling:** Accepted as filed.
- **Affected criteria:** EQ-3.4 (new).
- **2026-12-22 proposed amendment.** Accepted with modification. Limit omission detection to an independently established population and require boundary tests. See REV-03.

### DISP-005: Identity assurance recorded

- **Source:** [#6](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/6), filed 2026-10-18 by the maintainer as SC-3.5
- **Proposed disposition:** Accepted
- **Claim:** Evidence records include the method and strength of identity verification for each attributed principal and distinguish cryptographically bound identities from asserted ones.
- **Considered:** EQ-3.1 and EQ-3.2 attribute actions to identities without saying how strongly an identity was established. Earned autonomy (EQ-5.4) assigned to an unverified identity is transferable to an impersonator. No comments were received.
- **Ruling:** Accepted as filed.
- **Affected criteria:** EQ-3.5 (new).

### DISP-006: Agent-output assurance

- **Source:** [#9](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/9), filed 2026-10-18 by the maintainer as SC-3.6
- **Proposed disposition:** Accepted
- **Claim:** Artifacts created or modified by agents are tested against the security, quality and licensing requirements that apply to equivalent human-produced artifacts.
- **Considered:** No other criterion addresses the quality of what agents produce. No comments were received. Placement is open: the criterion was filed under Observability, and a case can be made for Governance Enforcement.
- **Ruling:** Accepted as filed, under Dimension 3. Placement is flagged for the final review; the identifier is provisional until adoption.
- **Affected criteria:** EQ-3.6 (new).

### DISP-007: Cumulative authority evaluation

- **Source:** [#7](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/7), filed 2026-10-18 by the maintainer as SC-4.6
- **Proposed disposition:** Accepted
- **Claim:** The authorization decision considers actions already taken in the same run; a sequence of individually permitted actions that together exceed authority is refused or routed to approval.
- **Considered:** Per-task bounding evaluates each action alone. A read, a summary and an external send can each be in scope and together be an unauthorized disclosure. No comments were received.
- **Ruling:** Accepted as filed. Depends on EQ-4.4 (DISP-010).
- **Affected criteria:** EQ-4.6 (new).
- **2026-12-22 proposed amendment.** Accepted with modification. Replace the same-run boundary with shared accounting across callers, runs and unresolved effects. See REV-06.

### DISP-008: Pre-deployment and periodic adversarial testing

- **Source:** [#8](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/8), filed 2026-10-18 by the maintainer as SC-4.7
- **Proposed disposition:** Accepted with modification
- **Claim:** Agents and their components are tested against adversarial scenarios before deployment, after material changes and at risk-appropriate intervals, with defined expected outcomes and failure thresholds.
- **Considered:** No criterion verified that governance controls withstand adversarial pressure. No comments were received. The maintainer's salience amendment (DISP-015) adds the condition under which the testing must be run.
- **Ruling:** Accepted, with the stated-bound requirement of DISP-015 incorporated into the criterion text.
- **Affected criteria:** EQ-4.7 (new).
- **2026-12-22 proposed amendment.** Accepted with modification. Make version-specific component testing explicit. The new EQ-4.8 separately covers business effects. See REV-02.

---

## B. Maintainer proposals drafted for the window and not filed before it closed

These proposals were prepared during the window and were not filed as issues before 2026-11-30. They are included in the draft directly and logged here so that the final review covers them on the same terms as the filed proposals. Each originates with the maintainer; the disposition process applies to them as to any other proposal.

### DISP-009: Criterion identifiers, EQ-{D}.{N}

- **Proposed disposition:** Accepted
- **Claim:** Give every criterion a permanent identifier of the form EQ-{D}.{N}. Never reuse or renumber. Keep the `SC-` prefix for the Raknor standard only.
- **Considered:** v1.0 carries no identifiers. Filed proposals used `SC-x.y`, which collides with the Raknor standard's control prefix.
- **Ruling:** Accepted. The 21 criteria of v1.0 receive identifiers in published order. New criteria are provisional until adoption.
- **Affected criteria:** All.

### DISP-010: The four criteria cited by filed proposals (EQ-1.5, EQ-4.4, EQ-4.5, EQ-5.4)

- **Proposed disposition:** Accepted
- **Claim:** Adopt external backpressure response (1.5), effective authority bounded per task (4.4), delegation-boundary enforcement (4.5) and earned autonomy (5.4).
- **Considered:** These appeared in the September 2026 draft (branch `v1.1-draft`) and were cited by issues #6, #7 and #8 as though published, but were never filed as proposals. Issues #7 and #6 depend on 4.4 and 5.4 respectively.
- **Ruling:** Accepted with the September draft's text.
- **Affected criteria:** EQ-1.5, EQ-4.4, EQ-4.5, EQ-5.4 (new).

### DISP-011: Governed intake of instruction artifacts

- **Proposed disposition:** Accepted
- **Claim:** Externally sourced instruction artifacts are admitted to a governed run only with recorded source, digest and scan result; a scan that did not run blocks admission; changes trigger re-admission; the loaded set is recoverable.
- **Considered:** Skills, plugins, repository instruction files and tool descriptions change between runs without a deployment action by the operator. Dimension 6 covered change after the fact, not admission. Public tooling shows the intake bar is implementable; it is cited as evidence of feasibility, not as a recommendation.
- **Ruling:** Accepted, with the Yes / Partial / No rating text included.
- **Affected criteria:** EQ-6.5 (new).

### DISP-012: Oversight capacity evidence

- **Proposed disposition:** Accepted with modification
- **Claim:** Add a criterion requiring evidence that the overseer at each gate had effective capacity to depart from the system's recommendation, with five elements, and apply the test when rating the existing Dimension 5 criteria.
- **Considered:** The existing criteria ask whether gates exist, not whether the person at the gate could decide. The draft was unnumbered. Three corrections were made on review: the regulatory announcement it cites is dated 2026-11-11, not 2026-11-14; its statement that the escape rate is unknowable without random review is narrowed to settings where errors are observed only through review, and other outcome evidence is not ruled out; and the authority and information-parity elements are labelled as this scorecard's requirements, not as a paraphrase of any regulator's standard.
- **Ruling:** Accepted as EQ-5.5 at the next free position, with the corrections above. Sources: EDPB news item of 2026-11-11 on its coordinated enforcement action for 2027; Gibbs, Han, Tibshirani and Zrnic, arXiv:2610.31662v1; M. Fink, "Human Oversight under Article 14 of the EU AI Act", SSRN 5147196.
- **Affected criteria:** EQ-5.5 (new); rating of EQ-5.1 to EQ-5.3.

### DISP-013: Enforcement-location qualifier

- **Proposed disposition:** Accepted
- **Claim:** Where evidence is a technical control, state whether it is enforced in the model, in the agent runtime inside the agent's trust domain, or outside the agent's trust domain.
- **Considered:** A model-internal guardrail and an external enforcement point are architecturally different and were indistinguishable in evidence. The qualifier composes with the field set (DISP-002) by adding one field.
- **Ruling:** Accepted as the `enforcement_location` field and rating rule 2. A reference in the draft to a "v1.0.1" of the Raknor standard is removed; the published version is v1.0.
- **Affected criteria:** Evidence Standard (all criteria).

### DISP-014: PRIMER-derived evidence fields

- **Proposed disposition:** Accepted with modification
- **Claim:** Add `mitigation_role`, `linked_mitigations` and `implementation_status` to the field set, with rating consequences, and adopt an observability check as a gate on all evidence.
- **Considered:** `implementation_status` and the observable-action check restate the scorecard's existing rule that roadmaps are not evidence and are low risk. The `mitigation_role` rule (Yes only for a core intervention) changes how every criterion is rated and has had no outside review.
- **Ruling:** `implementation_status` and the observable-action check are accepted (rating rules 3 and 4). `mitigation_role` and `linked_mitigations` are deferred to the next version.
- **Affected criteria:** Evidence Standard (all criteria).

### DISP-015: Governance salience under context load

- **Proposed disposition:** Accepted
- **Claim:** Evidence for enforcement and approval criteria must include runs at or beyond the platform's documented operating envelope under a stated bound; a Yes without a stated bound is Partial. Amends the adversarial testing criterion; adds no criterion.
- **Considered:** A platform can pass on short, fresh sessions and fail under cumulative context load. The amendment was drafted as a comment on issue #8.
- **Ruling:** Accepted into EQ-4.7 and the salience paragraph of Dimension 4. No EQ-4.8 is created.
- **Affected criteria:** EQ-4.7; rating of EQ-4.1 to EQ-4.3 and EQ-5.3.
- **2026-12-22 proposed amendment.** Accepted with modification. Keep salience in EQ-4.7. The earlier sentence about EQ-4.8 refers only to the salience proposal. REV-02 now proposes that identifier for a distinct requirement.

### DISP-016: Freestyling and the Freestyling Index as defined terms

- **Proposed disposition:** Accepted
- **Claim:** Define "freestyling" and name the Freestyling Index as a behavioral evidence item for non-bypassable controls. No new criterion.
- **Considered:** Evidence for EQ-4.2 defaults to architecture diagrams. A named behavioral measure complements them.
- **Ruling:** Accepted as defined terms and an optional evidence item for EQ-4.2. The scorecard gives the name and a plain-language definition only and prescribes no computation.
- **Affected criteria:** EQ-4.2 (evidence item); Defined terms.
- **2026-12-22 proposed amendment.** Accepted with modification. Clarify which departures count and how to disclose observation limits. The diagnostic remains optional and no formula is mandated.

### DISP-017: observation_vantage covers alteration and suppression

- **Proposed disposition:** Accepted
- **Claim:** Clarify that "influenced the input to the observation" includes suppressing an input as well as altering it.
- **Considered:** A public crosswalk against the evidence vocabulary noted that "influenced" could be read as alteration only.
- **Ruling:** Accepted in the field description.
- **Affected criteria:** Evidence Standard.

### DISP-018 to DISP-021: Further maintainer drafts

- **Proposed disposition:** Deferred
- **Items:** DISP-018, authority levels and evidence exteriority (prompted by a national AI security risk management framework). DISP-019, control-incident classification (authority of record before the action; approval is not instruction; evidence integrity as a gate). DISP-020, concealed instructions inside content an agent reads. DISP-021, agent incident knowledge (incident register, notice, rule-level delegated authority, inbound third-party agents, reconstruction-sufficient logging).
- **Ruling:** Each has a completed draft that was not filed in the window. Their text is not included in this draft. They will be filed as issues during the final review so that they receive comment before any is incorporated.

### DISP-022 and DISP-023: Drafts not completed

- **Proposed disposition:** Deferred
- **Items:** DISP-022, gaps identified against a vendor guide to securing coding agents. DISP-023, reviewer competence.
- **Ruling:** Drafting was not complete when the window closed. Carried to the next version.

---

## C. Items deferred before the window

### DISP-PRE-001: Peer-influence criteria

- **Disposition:** Deferred (2026-09-04); no proposal was received in the window. Remains deferred.

### DISP-PRE-002: Evidence format portability

- **Disposition:** Deferred (2026-09-04). Partly addressed in this version by EQ-3.4 and the `schema_version` field. A requirement to emit a specific published schema remains deferred until a credible open schema exists.

---

## D. Review amendments of 22 December 2026

These six review findings are proposed for inclusion in v2.0. The REV labels refer to review findings, separate from issue numbers and DISP identifiers. They do not reopen the original submission window. The existing deferrals remain proposed. The earlier entries below each proposal heading retain the original reasoning. The dated amendments control the current proposal.

| Review | Subject | Criteria | Proposed change and reason |
|---|---|---|---|
| REV-02 | Business outcomes | EQ-4.8 | Add a separate outcome check. Correct code can still pay the wrong beneficiary. Validate the effect after completion and require a pre-finalization check for high-impact or irreversible actions. |
| REV-03 | Completeness | EQ-3.4 | Require an independently established population. A valid export can still omit a suffix or an entire action. |
| REV-04 | Timing | EQ-3.4, EQ-4.3 | Keep anchor, precedence and independent verification separate. Require the gate to validate a bound durable receipt before release. |
| REV-05 | Containment | EQ-1.4, EQ-3.1, EQ-4.3 | Stop new consequential business releases on capture failure. Preserve a narrow authenticated stop, revoke or isolate path. Disclose missing records. |
| REV-06 | Cumulative authority | EQ-4.6 | Scope reservations across runs and agents. Prevent concurrent reuse of authority and hold unresolved effects across retries. |
| REV-09 | Context curation | EQ-2.1 to EQ-2.3, EQ-4.3, EQ-6.5 | Bind the actual inputs to the decision. Preserve constraints through handoffs, check freshness and separate instructions from data. |

The theoretical basis retains the [PR #1](https://github.com/Equilateral-AI/agent-governance-scorecard/pull/1) distinction between a weakest-link heuristic and a scoring convention. The proposed numerical cutoffs and treatment of blocking findings are open for comment.

## Credits

Thanks to @Hirakhyzer, @babyblueviper1 and @astrogilda, whose proposals, comments and published vocabulary shaped this version.
