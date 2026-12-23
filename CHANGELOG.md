# Changelog

All notable changes to the Agent Governance Scorecard.

## v2.0.1 · 23 December 2026

The [v2.0 tag](https://github.com/Equilateral-AI/agent-governance-scorecard/tree/v2.0) records the 33-criterion edition under the draft filename. Its README and default document still pointed to v1.0. This correction promotes [the reviewed text](SCORECARD.md), updates publication labels and aligns the proposal form, crosswalks and guidance. All 33 criterion rows and the scoring bands are unchanged from [the reviewed file](https://github.com/Equilateral-AI/agent-governance-scorecard/blob/v2.0/SCORECARD-v2.0-draft.md).

- SHA-256 of SCORECARD.md at v2.0.1 is `700a57da09061dcad91bd204d3edb803adae51082568ad2ff88cf852651202c2`.
- SHA-256 of [the unchanged v1.0 archive](SCORECARD-v1.0.md) is `9ca14f3ab21a5f42f32451c7f7990c2a3b03ffe5429f9adfbc3d1512556811e5`.

## v2.0 · 23 December 2026

Adopted the 33 criteria and six amendments from [PR #12](https://github.com/Equilateral-AI/agent-governance-scorecard/pull/12). The descriptive bands count Yes ratings. Governed starts at 31, Partial at 24 and Gaps at 15. The [scoring rules](SCORECARD.md#scoring) also apply to incomplete assessments and blocking findings.

## Review history · 22 December 2026

- Retain all 32 earlier criteria. Add EQ-4.8 for business outcome validation, bringing the total to 33 across six dimensions.
- Incorporate the six [review amendments](DISPOSITIONS.md) on outcomes, completeness, timing, containment, cumulative authority and context.
- Distinguish testing an agent, testing each first-party component release, evaluating generated artifacts and checking actual business effects.
- Propose whole-count scoring cutoffs for 33 criteria. Show blocking findings beside the coverage total.
- Add [crosswalks](CROSSWALKS.md) and [review cases](REVIEW-CASES.md). Remove a reference to an authority control absent from the cited Agent Baseline revision.
- Leave v1.0 unchanged pending review and adoption.

## Review history · 10 December 2026

The [first review draft](https://github.com/Equilateral-AI/agent-governance-scorecard/blob/2933d37/SCORECARD-v2.0-draft.md) contained 32 criteria. At that point v1.0 remained normative.

Draft labelled v2.0. The comment window was announced as v1.1, and the accepted changes add 11 criteria, introduce permanent identifiers and make the evidence standard part of the rating.

### Added
- **EQ-1.5** External backpressure response
- **EQ-3.4** Independently verifiable evidence
- **EQ-3.5** Identity assurance recorded
- **EQ-3.6** Agent-output assurance
- **EQ-4.4** Effective authority bounded per task
- **EQ-4.5** Delegation-boundary enforcement
- **EQ-4.6** Cumulative authority evaluation
- **EQ-4.7** Pre-deployment and periodic adversarial testing, under a stated context-load bound
- **EQ-5.4** Earned autonomy
- **EQ-5.5** Overseer capacity to depart
- **EQ-6.5** Governed intake of instruction artifacts
- Evidence field set, four rating rules and defined terms in the Evidence Standard
- Theoretical Basis section
- DISPOSITIONS.md and this file

### Changed
- Every criterion has a permanent `EQ-{D}.{N}` identifier. The `SC-` prefix is used only by the Raknor Agent Governance Standard.
- Scoring bands set for 32 criteria.
- The non-compensable rating is stated as a declared scoring convention.
- The v1.0 criterion count is corrected to 21.

## [v1.0] 2026-01

- Initial release: 21 criteria across 6 dimensions. Text preserved in [SCORECARD-v1.0.md](SCORECARD-v1.0.md).
