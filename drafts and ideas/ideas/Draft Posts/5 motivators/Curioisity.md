# Implementation Spec: "Learn how to learn" Day 0–Day 7 Async Trial System (Skool.com)

## 1. Why We Are Doing This

**Business Goal:** Maximize Day-7 trial conversion to `\$67/month` (card required up front) inside a 100% async, no-live-calls Skool.com community.

**Customer Reality:** Our buyer is a solo knowledge worker who scrolls X, watches YouTube video essays, saves bookmarks, and joins communities because it *feels* like moving forward—yet cannot recall or apply what they consumed 24 hours later. They do **not** arrive with a tidy study routine or formal project notes. If onboarding feels like school homework, they bounce. If the Classroom is left wide open, they binge theory lessons, feel temporarily inspired, change zero habits, and cancel on Day 6.

**Behavioral Design:** The 7-day trial is structured as **one frictionless async experiment** running alongside a **1-lesson/day conceptual drip**. It operationalizes three cognitive mechanisms directly on the member's existing X/YouTube habit and finishes by **Day 4–5**, leaving a 48-hour safety buffer before the Day-7 `\$67` charge:

1. **Prediction Error & Productive Failure (Day 0–1):** Surface the gap between *feeling* like they learn from X/YouTube and drawing a blank when asked to recall their last saved video/thread without peeking—done privately in DM so there is zero shame and zero double-work.
2. **Loewenstein's Information-Gap Theory (Day 1–3):** Immediately give them *only* the 2 tactical lessons explaining why their brain deleted that video/thread (`Mission Before Input` + `Interrogate the Material`), then have them hijack the **next** YouTube video or X thread they were already going to click—tied to one real thing they are trying to figure out this week, with **zero notes or bookmarks allowed**.
3. **Applied Cold Retrieval (Day 4–5):** Test whether the idea actually survived 48 hours via a **1:1 Skool DM** (preventing accidental peeking in the Community tab) focused on how it changes their judgment this week. Passing that test proves the `\$67/mo` "Knowledge Executive" promise before billing hits.

## 2. The Plan: Two Synchronized Tracks (Day 0–Day 7)

* **Track A (The 3-Step Action Loop):** Day 0–1 Bookmark Mirror (DM) → Day 2–3 Bouncer Hijack (Public Post) → Day 4–5 Applied Coffee Test (DM).
* **Track B (The Daily Drip):** `0 The 3 Gates of Mastery Protocol` drips **1 lesson/day** (Days 0–6) to demonstrate the intellectual depth of the subscription without allowing Day-0 bingeing. Lessons 3 and 4 are intentionally swapped so each day's reading powers that day's action.

| Trial Day | Track A: Member Action & Founder Trigger | Track B: Daily Drip Lesson (1/Day) |
| --- | --- | --- |
| **Day 0 (Join)** | Receives Auto-DM asking what their last useful YouTube video/X thread was about without checking (or reply `"blank"`). **Their DM reply *is* the diagnostic** (no duplicate public confession). Founder replies 1:1 naming the trap and pointing them to the 2 tactical Hijack lessons unlocking tomorrow. | `0. Adopt the Mindset of Athletes` (ends with 1-line pointer to the Auto-DM test) |
| **Day 1** | Unlocks the **2 Hijack lessons** automatically (no manual waiting room). Reads `2. Mission Before Input` + `5. Interrogate the Material` (~8 min total). | `1. The Operator's Manual for Your Mind` (ends with link to the 2 Hijack lessons) |
| **Day 2 (Hour 48)** | *Active members:* Hijack the **next YouTube video or X thread** they were already going to open—attach 1 real question they're trying to figure out this week, take **zero notes/bookmarks**, and post a 3-line **Bouncer Hijack** in `🧪 Bouncer Hijacks`. Founder comments within 12–24h locking in 1 standardized Coffee Pushback question. *Stalled members (no DM reply or Hijack yet):* Founder sends the **Hour-48 Stall DM**. | `2. Attention and Curiosity` (explains why passive saves get deleted → links to `🧪 Bouncer Hijacks`) |
| **Day 3** | *Buffer day* for anyone who stalled on Day 2 to run their Hijack (still finishes 48h test by Day 5, ahead of billing). | `4. The Power of the Right Question` *(swapped)* — reinforces the Hijack |
| **Day 4–5** | **48 hours after their Hijack post:** Founder sends the **Coffee Test in Skool DM** (never a thread reply, so they can't peek at their Day-2 post). Member answers cold on how the idea changes what they do/think this week. Founder confirms the **Day 0 `"blank"` → Day 4/5 applied cold recall** shift and **manually unlocks Course 2 (`Encoding`)**. | **Day 4:** `3. The Diminishing Returns of Active Recall` *(swapped)* — primes cold retrieval. **Day 5:** `5. The Foundational Power of Memory` — lands alongside the Coffee Test. |
| **Day 6** | Member explores `Encoding` (Week 2 preview) and sees the Month-1 roadmap. | `6. Why Goals Are Making You Miserable` — bridges into `Dream & Strategy` + Month 1. |
| **Day 7 (Billing)** | Card charges `\$67/mo`. **Course 3** unlocks automatically via Skool's 7-day time-drip. | Full paid library active. |

## 3. How We Will Do It: Step-by-Step Skool Setup

### Step A: Configure Skool Classroom (4 Courses)

*Platform rules:* Skool sets access controls (`Open to all`, `Only some members`, `Unlock after X days`) at the **Course level**, and time-based drip (`Unlock X days after joining`) at the **Module (folder) level** inside a course.

1. **Course 0: `Start Here: The 3 Gates Protocol` — Access: `Open to all**`
* Create **7 top-level Modules** inside this course (1 lesson per Module so Skool drips 1/day):
* Module 1 (**Day 0 / Immediate**): `0. Adopt the Mindset of Athletes`
* Module 2 (**Drip: Day 1**): `1. The Operator's Manual for Your Mind`
* Module 3 (**Drip: Day 2**): `2. Attention and Curiosity`
* Module 4 (**Drip: Day 3**): `4. The Power of the Right Question`
* Module 5 (**Drip: Day 4**): `3. The Diminishing Returns of Active Recall`
* Module 6 (**Drip: Day 5**): `5. The Foundational Power of Memory`
* Module 7 (**Drip: Day 6**): `6. Why Goals Are Making You Miserable`


* *(Optional UI cleanup: If 6 padlocks in the left sidebar feel cluttered, group these into 4 Modules dripped on Day 0, Day 2, Day 4, and Day 6.)*
* **Mandatory edit:** Add a 1-line CTA at the bottom of each lesson pointing to the matching Track A step.


2. **Course 1: `The Bouncer Protocol (Day 1 Action)` — Access: `Unlock after 1 day**` *(No manual gate delay—unlocks automatically on Day 1 so members never stall waiting for approval.)*
* Upload **ONLY 2 lessons** from `1. Attention On Command`:
1. `2. Mission Before Input`
2. `5. Interrogate the Material` (embed the `🧪 Bouncer Hijacks` template and link directly at the bottom of this lesson)


* **Do not** put the other 6 `Attention On Command` lessons or the 12-lesson `Dream and Strategy` folder here—that prevents an 8-lesson binge dump during the trial.


3. **Course 2: `Encoding & Full Attention System` — Access: `Only some members**` *(Manual founder unlock on Day 4–5 immediately after the member completes their DM Coffee Test.)*
* Upload the remaining 6 lessons of `1. Attention On Command` + your `Encoding` module here.


4. **Course 3: `How To Remember Everything & Strategy` — Access: `Unlock after 7 days**`
* Upload `3 How To Remember Everything` and `2. Dream and Strategy` here so they unlock automatically on conversion, preventing trial-and-rip.



### Step B: Configure Community Categories & Pinned Post

Keep the community feed concentrated into **2 Categories** at launch (no "Introduce Yourself" thread):

1. `🧪 Bouncer Hijacks` (the single primary public action feed—keeps early community activity visibly alive)
2. `💬 Open Discussion` (questions and observations)

Create **1 Pinned Post** at the top of the Community feed titled **`START HERE: Your First 7 Days (No Course Bingeing)`**:

* 3-line summary: **Day 0–1 Bookmark Mirror (DM) → Day 2–3 Bouncer Hijack (Post below) → Day 4–5 Coffee Test (DM)**.
* Explains that `Start Here` drips 1 short lesson/day, the 2-lesson `Bouncer Protocol` unlocks automatically on Day 1, and `Encoding` unlocks after the Day 4–5 Coffee Test.
* Includes the copy-paste `🧪 Bouncer Hijacks` template.

### Step C: Exact Copy-Paste Scripts & Templates

**1. Native Skool Auto-DM (Settings → Plugins → Auto DM on join):**

```text
Welcome to Learn how to learn. Most of the Classroom is locked on purpose so you don't end up hoarding another course—a short lesson in "Start Here" unlocks each day, and the 2-lesson Bouncer Protocol unlocks tomorrow.

Quick 30-second test before you click anything:

Think of the last YouTube video, podcast, or X thread you saved or watched because it felt genuinely useful. Without checking your bookmarks or history—can you remember the main idea well enough to use it today?

Reply with either the 1-sentence idea, or just reply "blank." (Most people are blank—that's literally why we start here.)

```

*Founder 1:1 Reply to their `"blank"` or topic DM:*

```text
Completely normal—your brain treats "maybe useful later" content as entertainment and flushes it overnight.

Tomorrow your 2-lesson Bouncer Protocol unlocks (takes ~8 min to read). Pick ONE real thing you're trying to figure out this week, hijack the next YouTube video or X thread you were already going to open, and drop 3 lines in 🧪 Bouncer Hijacks.

```

**2. Hour-48 Stall DM (Sent on Day 2 to anyone who hasn't replied to Auto-DM or posted a Hijack):**

```text
Hey [Name] — noticed you haven't jumped into the Bouncer Hijack yet.

No pressure at all. Usually when someone stalls here it's one of three things:

A) Haven't had 10 minutes to read the 2 Bouncer lessons yet.
B) Not sure what to pick for the "thing I'm trying to figure out this week."
C) Felt awkward posting in the feed.

Just reply A, B, or C—and if it's C, you can send your 3 lines right here in DM instead.

```

**3. `🧪 Bouncer Hijacks` Post Template (Day 2–3):**

```text
TITLE: [Hijack] Topic of the video/thread

1. WHAT I'M TRYING TO FIGURE OUT THIS WEEK (one real decision, idea, or thing I want to move forward):
2. NO-NOTES VERDICT (what changed how I think/act — or "failed my question, closed it at 3 min"):
3. 48-HOUR COFFEE TEST: In 2 days, DM me and ask how this changes [specific thing] without letting me check this post.

```

*Founder Comment Rules on Hijack Posts (within 12–24h):*

* **If they closed a bad video early (`"closed it at 3 min"`):** Reply: *"That's a real win—Good Students finish mediocre videos out of guilt, Knowledge Executives close the tab. Run this once more tomorrow on a video/thread that actually earns your time."*
* **If they completed a Hijack:** Do **not** give generic praise. Pick **1 of these 3 standardized Coffee Pushback prompts** and comment:
1. *"Locked in. In 48 hours I'll DM you cold to ask: how does this change one actual decision or move you're making this week?"*
2. *"Locked in. In 48 hours I'll DM you cold to ask: what's the main situation where this advice would actually break?"*
3. *"Locked in. In 48 hours I'll DM you cold to ask: if a skeptical friend pushed back on this idea over coffee, what's your 2-sentence rebuttal?"*



**4. Day 4–5 Applied Coffee Test (Sent in Skool DM — NEVER as a thread reply):**

```text
Hey [Name] — 48 hours is up on your [Topic] hijack.

Don't open the Community tab or peek at your post. Cold from memory: [paste the exact pushback question you picked from #1–#3 above].

```

**5. Course 2 Unlock DM (Sent immediately after they reply cold):**

```text
Look at that gap: Day 0 you were blank on what you watched yesterday, and today you just pulled an applied answer cold 48 hours later with zero notes.

I just unlocked Course 2 (Encoding + the rest of Attention On Command) in your Classroom. Week 2 is how we scale this so you can hold 20+ ideas like this for 30+ days.

```

### Step D: External 5-Column Tracker & Daily Founder Ops (10–15 Min/Day)

Because Skool has no native filter for *"Joined 2 days ago + 0 posts"* or *"48-hour Coffee DM due,"* maintain a single **Google Sheet or Notion table** from Member #1:

| Name | Join Date | Day-0 DM Reply? | Hijack Date | Coffee DM Due (+2d) | Status |
| --- | --- | --- | --- | --- | --- |
| Alex M. | Dec 3 | `"blank"` | Dec 5 | **Dec 7** | Unlocked C2 |

**Daily Founder Checklist (once per day):**

1. **Log new joins & reply to Day-0 DMs (3 min):** Add new members from Skool's Members tab (sorted by newest) to the sheet; reply to `"blank"` / topic DMs.
2. **Send Hour-48 Stall DMs (2 min):** Filter sheet for `Join Date = 2 days ago` AND no Hijack yet → send A/B/C DM.
3. **Comment on new `🧪 Bouncer Hijacks` (4 min):** Drop 1 of the 3 standardized pushback comments and log `Coffee DM Due = Today + 2 days` on the sheet.
4. **Run today's Coffee Test DMs & unlocks (4 min):** Filter sheet for `Coffee DM Due = Today` → send the cold DM. For anyone who answered yesterday's Coffee DM, toggle **Course 2** on in Skool and send the unlock DM.

## 4. How We Will Test If It's Good (Falsification Scorecard)

Track these 7 metrics across the **first 20–30 trial members** in the same sheet and review every Sunday.

| Metric (Day 1–7) | Where to Measure | Target | Red-Flag Signal (Broken Loop / Bingeing) |
| --- | --- | --- | --- |
| **1. Mirror Reply Rate (Day 0–1)** | `%` of joins replying to Auto-DM (`"blank"` or topic) within 24h | `≥ 65%` | `< 35%` replies, or generic *"Thanks, excited!"* replies ignoring the test. |
| **2. Hijack Execution (Day 2–3)** | `%` of joins submitting a `🧪 Bouncer Hijack` (public post or `C`-option DM) by Day 4 | `≥ 50%` | High lesson completion on Course 0/1 (`> 70%`) paired with `< 25%` posting a Hijack (passive consumption). |
| **3. Honest Kill Rate** | `%` of Hijacks reporting an early tab-close (`"closed at 3 min"`) or admitting a gap | `15%–35%` | `0%` early closes + long essay-style summaries (signals secret note-taking / "Good Student" performance). |
| **4. Coffee DM Cold Rate (Day 4–5)** | `%` of 48h Coffee DMs receiving a genuine cold, applied answer within 24h | `≥ 65%` of DMs sent | Ghosting the DM, or overly polished AI/note-copied walls of text. |
| **5. Pre-Billing Completion Rate** | `%` of Coffee Tests completed **before Day 6** (at least 24h before `\$67` charge) | `≥ 80%` of completers | Members routinely hitting their 48h test on Day 7/8 (timeline is still slipping past the billing cliff). |
| **6. Drip-Only Lurkers** | `%` of joins completing `≥ 4` Course 0 drip lessons with `0` Hijacks | Compare Day-7 conversion | High Drip-Only Lurker share (`> 40%`) **plus** high Day-6 cancellation (drip is acting as a free newsletter substitute). |
| **7. Day-7 Retention Lift** | `\$67` conversion rate: **Coffee DM Completers** vs. **Non-Completers** | `≥ 2.5×` higher for Completers | Flat conversion between Completers and Non-Completers (loop isn't creating felt `\$67/mo` value). |

### Explicit Pivot Rules (After First 20–30 Trial Members)

* **If Mirror Reply Rate `< 40%`:** Cut the Auto-DM down to 3 sentences total.
* **If Hijack Execution `< 35%`:** Make `Course 1 (The Bouncer Protocol)` open on **Day 0** (instead of Day 1) so motivated joins can run their first Hijack the same day they experience the `"blank"` DM.
* **If Pre-Billing Completion `< 65%`:** Shorten the Coffee Test window from **48 hours to 24 hours** so even Day-3 stallers still hit proof-of-shift by Day 4–5.
* **If Drip-Only Lurkers cancel on Day 6 while Completers convert:** Collapse Course 0 from 7 daily essays to 3–4 short tactical triggers synced strictly to the Hijack and Coffee Test. If Drip-Only Lurkers convert strongly too, leave the 7-day drip untouched.