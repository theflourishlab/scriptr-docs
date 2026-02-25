# Scriptr — Product Requirements Document (MVP)

> **Status**: Draft
> **Last Updated**: February 24, 2026
> **Scope**: MVP — Personal use + small group of friends
> **Platform**: Next.js PWA

---

## Product Summary

Scriptr turns a rough video idea into a polished short-form storytelling script by guiding the user through an AI-powered conversational workflow based on Jade's 5-Part Story Structure (Hook → Context → Tension → Pivot → Payoff).

**One-line pitch**: *"Dump your idea, answer a few questions, get a script that sounds like you."*

---

## Target Users (MVP)

- You (the creator/builder)
- A small group of friends testing the concept

No public sign-up. No marketing. No strangers. This is a "does it actually work?" phase.

---

## Core Features — MVP (v1)

### ✅ In Scope

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Text Input** | Type a rough video idea into a text box and submit |
| 2 | **Voice Input** | Speak your rough idea; browser converts speech-to-text via Web Speech API |
| 3 | **AI Analysis** | Backend analyzes the rough input against Jade's 5-part framework and identifies gaps |
| 4 | **Intelligent Questioning** | AI asks 3-7 targeted follow-up questions to fill framework gaps, presented one at a time |
| 5 | **Script Generation** | AI generates a structured script (Hook, Context, Tension, Pivot, Payoff) with production notes |
| 6 | **Script Review** | View the generated script with labeled sections and estimated timing |
| 7 | **Regenerate Script** | Generate a new version of the script from the same inputs |
| 8 | **Edit Section** | Give feedback on a specific section (e.g., "make the hook more aggressive") and have the AI regenerate just that section |
| 9 | **Script History** | View a list of all previously generated scripts |
| 10 | **Simple Auth** | Email/password or magic link login via Supabase Auth |

### ❌ Out of Scope (Future)

| Feature | Why Later |
|---------|-----------|
| Voice recording upload (audio file) | Adds complexity with server-side STT; browser speech-to-text is enough for MVP |
| Manual script text editing | Nice to have but not critical; users can copy and edit elsewhere for now |
| Script sharing / collaboration | No need until more users; just screenshot or copy-paste for now |
| Analytics / performance tracking | Need real posting data; not relevant until scripts are being used at scale |
| Multiple AI model options | Gemini 2.5 Pro is our only model for MVP |
| Native mobile app | PWA handles mobile access; app store deployment is post-validation |
| Export to teleprompter format | Useful but not essential for v1 |
| Template library / saved prompts | Not needed until workflow is proven |
| Offline support | Users will always have internet when scripting; not a priority |

---

## User Stories

### Onboarding
- As a creator, I want to sign up with my email so I can have my own account and saved scripts.

### Core Workflow
- As a creator, I want to type or speak my rough video idea so I can capture it quickly without worrying about structure.
- As a creator, I want the app to ask me smart follow-up questions so my story covers all the important elements without me needing to know the framework.
- As a creator, I want to answer questions via text or voice so I can use whatever feels natural in the moment.
- As a creator, I want to skip a question if I don't have a good answer so I'm not forced to make things up.
- As a creator, I want the app to generate a complete script from my answers so I have a ready-to-film script in minutes.

### Script Output
- As a creator, I want to see my script with clearly labeled sections (Hook, Context, Tension, Pivot, Payoff) so I understand the structure.
- As a creator, I want estimated timing for each section so I know roughly how long the video will be.
- As a creator, I want production notes (camera angles, re-hook suggestions, scene changes) so I have filming ideas alongside the script.

### Iteration
- As a creator, I want to regenerate the whole script if I don't like it so I can get a fresh take on the same idea.
- As a creator, I want to give feedback on a specific section (e.g., "this hook feels too generic") and have only that section rewritten.
- As a creator, I want to see my previous scripts so I can reference or reuse ideas from past sessions.

---

## Definition of Done (MVP)

The MVP is **done** when:

- [ ] A user can sign up / log in with email
- [ ] A user can submit a rough idea via text input
- [ ] A user can submit a rough idea via voice (speech-to-text)
- [ ] The AI analyzes the input and generates 3-7 targeted questions
- [ ] Questions are presented one at a time in a chat-like UI
- [ ] The user can answer via text or voice, or skip a question
- [ ] The AI generates a labeled, structured script following Jade's framework
- [ ] The script includes production notes and estimated timing
- [ ] The user can regenerate the full script
- [ ] The user can request changes to a specific section
- [ ] The user can view all their past scripts
- [ ] The app works on desktop and mobile browsers (responsive PWA)
- [ ] The app is deployed and accessible via a shareable URL

---

## Constraints & Decisions

| Constraint | Decision |
|------------|----------|
| **Users** | Invite-only (you + friends). No public registration for MVP. |
| **Offline** | Not supported. Internet required for all AI features. |
| **Multi-user** | Supported at a basic level — each user has their own account and scripts. No sharing between users. |
| **Browser support** | Modern browsers only (Chrome, Safari, Edge, Firefox). No IE. |
| **Voice input** | Browser-native Web Speech API only. No audio file uploads. Quality depends on browser and microphone. |
| **AI model** | Gemini 2.5 Pro only. No model switching. |
| **Cost** | Near-zero. Supabase free tier, Cloud Run scales to zero, Gemini pay-per-use at minimal volume. |
| **Data** | Scripts and answers stored in Supabase. No sensitive personal data beyond account email and script content. |
| **Performance** | Script generation should complete within 10 seconds. Questioning responses within 3 seconds. |

---

## Success Criteria

How we know the MVP is working:

1. **You use it regularly** — If you stop using it after a week, something's broken in the workflow
2. **Scripts feel personal** — The output sounds like something you'd actually say, not generic AI slop
3. **Friends give honest feedback** — Do they find it useful? Would they use it on their own?
4. **Time savings** — Scripting takes ~5-10 minutes instead of 30+ minutes of staring at a blank screen
5. **Scripts get posted** — The real test: do scripts generated by Scriptr actually get filmed and posted?

---

## Tech Stack Reference

See [tech_stack.md](file:///c:/Users/oluko/Projects/Scriptr/docs/tech_stack.md) for full architecture details.

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (PWA) |
| Backend | FastAPI (Python) on Google Cloud Run |
| Database | Supabase (PostgreSQL) |
| AI | Gemini 2.5 Pro |
| Auth | Supabase Auth |
