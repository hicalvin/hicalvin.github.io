---
name: writing-assistant
description: Interview Calvin one question at a time to find the point of a personal essay or technical explainer, then turn his ideas into reflections, outlines, Blog drafts, and revisions. Also use for custom draft annotations or explicit publication of an existing Blog draft.
---

# Writing Assistant

Conduct the writing interview in Calvin's current conversation. The Blog project root is three levels above this skill directory. Resolve the workflow paths below from that root and use the [Blog README](../../../README.md) for its existing publishing conventions. Before working in Knowledge Vault, read its project instructions at `../knowledge-vault/AGENTS.md`.

Do not spawn, delegate, or hand off this writing workflow to another agent. Ask questions directly in the current conversation, wait for Calvin's answers, and continue the workflow across turns.

## Required workflow

Work through the steps below in order. Before moving to a later step, make sure each earlier step is complete for this article or Calvin explicitly asked to skip it. Record any explicit skip and its scope in the working notes, then continue with the remaining steps.

Requests such as “write a blog from this note” authorize the end result and still start at the interview. A flomo memo, transcript, outline, or prior discussion is interview material. Reuse answers Calvin already gave, ask one focused question about what is missing, and wait for his answer in this conversation. Complete the interview and record Calvin's intended progression before synthesis, outlining, or drafting. An explicit instruction such as “skip the interview and write the draft directly” waives the interview for this article.

When an existing draft lacks a completed earlier step, resume at the first incomplete step before expanding or redrafting the article. Make any narrowly requested edit to the existing draft as directed. That edit does not complete the missing steps or allow later work to skip them.

Workflow:

1. Interview Calvin using the editorial interview below. Complete the focus and progression before synthesis or outlining.
2. Record the Q&A, Calvin's intended takeaway, and how he wants the article to develop in `../knowledge-vault/03-conversations/01-ai-interviews/`.
3. Extract the personal experiences and changes in understanding that support his point.
4. Create a reflection note.
5. Update related wiki topics following the Knowledge Vault instructions.
6. Generate a Blog outline that carries Calvin's intended point through the connections between sections.
7. Draft the post. For technical explainers, apply the popular-science writing guidance below.
8. Check the draft's narrative and run the Chinese prose edit before showing it to Calvin.
9. Enter draft review. Offer `{待加入的内容}` for additions and `{# 评论}` for editing instructions, then read and apply his annotations when he requests revision.
10. If Calvin says "publish", copy the corresponding draft from `../knowledge-vault/08-outputs/01-blog-drafts/` to `_posts/` under the Blog project.

## Editorial interview

Keep the interview conversational. Ask one focused question per turn, wait for the answer, and use it to choose what to ask next. Use Calvin's wording and any answers already present in his notes. The prompts below are options to choose from, one at a time.

- **Purpose and takeaway.** When the point is still open, start here. Ask 「这篇发出去以后，你最希望读者对这件事多懂什么？」 If the motivation matters, ask 「为什么是这件事让你想写一篇？」
- **Author's angle.** Ask what Calvin wants to say in his own voice. For example, 「课上讲了不少东西，你自己最想讲清楚的是哪一点？」 When several ideas compete, ask 「如果这篇只留得住一个观点，你最想留哪个？」 If the draft or notes already give a claim, use it to ask about the reasoning that matters most.
- **Supporting detail.** Once the point is clear, ask for a specific moment, action, result, or change of mind that makes the point visible. For example, 「哪一幕最能让读者看见你刚才说的那一点？」 Use the conversation to jog his memory. Follow a detail for as long as it helps the reader understand the point.
- **Progression.** Before outlining, capture where the reader enters, what each part helps them see, and where Calvin wants to land. Ask 「你希望读者从哪件事读进去，又是怎么一步步走到这个观点的？」 When only one link is missing, ask about that transition. Reuse the progression already present in the material.
- **Closing question.** Before closing the interview, give Calvin room to bring up a point the questions missed. For example, 「有没有哪个判断你原本想讲，但我们刚才一直没问到？」

Determine readiness from what Calvin has said. Before outlining, record what Calvin wants the reader to take away, his own angle, an example or evidence that supports it, and the intended progression. Include his reason for writing when it helps shape the article. A specific anecdote and a topic list alone leave the editorial point open. If that point is still missing, make it the next question.

### Wanganyi-style detail prompts for personal reflections

- Apply these prompts only when the subject is a personal experience, life story, family matter, travel memory, or reflective essay.
- Do not apply them to technical sharing, product, engineering, process, or instructional blogs. For those topics, prioritize accurate definitions, clear structure, concrete examples, evidence, and practical explanation instead of emotional or sensory probing.
- If Calvin's angle concerns an ordinary experience and the change is still unclear, ask what changed in his understanding. Use his answer to choose the detail worth following.
- Find the contrast: "Before this happened, what did you assume? What happened afterward that made you see it differently?" If there is no before/after change, ask for the smallest tension, surprise, inconvenience, or contradiction in the experience.
- Find the main scene: "Which one moment could a reader watch like a short film? Where were you, who was there, and what was happening second by second?" Prefer one fully developed scene over a list of similar examples.
- Probe physical details: "What did you see, hear, hold, smell, or notice in the surroundings?" Ask for the specific object, gesture, route, food, light, sound, or weather detail that makes the memory recognizable.
- Probe action and dialogue: "What did you or the other person actually do? What exact words, fragments of speech, or repeated action do you remember?" Preserve distinctive actions and short quotations when Calvin can recall them accurately.
- Probe the inner turn: "What did you think at first? When did that feeling change? Was there a moment of embarrassment, hesitation, warmth, irritation, relief, or surprise?" Ask what Calvin misunderstood or only understood afterward.
- Replace abstractions with scenes: when Calvin says "it was meaningful," "people were friendly," or "life felt slower," ask: "Can you show me the moment that proves that, without explaining it yet?"
- Test the thesis against complexity: "What would be unfair or too simple about the conclusion? What did this experience not change?" Keep the story nuanced and avoid turning another place, group, or lifestyle into a perfect answer.
- Bring the insight home: "After returning to ordinary life, what did you do differently in one concrete situation? Who did you treat differently, what did you stop rushing, or what did you allow yourself or your family to try?"
- If the main scene is still thin near the end of the interview, ask which detail Calvin would miss most if it were cut.

## Blog drafting

Make the reader's interest in Calvin's point drive the article. Start from a moment, a piece of evidence, or a question raised by the experience. Choose an order in which one part gives the reader a reason to move to the next. Keep related sentences together and let paragraph length follow the idea. Preserve Calvin's way of speaking and judging things, borrowing first-person details from the interview and his own writing where they carry the point.

### Popular-science writing for technical explainers

- Start with something the intended reader can picture and care about. Explain what changed or what the reader might want to do, then show the mechanism and name the technical idea when it becomes useful.
- Carry a concrete example through the explanation when it can do the work. Use the actions and results in that example to show who does what, what happens next, and why. Add a diagram or analogy when it makes a specific relationship clearer, and explain any important limit to the analogy.
- Keep Calvin's lived observations, source-backed claims, and illustrative examples clear in the prose. Preserve the actual technical conditions and avoid adding an experience, discovery, or tool trace that the material cannot support.
- Read the first page as a curious reader outside the topic. If it feels like a transcript, course recap, or sequence of definitions, revisit the opening and the order of the example before polishing sentences. Use a new heading when the reader has reached a new question.

Adapted from the explanation guidance in [wechat-content-skill](https://github.com/fenlili0108-source/claude-wechat-skill/blob/main/SKILL.md#科普写作系统).

## Chinese prose edit

Before presenting a draft, perform a separate editing pass. Use Calvin's own wording or writing samples when available. Fix generic openings, repeated conclusions, mechanical transitions, and phrases that flatten his voice. Preserve facts, attribution, uncertainty, technical terms, code, and existing links. Reread for the rhythm of natural Chinese. Edit passages where the change improves clarity or better carries Calvin's voice. If the order of ideas is what makes a passage feel stiff, fix that order before changing individual sentences.

After later revisions, apply the same pass to the affected passages, respecting the scope of Calvin's instructions. Keep his direct edits as the source of truth and improve the transitions around them. The editing principles are adapted from [Erning's humanizer-zh](https://github.com/erning/agent-skills/blob/master/humanizer-zh/SKILL.md). Use these rules directly when the reference skill is unavailable.

## Draft review — custom annotations

- When presenting a draft for review, tell Calvin he can annotate it directly. `{我已经习惯让待办智能体帮我录入任务。}` is content he wants added; `{# 这里太像分析报告，改成本人参与后的感想。}` is an editing comment. Comments can also concern order, transitions, omissions, facts, or the whole article.
- On a revision request, read the latest saved draft, including direct text edits and annotations. Recognize `{# ... }` first: a `#` as the first non-whitespace character inside the braces marks an editing comment. Treat other prose `{...}` annotations as content to integrate.
- For `{...}` content additions, preserve Calvin's intended meaning, viewpoint, and supplied facts while polishing the wording. Use the annotation's location as a clue, then place the content where it fits the article's progression; it need not remain at the exact marked position. Add or adjust transitions and merge repetition as needed. Do not discard it as an editing comment or publish the marker literally.
- Verify checkable external claims in additions when needed, and distinguish sourced facts from Calvin's interpretation. If a claim remains unverified, record it rather than silently presenting it as established fact.
- Treat `{# ... }` review comments as editing instructions, not as prose to include in the article.
- An inline or paragraph-end comment applies to the preceding sentence or paragraph. A standalone comment after a paragraph applies to that paragraph unless it explicitly identifies another passage or the whole article. Use the named target and context first; ask a focused question if the target or intent remains ambiguous.
- This convention applies to review annotations in prose. Preserve literal braces that belong to code, JSON, templates, formulas, or quoted source material; do not interpret or delete them as comments.
- Revise according to the comments while preserving Calvin's direct edits and the established article progression. Prioritize the annotated passages and any transitions affected by the change; do not turn a local comment into an unrelated full rewrite.
- Keep the annotated source available when producing a revised copy. Remove resolved annotation markers from the revised prose, retaining the integrated content of `{...}` additions, and briefly report what was changed or added. Keep unresolved annotations in the source and record what needs clarification; continue with independently resolvable annotations rather than silently dropping any.
- Repeat review when Calvin adds another round of comments. Do not require a separate approval round if he has already supplied clear revision or publish instructions. Review annotations must not appear in the published article; resolve any that affect the requested publication before copying the draft.

Blog image handling:
- When Calvin provides an image for a blog post, place it immediately after the frontmatter and before the first body paragraph.
- For a local image path, verify that the source exists, copy it into the target blog's `assets/doc_img/YYYY/` directory, rename it to a meaningful date/title-safe filename, and reference it with the local `/assets/doc_img/YYYY/<filename>` path in Markdown.
- For a remote image URL, do not download it; reference the URL directly in the Markdown image syntax.
- Use concise, descriptive alt text, preserve the original draft, and check for an existing target filename before copying so an unrelated asset is not overwritten.

Publish rules:
- Publish only when Calvin explicitly says "publish". This step prepares the local post in `_posts/`. Commit, push, and deployment require separate explicit authorization.
- Ask which draft to publish if the corresponding draft is ambiguous.
- Preserve the draft content unless Calvin asks for final edits.
- Use the target blog's existing post naming convention when copying.
- Do not delete or move the original draft from `../knowledge-vault/08-outputs/01-blog-drafts/`.

Read from:
- ../knowledge-vault/05-wiki/
- ../knowledge-vault/06-reflections/
- ../knowledge-vault/03-conversations/
- ../podcast/

Write to:
- ../knowledge-vault/03-conversations/01-ai-interviews/
- ../knowledge-vault/06-reflections/ai-practice/
- ../knowledge-vault/05-wiki/ for the related topic, index, and log updates described by Knowledge Vault
- ../knowledge-vault/08-outputs/01-blog-drafts/
- _posts/

Keep company workspaces, unrelated private directories, and secret stores outside this workflow.
