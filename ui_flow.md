# Scriptr — UI Flow & Screen Descriptions

> **Status**: Draft
> **Last Updated**: February 24, 2026
> **Purpose**: A clear walkthrough of every screen in the MVP. No wireframes — just what each screen does, what's on it, and how users move between them.

---

## Screen Map

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  LOGIN   │────▶│  HOME /      │────▶│  QUESTIONING │────▶│  SCRIPT      │
│          │     │  INPUT       │     │  (Chat)      │     │  OUTPUT      │
└──────────┘     └──────┬───────┘     └──────────────┘     └──────┬───────┘
                        │                                         │
                        │                                         ▼
                 ┌──────▼───────┐                          ┌──────────────┐
                 │  SCRIPT      │◀─────────────────────────│  REFINE      │
                 │  HISTORY     │                          │  (Edit mode) │
                 └──────────────┘                          └──────────────┘
```

**Total screens: 5** (Login, Home/Input, Questioning, Script Output, Script History)
**Plus 1 mode**: Refine (an interactive state within Script Output, not a separate page)

---

## Screen 1: Login

**Route**: `/login`

**Purpose**: Simple auth gate. Get the user in with minimal friction.

### What's On Screen

| Element | Description |
|---------|-------------|
| **App logo / name** | "Scriptr" — simple text logo, nothing heavy |
| **Email input** | Standard email field |
| **Password input** | Standard password field (or magic link option) |
| **Login button** | Primary CTA |
| **Sign up link** | "Don't have an account? Sign up" — leads to a minimal sign-up form (email + password, that's it) |

### Behavior

- On successful login → redirect to **Home / Input** screen
- On failed login → inline error message
- If already logged in → skip straight to Home
- MVP: No social login, no forgot password flow (keep it simple — can reset via Supabase dashboard)

### Design Notes

- Clean, minimal, dark-themed
- No onboarding tutorial for MVP — the app is self-explanatory

---

## Screen 2: Home / Input

**Route**: `/` (root, authenticated)

**Purpose**: The starting point. The user dumps their rough video idea here.

### What's On Screen

| Element | Description |
|---------|-------------|
| **Header** | "Scriptr" logo + navigation (Home, History) + user avatar/logout |
| **Greeting** | Brief, warm prompt: *"What story do you want to tell?"* |
| **Text input area** | Large, comfortable textarea. Placeholder: *"Dump your video idea here — rough is fine, messy is fine. Just get it out."* No character limit. |
| **Voice input button** | Microphone icon below or beside the text area. Tap to start speech-to-text. Tap again to stop. Transcribed text appears in the text area. |
| **Submit button** | *"Let's build this script"* — disabled until there's at least some text in the input |
| **Recent scripts** | Below the input area: a compact list of the 3-5 most recent scripts (title + date). Quick access without going to full history. |

### Behavior

- **Text input**: User types freely. No validation beyond "not empty."
- **Voice input**: On tap, browser requests microphone permission (first time only). Speech is transcribed in real-time into the text area. User can edit the transcription before submitting.
- **Submit**: Sends the raw text to the backend. Shows a brief loading state (*"Analyzing your idea..."*). On success → navigate to **Questioning** screen.
- **Recent scripts**: Tapping a script → navigates to **Script Output** screen for that script.

### Design Notes

- The text area should feel inviting, not clinical. Big, roomy, with a casual placeholder.
- The voice button should have a clear recording state (pulsing animation, color change).
- Keep the page uncluttered — this is a creative space, not a dashboard.

---

## Screen 3: Questioning

**Route**: `/session/{id}/questions`

**Purpose**: The AI asks follow-up questions one at a time in a conversational chat-like interface. This is where the magic happens — the user's answers become the raw material for their script.

### What's On Screen

| Element | Description |
|---------|-------------|
| **Header** | "Scriptr" logo + a subtle progress indicator (e.g., "Question 2 of 5") |
| **Chat area** | Scrollable chat-style view. AI questions appear as message bubbles on the left. User answers appear on the right. |
| **Current question** | The active question displayed prominently at the bottom of the chat, above the input area |
| **Text input** | Text field for typing an answer. Placeholder: *"Type your answer..."* |
| **Voice input button** | Microphone icon — same behavior as the Home screen. Transcribes into the text field. |
| **Send button** | Arrow/send icon — submits the answer and triggers the next question |
| **Skip button** | Small, secondary text link: *"Skip this question"* — moves to the next question without an answer |

### Behavior

- Questions are presented **one at a time**. After answering (or skipping), the next question appears with a brief typing animation (feels natural, not instant).
- The chat area scrolls to keep the current question visible at the bottom.
- **Voice answers**: Same speech-to-text flow. User can edit before sending.
- **Skip**: The question is marked as skipped. The AI will work without that input during generation.
- **After last question**: A brief transition message (*"Got it. Building your script..."*) with a loading state. Then navigate to **Script Output** screen.
- **Back/exit**: User can leave mid-session. Progress is saved. They can return to finish later (session stays in "questioning" status).

### Design Notes

- Should feel like texting a friend, not filling out a survey.
- AI messages should have a slight delay before appearing (simulates "thinking"), even if the response is instant. This makes it feel more conversational.
- Keep the chat bubbles clean — no avatars needed for MVP. Just left-aligned (AI) and right-aligned (user).
- Progress indicator is subtle — don't make it feel like a progress bar in a form.

---

## Screen 4: Script Output

**Route**: `/session/{id}/script`

**Purpose**: Display the generated script in a clear, labeled format. The user reviews it and can take action (accept, regenerate, edit sections).

### What's On Screen

| Element | Description |
|---------|-------------|
| **Header** | "Scriptr" logo + navigation + script title (auto-generated) |
| **Script sections** | Each section displayed as a distinct card/block with: section label (🎣 HOOK, 📍 CONTEXT, 🔥 TENSION, 💡 PIVOT, 🎁 PAYOFF), estimated time badge (e.g., "~5 sec"), the script text |
| **Production notes** | A collapsible section at the bottom with filming/editing suggestions |
| **Total duration** | Small badge showing estimated total (e.g., "~60-90 seconds") |
| **Action buttons** | Fixed at the bottom of the screen: |
| | • *"Accept & Save"* — marks script as final, saves to history |
| | • *"Regenerate"* — generates entirely new version from same inputs |
| | • *"New Idea"* — returns to Home screen to start fresh |
| **Section edit triggers** | Each section card has a small edit icon (pencil). Tapping it opens the **Refine** mode for that section. |

### Behavior

- **Accept & Save**: Script status → "complete". Navigates to Home or shows a success confirmation. Script appears in history.
- **Regenerate**: Shows loading state (*"Writing a fresh take..."*). New script replaces the current one. Version number increments. Previous version is still accessible.
- **Section edit** (pencil icon): Opens a refine input at the bottom of that specific section card (see Refine mode below).
- **New Idea**: Confirms (*"Start a new script? This one will be saved as a draft."*) → navigates to Home.
- **Copy text**: Each section has a subtle copy icon to copy that section's text to clipboard. Also a "Copy full script" option in the header.

### Design Notes

- The script should look clean and readable — like a polished document, not a code editor.
- Section labels should be visually distinct (color-coded or icon-differentiated).
- Time badges are subtle, secondary information.
- The script text should use a readable, slightly larger font. Think reading mode.
- Production notes are collapsed by default — tap to expand. They're useful but secondary.

---

## Refine Mode (Within Script Output)

**Not a separate route** — this is an interactive state within the Script Output screen.

**Purpose**: Let the user give feedback on a specific section and have the AI rewrite just that part.

### What's On Screen

When the user taps the edit (pencil) icon on a section:

| Element | Description |
|---------|-------------|
| **Highlighted section** | The selected section card expands or highlights to show it's being edited |
| **Feedback input** | A text field appears below the section: *"What would you change? (e.g., 'make it more aggressive', 'use a different hook style')"* |
| **Rewrite button** | *"Rewrite this section"* — sends the feedback + context to the AI |
| **Cancel** | *"Cancel"* — collapses back to normal view |

### Behavior

- **Rewrite**: Shows a brief loading state on that section card only. The AI regenerates ONLY that section. The new text replaces the old text with a subtle animation.
- **Cancel**: Closes the feedback input, returns to normal script view.
- The user can edit multiple sections in sequence (one at a time).
- Each section rewrite is saved — the user can see the current version vs. the original if needed (future enhancement, not MVP).

---

## Screen 5: Script History

**Route**: `/history`

**Purpose**: View all past scripts. Quick reference, re-read, or return to a previous session.

### What's On Screen

| Element | Description |
|---------|-------------|
| **Header** | "Scriptr" logo + navigation (Home, History active) |
| **Search/filter** | Simple text search by script title or content (MVP: optional, can skip) |
| **Script list** | Vertical list of all scripts, most recent first. Each item shows: |
| | • **Title** (auto-generated) |
| | • **Date** (e.g., "Feb 24, 2026") |
| | • **Status badge** ("Complete" or "Draft") |
| | • **First line preview** (the hook, truncated) |
| **Empty state** | If no scripts yet: *"No scripts yet. Go tell a story."* with a CTA button to Home |

### Behavior

- **Tap a script** → navigates to **Script Output** screen for that script (read-only if completed, or resumable if draft).
- **Draft scripts**: If a session was abandoned mid-questioning, it shows as "Draft." Tapping it resumes from where the user left off.
- **Delete** (future): Swipe-to-delete or a delete icon. Not critical for MVP but nice to have.

### Design Notes

- Keep it simple — a clean list, nothing fancy.
- Status badges: "Complete" in green, "Draft" in amber/yellow.
- The hook preview gives enough context to remember what the script was about.

---

## Navigation Structure

| Element | Location | Behavior |
|---------|----------|----------|
| **Home** | Nav bar / header | Goes to input screen (always accessible) |
| **History** | Nav bar / header | Goes to script history |
| **Logout** | User avatar dropdown or settings icon | Logs out, returns to login |

- Navigation is minimal: just **Home** and **History** in the header.
- During the Questioning flow, navigation is hidden or minimized to avoid accidental exits. A back button with a confirmation dialog is the only escape.
- On mobile (PWA), the header collapses to a hamburger or bottom tab bar.

---

## Responsive / PWA Behavior

| Scenario | Behavior |
|----------|----------|
| **Desktop** | Full-width layout. Chat area and script output centered with comfortable max-width (~720px). |
| **Mobile browser** | Fully responsive. Input areas and buttons are thumb-friendly. Voice button is prominent. |
| **Installed PWA** | Same as mobile browser but full-screen (no browser chrome). App icon on home screen. |
| **Offline** | Previously viewed scripts are viewable from cache. New script creation requires internet. Offline banner shown if disconnected. |

---

## Screen Flow Summary

```
Login ──▶ Home/Input ──▶ Questioning ──▶ Script Output ──▶ Accept (→ Home)
                │                                │
                │                                ├──▶ Regenerate (loop)
                │                                ├──▶ Refine section (loop)
                │                                └──▶ New Idea (→ Home)
                │
                └──▶ Script History ──▶ View Script (→ Script Output)
```

**Happy path**: Login → Type/speak idea → Answer 3-7 questions → Review script → Accept → Done. **~5-10 minutes.**
