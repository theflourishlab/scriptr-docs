# Scriptr — Detailed Workflow Specification

> **Status**: Draft
> **Last Updated**: February 24, 2026
> **Purpose**: This is the brain of the app — it defines exactly how the AI-driven workflow behaves, from raw idea to polished script.

---

## Table of Contents

1. [Workflow Overview](#workflow-overview)
2. [Phase 1: Idea Ingestion](#phase-1-idea-ingestion)
3. [Phase 2: AI Analysis](#phase-2-ai-analysis)
4. [Phase 3: Intelligent Questioning](#phase-3-intelligent-questioning)
5. [Phase 4: Script Generation](#phase-4-script-generation)
6. [Phase 5: Review & Refinement](#phase-5-review--refinement)
7. [End-to-End Example](#end-to-end-example)

---

## Workflow Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  1. INGEST   │────▶│  2. ANALYZE  │────▶│  3. QUESTION     │────▶│  4. GENERATE     │────▶│  5. REFINE       │
│  Rough Idea  │     │  vs Framework│     │  Fill the Gaps   │     │  Script Output   │     │  Edit & Polish   │
└──────────────┘     └──────────────┘     └──────────────────┘     └──────────────────┘     └──────────────────┘
     User                 AI                  AI + User               AI                     User + AI
```

**Core principle**: The user should never need to think about Jade's framework directly. The app handles structure; the user just tells their story naturally through conversation.

---

## Phase 1: Idea Ingestion

### What Happens

The user provides their raw, unstructured idea for a short-form video. This is a brain dump — messy, incomplete, and personal. That's the point.

### Input Methods

| Method | How It Works | Implementation |
|--------|-------------|----------------|
| **Text Input** | User types their rough idea into a text box | Standard text area, no character limit |
| **Voice Input** | User speaks their idea, converted to text in real-time | Web Speech API (browser-native speech-to-text) |

### What We Capture

The raw input is stored exactly as provided. No formatting, no cleanup at this stage. Examples of what a rough idea might look like:

> *"I want to talk about how I used to overthink every single caption I posted and it literally paralyzed me. Like I'd spend 2 hours on a caption and then delete the whole post. Then I realized nobody reads captions that carefully anyway, the video is what matters. Now I just write what comes to mind and my engagement actually went up."*

> *"something about how I failed at my first business but it taught me more than my degree ever did. dropped out vibes but not cringe. want it to feel real."*

Both are valid inputs. The AI works with whatever it gets.

### Data Saved

```
Session {
  id: uuid
  user_id: uuid
  raw_input: string          // The original rough idea (text or transcribed voice)
  input_method: "text" | "voice"
  created_at: timestamp
  status: "analyzing" | "questioning" | "generating" | "complete"
}
```

---

## Phase 2: AI Analysis

### What Happens

The AI receives the rough input and analyzes it against Jade's 5-Part Story Structure to determine:

1. **What's already present** — Which framework elements the user has naturally included
2. **What's missing or weak** — Which elements need to be drawn out through questions
3. **What's the core story** — The central theme/insight the user is trying to communicate
4. **Emotional intent** — What the user seems to want their audience to feel

### How the AI Analyzes (Framework Mapping)

The AI evaluates the rough input against each of the five framework sections:

| Framework Section | What the AI Looks For | Signal Strength |
|-------------------|-----------------------|-----------------|
| **Hook** | Does the input contain a curiosity-driven opening? A pattern interrupt? An information gap? | Strong / Weak / Missing |
| **Context** | Is there a clear setup? Background that explains why this matters? Stakes? | Strong / Weak / Missing |
| **Tension** | Is there a specific struggle, pain point, or conflict? Internal emotion? | Strong / Weak / Missing |
| **Pivot** | Is there a moment of realization or change? A before/after contrast? | Strong / Weak / Missing |
| **Payoff** | Is there a clear takeaway? A lesson that delivers value? Closure? | Strong / Weak / Missing |

### Analysis Output (Internal — not shown to user)

The AI produces a structured analysis object that drives the questioning phase:

```
Analysis {
  session_id: uuid
  core_theme: string              // "Overthinking captions was killing my content"
  emotional_intent: string        // "Reassurance — telling people it's okay to be imperfect"
  target_audience_guess: string   // "Creators struggling with perfectionism"

  framework_coverage: {
    hook:    { status: "missing", notes: "No clear opening line. Idea has potential for a relatable pain hook." }
    context: { status: "strong",  notes: "User provided clear personal background — used to overthink captions." }
    tension: { status: "weak",    notes: "Mentions frustration but lacks specificity. Needs concrete details." }
    pivot:   { status: "strong",  notes: "Clear realization moment — nobody reads captions that carefully." }
    payoff:  { status: "weak",    notes: "Has a result (engagement went up) but lacks emotional closure." }
  }

  bonus_tactics: {
    re_hooks: boolean             // Could the story benefit from a mid-story re-hook?
    open_loops: boolean           // Is there material for an open loop?
    cause_and_effect: boolean     // Are the cause-effect chains clear?
  }
}
```

**Important**: The user never sees this analysis. It exists purely to guide what questions the AI asks next.

---

## Phase 3: Intelligent Questioning

### What Happens

Based on the analysis, the AI presents the user with targeted follow-up questions. These questions are designed so that **answering them naturally fills framework gaps** — the user doesn't need to know about Hook/Context/Tension/Pivot/Payoff. They just answer honestly, and the structure emerges.

### Questioning Strategy

The AI generates questions using this priority logic:

1. **Always ask** the foundational questions (audience, emotion, value) — these map to Jade's "Step 1: Important Questions"
2. **Then ask** questions for framework sections marked as **missing** or **weak**
3. **Skip** sections marked as **strong** (don't waste the user's time)
4. **Optionally ask** about bonus tactics (re-hooks, open loops) if the story has potential for them

### Question Bank — Mapped to Framework Sections

#### Foundational Questions (Always Asked)

These come from Jade's "Step 1" and ground the entire script:

| Question | Why It's Asked | Maps To |
|----------|----------------|---------|
| *"Who is this video really for? Describe your ideal viewer — what are they struggling with right now?"* | Defines the target audience so the script speaks directly to someone | Overall story targeting |
| *"After watching this, what do you want someone to FEEL? Not think — feel."* | Defines the emotional intent, which drives tone and word choice | Emotional throughline |
| *"What kind of value does this give the viewer? Is it a lesson? Reassurance? A wake-up call? Entertainment?"* | Identifies the value type, which shapes how the payoff is delivered | Payoff strategy |

---

#### Hook Questions (Asked When Hook Is Missing or Weak)

| Question | Why It's Asked | What It Extracts |
|----------|----------------|------------------|
| *"If you had to grab a stranger's attention with this story in ONE sentence, what would you say?"* | Forces the user to distill the curiosity/tension of their idea into a hook-worthy line | Raw hook material |
| *"What's the most surprising or counterintuitive part of this story?"* | Surfaces the information gap that makes people stop scrolling | Pattern interrupt material |
| *"Was there a moment where you believed the opposite of what you know now? What did you used to think?"* | Creates a "I used to think X. I was wrong." hook structure | Before/after contrast for hook |

---

#### Context Questions (Asked When Context Is Missing or Weak)

| Question | Why It's Asked | What It Extracts |
|----------|----------------|------------------|
| *"Set the scene briefly — what was happening in your life when this started? Where were you, what were you doing?"* | Grounds the story in a specific, relatable moment | Situational context |
| *"What was at stake for you? Why did this matter so much?"* | Establishes stakes so the audience understands why they should care | Emotional stakes |
| *"Before the main event of this story, what was your situation like? Paint the picture in 1-2 sentences."* | Gets concise background without rambling | Tight setup material |

---

#### Tension Questions (Asked When Tension Is Missing or Weak)

| Question | Why It's Asked | What It Extracts |
|----------|----------------|------------------|
| *"What was the hardest or most frustrating part? Be painfully specific — what exactly happened?"* | Specificity is the key to tension (per Jade: "Not 'I struggled.' But 'I rewrote that email four times...'") | Specific conflict details |
| *"Was there a moment where you almost gave up, felt embarrassed, or seriously doubted yourself? What happened?"* | Surfaces internal struggle — the emotional core that makes stories relatable | Internal emotional conflict |
| *"What did failure actually look like? Give me the ugly details."* | Pushes past vague statements like "it was hard" into visceral, relatable specifics | Concrete failure details |

---

#### Pivot Questions (Asked When Pivot Is Missing or Weak)

| Question | Why It's Asked | What It Extracts |
|----------|----------------|------------------|
| *"Was there a single moment or realization that changed everything? What triggered it?"* | Identifies the lightbulb moment that turns the story from struggle to insight | Pivot moment |
| *"What did you believe BEFORE vs. what do you know NOW?"* | Creates a clean before/after contrast that makes the pivot clear | Contrast for pivot |
| *"If you could go back and tell your past self one thing, what would it be?"* | Distills the pivot into a single, quotable insight | Core realization |

---

#### Payoff Questions (Asked When Payoff Is Missing or Weak)

| Question | Why It's Asked | What It Extracts |
|----------|----------------|------------------|
| *"If someone watching this is going through the same thing right now, what's the one thing you'd tell them to do differently?"* | Extracts a clear, actionable takeaway | Concrete advice for payoff |
| *"What changed after you had this realization? Be specific — what's different now?"* | Shows tangible results that prove the lesson works | Evidence/proof for payoff |
| *"How would you end this story so the viewer walks away thinking 'that was worth watching'?"* | Gets the user to craft their own closure — preserving their voice | Closure in the user's words |

---

#### Bonus Tactic Questions (Optional — Asked When Applicable)

| Question | When Asked | What It Extracts |
|----------|------------|------------------|
| *"Is there a detail in this story you could tease early but explain later? Something that would make someone think 'wait, what?'"* | When the AI detects open loop potential | Open loop material |
| *"Is there a twist or secondary surprise in this story? Something the viewer wouldn't expect?"* | When the story has re-hook potential | Re-hook material |
| *"Walk me through the chain: what led to what? Connect the dots from start to finish."* | When cause-and-effect chains are unclear | Cause-and-effect flow |

---

### How Questions Are Presented

- Questions appear **one at a time** in a conversational chat-like interface
- The user can answer via **text or voice** (same as the initial input)
- After each answer, the AI may ask a **brief follow-up** if the answer is too vague (e.g., *"That's interesting — can you give me a specific example?"*)
- The AI asks **3-7 questions total** (never more than 7 — respect the user's time)
- The user can **skip** any question if they don't have an answer

### Question Flow Logic

```
Start
  │
  ├── Ask Foundational Questions (3)
  │     └── Always asked, in order
  │
  ├── Check framework_coverage from Analysis
  │     ├── If hook == missing/weak → Ask 1-2 Hook Questions
  │     ├── If context == missing/weak → Ask 1 Context Question
  │     ├── If tension == missing/weak → Ask 1-2 Tension Questions
  │     ├── If pivot == missing/weak → Ask 1 Pivot Question
  │     └── If payoff == missing/weak → Ask 1 Payoff Question
  │
  ├── If total questions < 5 and bonus_tactics detected
  │     └── Ask 1 Bonus Tactic Question
  │
  └── End questioning → Proceed to Script Generation
```

### Data Saved

```
Answer {
  session_id: uuid
  question_id: string
  question_text: string
  answer_text: string
  framework_section: "foundational" | "hook" | "context" | "tension" | "pivot" | "payoff" | "bonus"
  answered_at: timestamp
}
```

---

## Phase 4: Script Generation

### What Happens

With all the raw material collected (original input + answers), the AI generates a complete short-form video script following Jade's 5-Part Story Structure.

### Generation Rules

The AI follows these strict rules when generating the script:

1. **Use the user's exact words and phrases as much as possible** — the script should sound like THEM, not like AI
2. **Follow Jade's timing guidelines**:
   - Hook: ~5 seconds (1-2 sentences)
   - Context: ~10 seconds (1-2 sentences)
   - Tension: ~15 seconds (2-4 sentences)
   - Pivot: ~10 seconds (1-2 sentences, or woven into Payoff)
   - Payoff: ~20+ seconds (the most generous section)
3. **Apply bonus tactics where natural**:
   - Insert a re-hook between Tension and Pivot if the story supports it
   - Suggest scene/angle changes every 3-5 seconds (as production notes)
   - Ensure cause-and-effect chains are clear
   - Use open loops only if the user provided material for them
4. **Cut ruthlessly** — every word must earn its place (Jade's Step 3)
5. **Echo the hook in the payoff** — create satisfying closure
6. **Never start with generic greetings** — lead with curiosity or conflict
7. **ONE insight, ONE theme** — no deviations

### Script Output Format

The generated script is presented in a structured, labeled format:

```
──────────────────────────────────────
SCRIPT: [Auto-generated title based on core theme]
──────────────────────────────────────

🎣 HOOK (~5 sec)
"I spent 2 hours writing the perfect caption. Then I deleted the whole post."

📍 CONTEXT (~10 sec)
"I was so obsessed with sounding smart and polished that I forgot
the whole point — the video is what people actually watch."

🔥 TENSION (~15 sec)
"Every single post was the same cycle. Write. Rewrite. Overthink.
Delete. I'd have four drafts of a caption for a 15-second video.
Two hours of work, and I'd still feel like it wasn't good enough.
Meanwhile, my engagement was flatlining."

💡 PIVOT (~10 sec)
"Then I noticed something: the creators I admired? Their captions
were two lines max. Sometimes just an emoji. And their stuff was
blowing up."

🎁 PAYOFF (~20+ sec)
"So I tried an experiment. For a week, I gave myself 60 seconds
to write every caption. Whatever came to mind, that's what I posted.

No editing. No overthinking. Just real.

My engagement doubled. Not because the captions were better —
because I was finally spending my energy where it matters: the story.

So here's what I'd tell you: stop polishing the frame.
Nobody's looking at the frame. They're looking at the picture.

Write the caption in 60 seconds. Spend the other hour
making the video impossible to scroll past."

──────────────────────────────────────

📝 PRODUCTION NOTES:
- Consider opening with a visual of typing and deleting (pattern interrupt)
- Camera angle change after Hook → Context transition
- Re-hook opportunity before Pivot: "But that's not even what surprised me..."
- Close with direct eye contact for the final line
- Total estimated length: 60-90 seconds

──────────────────────────────────────
```

### Data Saved

```
Script {
  session_id: uuid
  title: string
  hook: string
  context: string
  tension: string
  pivot: string
  payoff: string
  production_notes: string[]
  estimated_duration: string          // e.g., "60-90 seconds"
  version: integer                    // Supports re-generation
  generated_at: timestamp
}
```

---

## Phase 5: Review & Refinement

### What Happens

After the script is generated, the user can review it and optionally refine it.

### Refinement Options

| Action | What Happens |
|--------|-------------|
| **Accept** | Script is saved as final. Marked as complete. |
| **Regenerate** | AI generates a new version with different wording/approach. Same inputs, fresh take. Increments version number. |
| **Edit Section** | User taps a specific section (e.g., Hook) and provides feedback: *"I want the hook to feel more aggressive"*. AI regenerates only that section. |
| **Edit Manually** | User directly edits the script text. Their edits are saved as the final version. |
| **Start Over** | User returns to Phase 1 with a new idea. Previous session is archived. |

### Regeneration Context

When regenerating (full or per-section), the AI has access to:
- The original rough input
- All question answers
- The previous script version(s)
- The user's feedback on what to change

This ensures each iteration gets closer to what the user wants, not further.

---

## End-to-End Example

Here's a complete walkthrough of the workflow in action:

### Step 1 — User Input (Phase 1)

> *"I want to make a video about how I used to be terrified of posting anything on social media because I thought everything had to be perfect. Then I saw a creator post a blurry photo with a raw caption and it went viral. That changed my perspective."*

### Step 2 — AI Analysis (Phase 2)

```
core_theme: "Perfectionism kills creative output on social media"
emotional_intent: "Liberation — permission to be imperfect"

framework_coverage:
  hook:    MISSING   — No opening line, just a topic description
  context: STRONG    — "Terrified of posting anything" sets up the situation
  tension: WEAK      — Fear is mentioned but not made specific/visceral
  pivot:   STRONG    — "Saw a creator post a blurry photo... went viral"
  payoff:  MISSING   — "Changed my perspective" is too vague
```

### Step 3 — Questions Asked (Phase 3)

1. *"Who is this video really for? Describe your ideal viewer."*
   → "New creators who are stuck in the 'everything has to be perfect' phase"

2. *"After watching this, what do you want someone to FEEL?"*
   → "Free. Like they have permission to just post and stop overthinking."

3. *"What kind of value does this give the viewer?"*
   → "Reassurance. A push to just start."

4. *"If you had to grab a stranger's attention with this story in ONE sentence, what would you say?"*
   → "I didn't post for 3 months because I was scared of a typo."

5. *"What did failure actually look like for you? Give me the ugly details."*
   → "I'd record 15 takes of a 30 second video. Edit for 4 hours. Then save it to drafts and never post it. I had 47 drafts and zero posts."

6. *"What's different now? Be specific."*
   → "I post 4 times a week now. Some of it is rough. And honestly? My roughest posts do the best. My most polished video got 200 views. A video I almost didn't post got 50K."

### Step 4 — Generated Script (Phase 4)

```
🎣 HOOK
"I didn't post for 3 months. Not because I had nothing to say.
Because I was scared of a typo."

📍 CONTEXT
"I was a new creator who believed everything had to be perfect
before it could be public."

🔥 TENSION
"I'd record 15 takes of a 30-second video. Edit for 4 hours.
Then save it to drafts and never post it.

47 drafts. Zero posts. Three months of silence."

💡 PIVOT
"Then I saw a creator post a blurry photo with a raw, unedited caption.
No fancy font. No filter. It went viral.

And I realized: people weren't connecting with polish.
They were connecting with real."

🎁 PAYOFF
"So I made myself a rule: if it's not posted in 24 hours, it's gone.

No drafts folder. No 'I'll fix it later.'

Now I post 4 times a week. Some of it's rough. And honestly?
My roughest posts do the best.

My most polished video? 200 views.
A video I almost didn't post? 50,000.

Stop perfecting. Start posting.
The world doesn't need your perfect version.
It needs your real one."
```

### Step 5 — User Reviews (Phase 5)

User accepts the script as-is, or refines specific sections before saving.

---

## Summary

| Phase | Who | What | Duration |
|-------|-----|------|----------|
| 1. Ingest | User | Dumps rough idea (text or voice) | 30 seconds - 2 minutes |
| 2. Analyze | AI | Maps input against Jade's framework, identifies gaps | ~2-3 seconds (API call) |
| 3. Question | AI + User | AI asks 3-7 targeted questions, user answers naturally | 3-5 minutes |
| 4. Generate | AI | Produces a structured, personal script | ~3-5 seconds (API call) |
| 5. Refine | User + AI | Review, edit, regenerate sections as needed | 1-5 minutes |

**Total time from idea to script: ~5-10 minutes.**
