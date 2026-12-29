# Independent checks and citations

A log of what people outside Continuity Laboratories have built, checked or cited using these
formats. Every entry links to a public source and says what was and was not covered. An entry is a
record of work someone published. It is not an endorsement by them, a certification, or an audit of
the CSS engine.

## Checked from the specification

| Date | Who | What they ran | Result | Not covered |
|---|---|---|---|---|
| 2026-11-15 | [Agent Evidence Conformance Matrix](https://github.com/probityai/agent-evidence-matrix), project 20 | Their own [adapter](https://github.com/probityai/agent-evidence-matrix/blob/69609a075d1ab1f18ea9be8a6f6f014d561030aa/adapters/css_succession_adapter.py), written from the spec text, for verification steps 1 to 5 of the Authority-Handoff Receipt, over corpus revisions `ahr-v0.1/r1` and `ahr-v0.2/r1` at [`7a4d1e9`](https://github.com/jsabes24/css-succession-receipts/tree/7a4d1e96326ccae5b865fd0061bd6dd78a3b1fe1) | [25 of 25 cases agree](https://github.com/probityai/agent-evidence-matrix/blob/69609a075d1ab1f18ea9be8a6f6f014d561030aa/adapters/css-succession-run.txt), counted from their run log: 2 golden receipts pass, and 23 tamper cases fail at the same named check. All 153 corpus file digests match | Authorization binding (step 6) and the other seven artifact types. The Bitcoin attestation was not verified |
| 2026-11-04 | [Agent Governance Vocabulary](https://github.com/NOSAI-Federation/agent-governance-vocabulary), Tymofii Pidlisnyi | A script written from the text of Section 3 and Section 4 step 1: canonical bytes, receipt hash and issuer signature | [Two golden receipts pass and three altered ones fail](https://github.com/NOSAI-Federation/agent-governance-vocabulary/blob/c2db7f5e27dc1520736f716ea326ec28925406ca/crosswalk/succession-receipts.yaml), as the manifest expects | Event hashes, claim grounding and the later steps |

## Mapped to a shared vocabulary

| Date | Where | What |
|---|---|---|
| 2026-11-04 | [Agent Governance Vocabulary, PR #240](https://github.com/NOSAI-Federation/agent-governance-vocabulary/pull/240) | A third-party crosswalk from the Authority-Handoff Receipt to the registry's terms, reviewed and confirmed by this format's author. An update to draft -06 is proposed in [PR #344](https://github.com/NOSAI-Federation/agent-governance-vocabulary/pull/344) |

## Cited in other authors' Internet-Drafts

These are individual drafts, works in progress with no IETF endorsement.

| Date | Draft | Cites | As |
|---|---|---|---|
| 2026-10-24 | [draft-kamimura-scitt-refusal-events-04](https://www.ietf.org/archive/id/draft-kamimura-scitt-refusal-events-04.txt) | Refusal Transparency | Complementary work on refused agent-system transitions |
| 2026-10-12 | [draft-emirdag-scitt-ai-agent-execution-01](https://www.ietf.org/archive/id/draft-emirdag-scitt-ai-agent-execution-01.txt) | Succession Receipts | Related work: a signed receipt for a completed transfer of authority between two agents |
| 2026-09-15 | [draft-schrock-agent-operation-continuity-00](https://www.ietf.org/archive/id/draft-schrock-agent-operation-continuity-00.txt) | Succession Receipts | Evidence of a completed predecessor-to-successor transition. Its author also contributed to this format (below) |

## Contributed to these formats

| Date | Who | What |
|---|---|---|
| 2026-07-21 | Iman Schrock, [EMILIA Protocol](https://github.com/emiliaprotocol/emilia-protocol) | The cross-format `authorization_binding` vectors, first published in corpus revision `ahr-v0.2/r2` |
| 2026-11-04 | Tymofii Pidlisnyi | The crosswalk review that led to corrections in the Authority-Handoff Receipt spec: the exact canonical form (Section 3) and what a signed ledger export attests (Section 6) |

## Adding an entry

Checked, implemented or cited one of these formats? Open an issue with a public link. Results that
disagree with the corpus are welcome and will be logged here too.
