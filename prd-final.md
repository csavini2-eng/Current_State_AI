# Weenstone — Final Product Requirements Document
**Author:** Catherine Savini | **Course:** Current State and Future of Generative AI | **Final:** December 3, 2026

## 1. Problem, user, and intended benefit

Working and service dogs may practice with more than one trainer or handler. Two early trainer interviews surfaced a practical continuity problem: people may use different cues, techniques, or standards for the same dog, while notes are scattered across conversations, videos, and personal records. A handler who takes over may not know what the dog has actually learned, which cue was agreed, or what counts as success.

**Primary user:** a professional working-dog trainer coordinating with a handler or caregiver. **Secondary user:** the handler following the agreed plan and reporting practice. **Intended benefit:** one dog-specific source of truth for instructions, progress, and practice, reducing ambiguity when responsibility changes hands. This is an intended benefit, **not** a demonstrated improvement in training speed or outcomes.

## 2. Submitted product and central user journey

**Weenstone** is a web prototype that lets a trainer create a dog profile, assign a structured training path, inspect each milestone's objective and cue, update progress, and share a dog-specific plan. The handler-facing experience makes instructions available and includes practice-submission controls.

**Central flow:** (1) Open the guest demo and select Raya or create a sample dog. (2) Assign *Foundation Skills*. (3) Open *Sit* and select **View instructions** to see the completion objective, approved cue, and practice guidance. (4) Start practicing or mark a milestone complete; the status and counter update. (5) Open the optional bundled Sit example to see **simulated** practice feedback, revise/save/dismiss the note, and retain human control over completion. (6) Create a handler link to display the assigned plan in a separate view; revoke the link when no longer needed.

The November 7, 2026 assisted walkthrough verified the core guest progress flow, persistence after refresh, prepared-feedback review, two-dog customization, and handler-link opening/revocation in the reviewed browser session. The November 19 merged source was not subjected to a new full end-to-end browser evaluation in the checkpoint documentation.

## 3. Feature status at submission

| Capability | Status | What is actually supported |
| --- | --- | --- |
| Create dog; assign an existing path | **Functional for tested guest inputs** | Demo Scout could be created, assigned Foundation Skills, and reopened after refresh. |
| Milestone instructions, status, completion counter | **Functional for tested inputs** | Sit objective/cue/instructions displayed; progress persisted after refresh. |
| Per-dog cue editing | **Functional for tested two-dog case** | Editing Scout's Sit cue did not alter Raya's; the edited cue appeared in the reviewed handler view. |
| Prepared Sit feedback; edit, save, dismiss | **Simulated AI; UI functional in tested flow** | Prepared observations and limitations displayed; reviewed note persisted; dismissing did not complete a milestone. |
| Create/open/revoke handler link | **Functional in reviewed tabs** | Server-backed shared assignment opened and revoked; independent-device behavior was not tested. |
| Handler practice-submission controls; personal video upload | **Present, end-to-end unverified** | File chooser automation timed out; playback, trainer receipt, and arbitrary personal-upload flow were not confirmed. |
| Description-driven feedback for practice attempts | **Deterministic simulation in synced source; runtime unverified** | Source inspection identified rules based on milestone, handler description, and reported outcome, not footage. |
| Automatic video analysis, individualized coaching model, certification | **Planned / not demonstrated** | No live model interpreted uploaded video; the prototype does not determine service readiness. |

The existing code may contain broader gallery, template, or media UI, but this PRD does not classify features as tested without matching evidence.

## 4. AI task, value, and human control

**Intended AI task:** support a handler and trainer reviewing practice against the trainer-approved milestone. **Future inputs:** dog-specific objectives, approved cues, practice video, and handler observations. **Future outputs:** a concise evidence-grounded practice note; what could and could not be observed; uncertainty and points to discuss with the trainer. The AI would appear after practice is recorded, before a human saves or acts on a note.

A conventional database can preserve notes and templates can show standard instructions. AI could add value by interpreting varied natural-language observations or video context, summarizing patterns across sessions, and identifying possible discrepancies that fixed templates or simple rules cannot easily capture. This additional value remains a hypothesis, not a proven capability.

**What happens now:** the bundled Sit example provides prepared sample observations. November 19 source inspection also found a deterministic, description-based simulation; it does **not** inspect video bytes. The output is labeled as simulated, states limitations, and can be edited, saved, or dismissed. A feedback note never automatically advances a milestone. A person remains responsible for deciding what was performed and whether a skill is completed.

## 5. Plain-language implementation overview

```text
Guest browser / Weenstone interface
  -> Dog profile and dog-specific assigned path
  -> Milestone instructions, progress actions, optional practice controls
  -> Prepared Sit feedback or deterministic text/rule simulation
  -> Human reviews, edits/saves/dismisses; completion remains separate

Trainer-created handler link -> server-backed shared assignment view
  -> handler reads assigned plan and sees practice-submission controls
```

The repository organizes frontend code under `artifacts/goodboy-training`, backend code under `artifacts/api-server`, and shared logic under `lib`. Guest records that have not been shared remain in the current browser; a shared assignment copy is stored server-side when the handler link is created. A trainer must explicitly update a shared assignment for subsequent edits to appear in its shared copy. The reported November 19 merge passed Replit's type checks, 27 regression tests, and frontend/API builds; these reports were not independently rerun for this PRD.

## 6. Evidence, design decisions, and uncertainty

**Finding 1 — The successful-completion standard must be visible.** October 30 peer feedback highlighted the uselessness of a “Details to be added” placeholder. The revised Sit milestone shows an objective (respond to the agreed cue and remain seated until released), plus cue and instructions. A before/after comparison supports better information availability, not yet verified trainer/handler comprehension.

**Finding 2 — Scope of edits matters.** A challenge test changed Scout's Sit cue to “Settle — Demo Scout only,” then checked Raya. Scout's change persisted and reached the reviewed handler page while Raya retained her own cue and independent progress. This supports dog-specific customization for the tested case, not comprehensive reusable-template isolation.

**Finding 3 — Simulated feedback needs controls, not just a disclaimer.** The risk test displayed a prepared response for Raya, inspected limitations, then dismissed it. Raya remained *Not started*, with 0 of 5 completed. The design therefore separates advisory output from progress decisions. It does not establish whether users will over-trust the language in real practice.

The five documented cases (two typical, one challenge, one invalid, one risk), supplemental link checks, peer-feedback response, and before/after comparison are recorded in [revision.md](revision.md). The earlier slice and its three tests remain archived at [docs/first-working-slice.md](docs/first-working-slice.md).

## 7. Limits and next priorities

The supported use is a **demonstration of shared instructions, dog-specific progress, and human-reviewed simulated feedback with sample data**. Do not use the output to certify a service dog, determine readiness, or replace professional trainer judgment. Personal footage handling, separate-device link access, privacy/security, accessibility, and whether users interpret feedback correctly remain incompletely evaluated.

**Highest-value next step:** complete one end-to-end handler practice submission using consented sample footage on a second browser/device; confirm what the trainer receives; then observe a real trainer or handler explain what the note means and what action they would take. Only after establishing usability and a reliable evaluation method should live video AI be considered.

**Evidence:** [Checkpoint evaluation and feedback](revision.md) · [AI-use disclosure](ai-use-disclosure.md) · [Demo notes](demo-script.md) · [Prototype](https://good-boy-dog-training-platform.replit.app/).
