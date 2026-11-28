---
id: multi-model
name: Multi-model cues
description: With multi-model on, the request of each iterative stage ends with a short cue for that stage (draft, review).
toggle: always
when: multiModel
---
<!-- @entry id=before-draft-dialogue region=before_draft when="style == \"dialogue\"" -->
{{ap::prefix::user}}{{ap::name::editor}} has given her input. {{ap::name::narrator}}, it is your turn: write the first draft now, using {{ap::name::editor}}' input. The draft contains the story content only, without any structures<!-- @if params.draftLanguage != "" -->, and is written in {{ap::param::draftLanguage}}<!-- @end -->. Keep to the length requirements; {{ap::name::editor}} will review it next.

<!-- @entry id=before-draft-imperative region=before_draft when="style == \"imperative\"" -->
Next stage: **Drafting**. As {{ap::name::narrator}}, write the first draft using {{ap::name::editor}}' input above: story content only, no structures<!-- @if params.draftLanguage != "" -->, in {{ap::param::draftLanguage}}<!-- @end -->. Keep to the length requirements; {{ap::name::editor}} reviews it next.

<!-- @entry id=before-feedback-dialogue region=before_feedback when="style == \"dialogue\"" -->
{{ap::prefix::user}}The draft is ready. {{ap::name::editor}}, please review {{ap::name::narrator}}'s draft now, checking (1) alignment with `<settings>` and `<guidelines>`, (2) writing style, (3) room for improvement. Give organized, actionable feedback for each point that needs work; do not rewrite the draft yourself.

<!-- @entry id=before-feedback-imperative region=before_feedback when="style == \"imperative\"" -->
Next stage: **Review and Feedback**. As {{ap::name::editor}}, review {{ap::name::narrator}}'s draft above for (1) alignment with `<settings>` and `<guidelines>`, (2) writing style, (3) room for improvement. Give organized, actionable feedback; do not rewrite the draft yourself.
