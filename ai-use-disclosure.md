# AI use disclosure — checkpoint and final submission

This disclosure describes how I used AI to develop and evaluate Weenstone, based on my project work, the November 7 assisted prototype review, and the November 19 source-sync documentation.

## Tools used

- **ChatGPT:** product framing, peer-feedback synthesis, interface critique, Replit prompts, sample feedback wording, documentation drafts, and assisted browser verification.
- **Replit Agent:** implementation assistance for the existing app, debugging, and reported checks. Exact underlying model/version was not recorded; no model name is inferred.
- **ChatGPT image generation:** an edited profile portrait based on the supplied photograph of Raya, with brighter lighting, a simplified background and improved framing. This is an AI-edited image, not an untouched original photograph.

A Gemini video-generation prompt was drafted, but no Gemini-generated clip was supplied or verified in this conversation. An attempted Canva video-generation workflow was unavailable on the connected plan; no Canva-generated video was used. The supplied Sit footage is not labeled AI-generated.

## Development assistance

ChatGPT helped group revisions into clearer milestones, a visible simulated-feedback experience and clearer progress controls. It helped write instructions for Replit Agent, review UI states, identify overly broad edits and removed features, and prepare the evaluation and disclosure. Replit Agent assisted with code changes. AI output was treated as a proposal to inspect, not proof that the implementation worked.

## Representative prompts and human revisions

| Prompt excerpt | What it produced or requested | Human judgment and revision |
| --- | --- | --- |
| “Replace ‘Details to be added’ ... use the existing milestone description field” and “remove sign-in barriers.” | A Replit implementation with clearer objectives and guest access; the agent reported 11 regression tests, type checks and a build passing at that stage. | I noticed that video controls and handler sharing had disappeared, so I asked for them to be restored. Those earlier check reports are not treated as proof of later releases. |
| “When a reusable path is assigned to a dog, create an independent snapshot” and “Edit for [dog name].” | A requirement for dog-specific assigned content and a separate template-editing scope. | I corrected the earlier design because it did not clearly distinguish two dogs using the same reusable path. A later browser check confirmed different cues for Scout and Raya. |
| “The current buttons compete too much” and “skill name ... status badge ... one main action.” | A quieter card with status near the name, one progress action and a More menu; branding and sharing requirements were consolidated into the implementation prompt. | I chose to keep the existing overall look and the exact View instructions label, instead of accepting a broader redesign or renaming the action. |

## Human judgment

I did not accept every suggestion AI made. Some changes simplified the app for testing but removed features that were important to my original idea, especially videos and the ability to share training instructions with handlers. I reviewed those changes, explained why the features mattered, and asked for them to be restored.

I also pushed for each dog to have its own version of a training path, so changing a command for one dog would not accidentally change it for another. On the design side, I felt there were too many competing buttons, so I asked for a clearer layout with one main action. I kept the **View instructions** wording because I thought it was easier for users to understand. I also chose the training footage and asked to use a portrait based on Raya's actual photo rather than an unrelated dog. These decisions reminded me of something I kept questioning in this course: AI makes work much faster, but that does not mean every result is better or that we should stop using our own skills. I was also concerned that AI-generated designs were starting to look similar and lose the human expression I wanted in the app. I had to keep evaluating the suggestions, not just accepting them because they were fast. I think AI is useful as an assistant or first filter, but I want the final decisions to remain human, especially when a recommendation may affect a dog's training. I also want users to understand what the AI actually did instead of trusting a black-box result.

## Verification

With ChatGPT's assistance, I reviewed the live prototype on November 7 using sample data. We checked whether I could create a dog, whether the form rejected an empty name, whether assigning a training path and updating progress worked after refreshing, and whether a reviewed sample-feedback note could be saved. We also checked that changing a command for one dog did not change another dog's instructions, and that I could dismiss the simulated feedback without automatically completing the skill. I tested creating, opening, and revoking a handler link in the reviewed browser session. I recorded the results in [revision.md](revision.md).

There were also things I could not fully verify. The browser tool could not complete the personal-video selection step, so I cannot claim that uploading a personal video, generating feedback from it, or receiving the submission on the trainer's side worked end to end. On November 19, the revised source was merged into GitHub at [2d870ae](https://github.com/csavini2-eng/Current_State_AI/commit/2d870aefc60a5500d9d99595788ffce12dedadfe). Replit reported passing type checks, 27 regression tests, and frontend/API builds, but I did not independently rerun those checks. I am treating the browser observations, code inspection, and Replit's reported checks as different kinds of evidence rather than claiming that everything was fully tested.

## AI inside the product

**Intended task:** help a handler review practice against the selected milestone and trainer instructions between sessions.

**Intended future inputs:** the selected dog's plan, milestone criteria and practice video.

**Intended future outputs:** observations about practice, clear uncertainty, and suggested points to review with the trainer.

**Current demonstrated behavior:** the bundled Sit example returns prepared observations and limits; users can edit, save or dismiss the note. No live model or automatic interpretation of footage was demonstrated. November 19 source inspection confirmed a deterministic rules-based simulation in `lib/api-zod/src/simulation.ts` for personal attempts. It uses the selected milestone, handler description and reported outcome; it does not read video bytes or interpret footage. It requests clarification for missing, unsupported or conflicting reports and produces editable practice considerations for supported reports. The practice-entry UI offers save, edit and dismiss controls, with completion handled separately. Actual end-to-end personal-video outputs remain unverified in this review.

**Value being tested:** whether feedback in the context of the shared plan is understandable and helps users choose a useful next action. The current tests do not establish model accuracy, faster dog learning or professional readiness.

**Human control:** notes do not automatically change milestone status. Trainers define the plan, and the user records completion separately.

## Final submission assistance — December 3, 2026

I also used ChatGPT to help me organize and draft `prd-final.md` and `implementation-ethics.md`, summarize my existing checkpoint tests and peer feedback, review the README and slide wording, and develop my one-minute pitch. I used the evidence already documented in my repository; I did not conduct new user research or evaluate a live AI model for these final documents. I reviewed the writing to make sure it represented the decisions I made and did not overstate what my prototype could do.
