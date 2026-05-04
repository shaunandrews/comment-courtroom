# Research: Comment Courtroom

Background research for the prototype. Synthesizes five parallel investigations into the question: *Can AI help users anticipate the reaction to their post before publishing?*

---

## Key findings

### 1. The need is real and well-documented

- **57% of social media users have posted something they regret**, and one in six regret a post at least once a week — that figure jumps to 20% among 18–34-year-olds.[^st]
- **Context collapse** (Marwick & boyd) makes the imagined audience an unstable abstraction. Writers either flatten their voice or accidentally misfire because they're posting to "everyone" instead of a specific room.[^marwick]
- **Self-censorship is the default outcome of pre-publish anxiety.** The "post that wasn't" study found Facebook users abandon drafts the moment a specific viewer comes to mind.[^sleeper] Recent work links this to broader anxiety and social withdrawal in cancel-culture-adjacent contexts.[^cancel]
- **Internal a8c voice already names this problem emotionally.** Chris O'Sullivan's 2021 *Emotional Journey of Publishing* post frames the gap between "Publish" and audience response as the core anxiety — *"Will anyone read it? Will they like it? Will I get any feedback?"*[^osullivan]

### 2. There is an existing landscape — but Comment Courtroom's wedge is dialogue, not verdicts

- **Adjacent commercial tools** like Synthetic Users[^synthusers], Ask Rally[^askrally], and Vect Resonance Engine[^vect] all simulate audience response to drafts. Most return long-form interview text or sentiment scores; none produce a believable nested comment thread.
- **Open-source frameworks** like AutoGen[^autogen], CrewAI[^crewai], AI Town[^aitown], and Stanford's Generative Agents[^smallville] provide off-the-shelf primitives for multi-agent debate. AutoGen's GroupChat in particular maps cleanly onto reply-to-reply threading.
- **Persona datasets at scale** (PersonaHub[^personahub]) make it cheap to sample diverse voices instead of hand-rolling everything.
- **Academic backing** for the premise: Argyle et al.'s *"silicon samples"* paper showed LLMs conditioned on demographics reproduce real survey distributions[^argyle], with caveats about bias flattening from Ziems et al.[^ziems]

### 3. The Automattic surface is crowded but distinct

- **Jetpack already injects AI into pre-publish checks** (FORNO-308[^forno308] migrates `wpcom/post-feedback` to the orchestrator; JPAI-29[^jpai29] is an open customer feature request to *turn the AI Assistant off entirely* — a signal users find heavy AI gates intrusive).
- **Ali Uğurlu's "AI Content Coach" proposal**[^aicoach] (Dec 2025) covers improvement suggestions in-Editor: Fix / Review / Ask @ai. It is focused on *making the post better*, not *simulating who will read it*.
- **Parse.ly / VIP audience prediction**[^parsely] does quantitative engagement forecasting — which topics will perform — not qualitative reaction simulation.
- **Cheri Lucas Rowlands' P2 checklist**[^cheri] manually recommends "share a preview with a colleague for another pair of eyes" — exactly the workflow we'd be automating.

**Wedge:** Existing internal AI work is about *editorial improvement* and *quantitative prediction*. Comment Courtroom is about *qualitative social rehearsal* — making the audience feel real before publish. That positioning is open.

### 4. Believable archetypes need structure, not just a name

A 5-archetype starter cast works as a structural spine, but research on real comment sections[^register][^shareaholic][^medium] surfaces consistent gaps. The most quotable real-world commenters tend to be the **status-signaling expert** ("Well actually…") and the **identity-credentialed voice** ("As a former [X]…"). Both produce content the Enthusiast/Skeptic/Nitpicker/Contrarian/Lurker cast doesn't naturally generate.

For LLM persona believability, prompt-engineering literature[^stunspot][^learnprompting][^designingchar] converges on ~10 fields per persona: name, motivation, hot buttons, what they *ignore*, voice register, signature tics, reply behavior, length budget, failure mode, and an explicit don't-do list. Without these, personas collapse into the same helpful-assistant voice within 3–4 turns.

### 5. The integration path is short

Automattic has a single official AI gateway — the **AI API Proxy**[^aiproxy] — but the field guide is explicit that it is "intended for production features and internal tools — *not for ad-hoc personal use*." Using it properly means filing an #ai-ops request, describing usage patterns, and getting a project-specific token allowlisted. That's the right path for a shipped feature, not a one-person prototype.

**Recommended path for this prototype:** Use a personal/company **OpenAI or Anthropic API key** directly. The field guide's "OpenAI and ChatGPT" post[^openaifg] explicitly recommends the company OpenAI org for "building tools, scripts, or automations" — free to join, billed to a8c, no #ai-ops approval needed. Other internal prototypes (e.g. Sparkbook's UX-review tool) follow this pattern at ~$0.05–0.20 per call. Keep the token server-side via a Vite dev-server middleware so it never reaches the browser. If Comment Courtroom graduates from sketch to real internal tool, swap the base URL to the AI API Proxy with a project token — it's OpenAI-compatible, so the migration is essentially one line.

---

## Design implications

1. **Lean into dialogue, not verdicts.** The structural advantage over every adjacent tool is replies-to-replies — letting users see dogpiles forming, derailments happening, and disagreements between jurors. This matches the user's instinct that there is no verdict, only a thread.

2. **Frame as rehearsal, not judgment.** Pre-publish AI that feels like a gate (JETPACK-599) creates fatigue. Position Comment Courtroom as a voluntary "rehearsal room" that builds the writer's confidence to ship — not another check that could deepen self-censorship.

3. **Match the existing emotional vocabulary.** O'Sullivan's "Will anyone read it?" framing is already the internal language for this problem. Use that voice in copy, not industry phrases like "engagement prediction."

4. **Expand the v1 cast to include status-signaling voices.** Suggested 6-juror cast based on archetype research: **Enthusiast, Skeptic, Nitpicker, Devil's Advocate** (narrowed from "Contrarian"), **Well-Actually,** and **"As a [X]"**. This covers praise, doubt, detail, opposition, expertise-flex, and identity-perspective — six non-overlapping lanes. The original Lurker is hard to use in a fixed jury (a persona who rarely speaks produces little content).

5. **Define personas with the 10-field template.** Hard-coding personas as one-line descriptions will produce the "AI assistant in a hat" failure mode. Each juror needs motivation, hot buttons, ignored topics, voice register, tics, length budget, and failure mode for the thread to feel varied.

6. **Show disagreement explicitly.** LLMs default to plausible-sounding agreement (Synthetic Users' main critique). Prompt structure should reward dissent and reply-to-reply contradiction, otherwise threads converge on consensus by turn 3.

7. **Keep persona memory across the thread.** AutoGen / Stanford work shows one-shot prompts collapse fast. Each juror's reply should condition on their own prior comment so they stay in character.

8. **Use a personal OpenAI/Anthropic key via a Vite middleware.** Token stays server-side; React calls a local `/api/ai/*` route. The AI API Proxy isn't meant for ad-hoc prototypes — defer to it only if/when this becomes a real internal tool, at which point the swap is one line.

---

## Open questions

- **Is Ali's AI Content Coach proposal moving forward, and is "simulated readers" in or out of its scope?** If it's in, we should align; if out, this is a clean adjacent surface.
- **Could Comment Courtroom be prototyped against the existing `wpcom/post-feedback` orchestrator** (FORNO-308) to inherit infra, or is standalone simpler for v1?
- **Does Parse.ly expose audience-segment signal** that could ground the jurors in a publisher's *actual* readers rather than generic archetypes? (Big follow-up if yes.)
- **Length budget per run:** post-length-scaled (3–5 top-level, 2 deep) is the spec — but how do we keep total tokens reasonable as posts grow? Cap per-juror length, or cap total?
- **Failure mode for sensitive posts:** what does the courtroom do if the draft is about something painful (grief, conflict, illness)? "Hostile" archetypes could harm rather than help. Do we soften the cast based on detected tone?
- **Believability stress-test:** how do we evaluate whether a generated thread feels like a *real* comment section? (Side-by-side with anonymized real threads? Internal review?)

---

## Sources

[^st]: Social Media Today — *Don't post that: why half of Americans regret their social media posts.* https://www.socialmediatoday.com/news/dont-post-that-why-half-of-americans-regret-their-social-media-posts/454600/
[^marwick]: Marwick & boyd, *I tweet honestly, I tweet passionately: Twitter users, context collapse, and the imagined audience* (2011). https://journals.sagepub.com/doi/10.1177/1461444810365313
[^sleeper]: Sleeper, Cosley, Kiesler — *The post that wasn't: exploring self-censorship on Facebook.* https://www.researchgate.net/publication/262206922_The_post_that_wasn't_Exploring_self-censorship_on_Facebook
[^cancel]: *The Psychological Impact of Cancel Culture: Anxiety, Social Isolation, and Self-Censorship.* https://www.researchgate.net/publication/391616458_The_Psychological_Impact_of_Cancel_Culture_Anxiety_Social_Isolation_and_Self-Censorship
[^osullivan]: Chris O'Sullivan, *The Emotional Journey of Publishing* (WP Mobile Apps P2, 2021). https://wpmobilep2.wordpress.com/2021/05/18/the-emotional-journey-of-publishing/
[^synthusers]: Synthetic Users. https://www.syntheticusers.com
[^askrally]: Ask Rally. https://askrally.com/
[^vect]: Vect Resonance Engine. https://blog.vect.pro/resonance-engine-guide
[^autogen]: Microsoft AutoGen. https://github.com/microsoft/autogen
[^crewai]: CrewAI. https://github.com/crewAIInc/crewAI
[^aitown]: AI Town (a16z). https://github.com/a16z-infra/ai-town
[^smallville]: Park et al., *Generative Agents: Interactive Simulacra of Human Behavior* (2023). https://arxiv.org/abs/2304.03442
[^personahub]: PersonaHub. https://github.com/tencent-ailab/persona-hub
[^argyle]: Argyle et al., *Out of One, Many: Using Language Models to Simulate Human Samples* (2023). https://arxiv.org/abs/2209.06899
[^ziems]: Ziems et al., *Can Large Language Models Transform Computational Social Science?* (2024). https://arxiv.org/abs/2305.03514
[^forno308]: FORNO-308 — Migrate AI Feedback (wpcom/post-feedback) to orchestrator. https://linear.app/a8c/issue/FORNO-308/migrate-ai-feedback-wpcompost-feedback-to-orchestrator
[^jpai29]: JPAI-29 — Feature Request: AI Assistant: Give users the option to disable the feature. https://linear.app/a8c/issue/JPAI-29/feature-request-ai-assistant-give-users-the-option-to-disable-the
[^aicoach]: Ali Uğurlu, *Site Aware Content AI — Initiative Proposals* (Automattic AI P2, Dec 2025). https://aip2.wordpress.com/2025/12/25/site-aware-content-ai-initiative-proposals/
[^parsely]: Josh Fosburg, *AI Content Intelligence and Arc XP positioning* (VIP Media GTM P2, Jun 2025). https://vipmediagtmp2.wordpress.com/2025/06/04/ai-content-intelligence-and-arc-xp-positioning/
[^cheri]: Cheri Lucas Rowlands, *10 Ways to Improve the P2 Post You're About to Publish* (Writeomattic, 2023). https://writeomattic.wordpress.com/2023/11/07/10-ways-to-improve-the-p2-post-youre-about-to-publish/
[^register]: The Register — *7 types of online commenter.* https://www.theregister.com/2012/03/12/seven_kinds_of_commentard
[^shareaholic]: Shareaholic — *11 Types of Commenters You'll Meet Online.* https://www.shareaholic.com/blog/the-1-types-of-commenters-you-meet-online/
[^medium]: Writing Cooperative — *12 Types of Commenters on Medium.* https://writingcooperative.com/12-types-of-commenters-on-medium-4c0670bf3547
[^stunspot]: stunspot, *On Persona Prompting.* https://medium.com/@stunspot/on-persona-prompting-8c37e8b2f58c
[^learnprompting]: Learn Prompting — *Role Prompting.* https://learnprompting.org/docs/advanced/zero_shot/role_prompting
[^designingchar]: *Designing Character in AI: Lessons from Building a Persona-Driven LLM System.* https://medium.com/@mervebdurna/designing-character-in-ai-lessons-learned-from-building-a-persona-driven-llm-system-47e595b79c43
[^aiproxy]: Automattic AI API Proxy — Field Guide. https://fieldguide.automattic.com/ai-api-proxy-endpoint/
[^openaifg]: OpenAI and ChatGPT — Field Guide. https://fieldguide.automattic.com/openai/

---

*Some sources from the OSS landscape report (academic arxiv IDs, smaller commercial tools) were drawn from prior knowledge rather than live verification — flag and double-check before citing externally.*
