# Implementation Spec: "Learn how to learn" Day 0–Day 7 Async Trial System (Skool.com)

## 1. Why We Are Doing This

**The Business Goal:** Maximize Day-7 trial conversion to `$67/month` (card up front) inside a 100% async, no-live-calls Skool.com community.

**The Customer Reality:** Our buyer is a solo knowledge worker who spends hours scrolling X, watching YouTube video essays, saving bookmarks, and buying courses/communities because it *feels* like moving forward—yet cannot recall or apply what they consumed 24 hours later. They do **not** arrive with a tidy study schedule or formal project notes. If onboarding feels like school homework, they will churn immediately. If the Classroom is left wide open, they will binge theory lessons, feel temporarily inspired, change zero habits, and cancel on Day 6.

**The Behavioral Solution:** Instead of a passive resource library, the 7-day trial is engineered as **one continuous async experiment** running alongside a **1-lesson/day conceptual drip**. It operationalizes three cognitive mechanisms directly on the member's existing X/YouTube consumption habit:

1. **Prediction Error (Day 0):** Expose the gap between *feeling* like they learn from X/YouTube and drawing a blank when asked to recall their last saved video/thread without peeking.
2. **Productive Failure & Loewenstein's Information-Gap Theory (Day 1–2):** Let them experience a concrete, zero-shame recall failure on *their own* recent bookmark/video *before* unlocking the fix—creating a narrow, personal curiosity gap (*"Why did my brain delete that?"*).
3. **Open-Loop Mechanism Test & Cold Retrieval (Day 3–6):** Have them hijack the *next* YouTube video or X thread they were already going to click using one protocol (no notes/bookmarks allowed), then ping them 48 hours later for a cold-recall "Coffee Test." Passing that test on Day 5–6 delivers undeniable personal proof right before the Day-7 `$67` charge.

## 2. The Plan: Two Synchronized Tracks (Day 0–Day 7)

The trial runs on two parallel tracks that reinforce each other:

* **Track A (The Action Loop):** Day 0 Bookmark Mirror (DM) → Day 1–2 Bookmark Autopsy (Post) → Day 3–4 Bouncer Hijack (Post) → Day 5–6 48-Hour Coffee Test (Reply).
* **Track B (The Daily Drip):** `0 The 3 Gates of Mastery Protocol` drips **1 lesson per day** (Days 0–6) to prove the intellectual value of the subscription without allowing Day-0 bingeing. Lessons 3 and 4 are intentionally swapped so each day's reading powers that day's action.

| Trial Day | Track A: Member Action & Founder Trigger | Track B: Daily Drip Lesson (1/Day) |
| --- | --- | --- |
| **Day 0 (Join)** | Receives Auto-DM asking what their last useful YouTube video/X thread was about without checking (or reply `"blank"`). Founder replies 1:1 and points to the Autopsy. | `0. Adopt the Mindset of Athletes` (ends with the Bookmark Mirror CTA) |
| **Day 1** | Posts a 3-line **Bookmark Autopsy** in `🔍 Bookmark Autopsies`. Founder diagnoses the "maybe useful later" trap, gives them 1 question for their next scroll, and **manually unlocks Course 1 (`Attention On Command`)**. | `1. The Operator's Manual for Your Mind` (ends with Autopsy template + link) |
| **Day 2 (Hour 48)** | *If no Autopsy posted:* Founder sends the **Hour-48 Stall DM** (A/B/C diagnostic with a private DM escape hatch). | `2. Attention and Curiosity` (explains why their Autopsy failed → points to Course 1) |
| **Day 3–4** | Reads `2. Mission Before Input` + `5. Interrogate the Material` in Course 1. Hijacks the **next YouTube video or X thread** they were already going to open: sets 1 selfish question before hitting play, takes **zero notes/bookmarks**, and posts a 3-line **Bouncer Hijack** in `🧪 Bouncer Hijacks`. Founder replies with 1 casual "coffee pushback" question and tells them *not* to answer for 48 hours. | **Day 3:** `4. The Power of the Right Question` *(swapped)* — powers the Bouncer Hijack. **Day 4:** `3. The Diminishing Returns of Active Recall` *(swapped)* — builds tension for the 48h test. |
| **Day 5–6** | Founder replies to their Day 3–4 thread with an `@[Name]` ping (triggering a Skool notification). Member answers cold without scrolling up. Founder confirms the **Day 0 `"blank"` → Day 5 cold retrieval** shift and **manually unlocks Course 2 (`Encoding`)**. | **Day 5:** `5. The Foundational Power of Memory` — lands the exact day they pass the Coffee Test. **Day 6:** `6. Why Goals Are Making You Miserable` — bridges into Month 1. |
| **Day 7 (Billing)** | Card charges `$67/mo`. **Course 3** unlocks automatically via Skool's 7-day time-drip. | Full core system now active. |

## 3. How We Will Do It: Step-by-Step Skool Setup

### Step A: Configure Skool Classroom (4 Courses)

*Platform constraint:* In Skool, access controls (`Open to all`, `Only some members`, `Unlock after X days`) are set at the **Course level**, while time-based lesson drip (`Unlock X days after joining`) is set at the **Module (folder) level** inside a course.

1. **Course 0: `Start Here: The 3 Gates Protocol` — Access: `Open to all**`
* Create **7 separate top-level Modules** inside this course (one lesson per Module so Skool can drip them daily):
* Module 1 (**Day 0 / Immediate**): `0. Adopt the Mindset of Athletes`
* Module 2 (**Drip: Day 1**): `1. The Operator's Manual for Your Mind`
* Module 3 (**Drip: Day 2**): `2. Attention and Curiosity`
* Module 4 (**Drip: Day 3**): `4. The Power of the Right Question`
* Module 5 (**Drip: Day 4**): `3. The Diminishing Returns of Active Recall`
* Module 6 (**Drip: Day 5**): `5. The Foundational Power of Memory`
* Module 7 (**Drip: Day 6**): `6. Why Goals Are Making You Miserable`


* **Mandatory edit:** Add a 1-line CTA at the bottom of each lesson pointing to the matching Track A step (e.g., Day 1 links to `🔍 Bookmark Autopsies`; Day 3 links to `🧪 Bouncer Hijacks`).


2. **Course 1: `Attention On Command` — Access: `Only some members**` *(Manual founder unlock after Day 1 Autopsy. Once the community has 15+ active weekly commenters, switch this to `Unlock at Level 2 (5 points)`.)*
* Upload **only** the `1. Attention On Command` folder (8 lessons, highlighting `2. Mission Before Input` and `5. Interrogate the Material`).
* At the bottom of `5. Interrogate the Material`, embed the `🧪 Bouncer Hijacks` template and instructions.
* **Do not** put the 12-lesson `2. Dream and Strategy` folder in Course 1—it distracts trial users from running their first hijack.


3. **Course 2: `Encoding` — Access: `Only some members**` *(Manual founder unlock on Day 5–6 after their 48-Hour Coffee Test reply.)*
4. **Course 3: `How To Remember Everything & Strategy` — Access: `Unlock after 7 days**`
* Upload `3 How To Remember Everything` and `2. Dream and Strategy` here so they unlock automatically upon conversion, preventing trial-and-rip.



### Step B: Configure Community Categories & Pinned Post

Create exactly **3 Community Categories** during launch (no "Introduce Yourself" category—intros encourage passive performance):

1. `🔍 Bookmark Autopsies`
2. `🧪 Bouncer Hijacks`
3. `💬 Open Discussion`

Create **1 Pinned Post** at the top of the Community feed titled **`START HERE: Your First 7 Days (No Course Bingeing)`** containing:

* A 3-bullet overview: **Day 1 Bookmark Autopsy → Day 3 Bouncer Hijack → Day 5 Coffee Test**.
* A note explaining that Course 1 unlocks after the Autopsy, Course 2 unlocks after the Coffee Test, and `Start Here: The 3 Gates Protocol` drips 1 lesson/day.
* The copy-paste `🔍 Bookmark Autopsies` template below.

### Step C: Exact Copy-Paste Templates & Messages

**1. Native Skool Auto-DM (Settings → Plugins → Auto DM on join):**

```text
Welcome to Learn how to learn. Most of the Classroom is locked on purpose so you don't end up hoarding another course—a new short lesson in "Start Here" unlocks each day.

Quick 30-second test before you click anything:

Think of the last YouTube video, podcast, or X thread you saved or watched because it felt genuinely useful. Without checking your bookmarks or history—can you remember the main idea well enough to use it today?

Reply with either the 1-sentence idea, or just reply "blank." (Most people are blank—that's literally why we start here.)

```

**2. `🔍 Bookmark Autopsies` Post Template (Day 1–2):**

```text
TITLE: [Autopsy] What I watched vs. what actually stuck

1. OPEN YOUR YOUTUBE HISTORY OR X BOOKMARKS. Grab the last "useful" thing you saved/watched: [Title or topic]
2. BEFORE RE-OPENING IT: What did you actually remember? (One honest line—"nothing" counts.)
3. WHY YOU SAVED IT: What fuzzy thing in your life/work were you hoping this would help move forward?

```

**3. Hour-48 Stall DM (Sent manually on Day 2 to anyone with 0 posts):**

```text
Hey [Name] — noticed you haven't dropped a Bookmark Autopsy yet.

No pressure at all. Usually when someone stalls here it's one of three things:

A) Felt awkward posting "I forgot what I watched" in public.
B) Opened Skool, saw the locked modules, and wasn't sure what to do next.
C) Just busy and haven't had 3 minutes to look at it.

Reply A, B, or C—and if it's A, you can just tell me right here in DM instead.

```

*(If they reply `A`, let them send the 3-line Autopsy privately in DM and still unlock Course 1.)*

**4. `🧪 Bouncer Hijacks` Post Template (Day 3–4):**

```text
TITLE: [Hijack] Topic of the video/thread

1. QUESTION FOR THE BOUNCER (the 1 thing I actually needed before hitting play):
2. NO-NOTES VERDICT (what changed how I think/act — or "failed my question, closed it at 3 min"):
3. 48-HOUR COFFEE TEST: In 2 days, ask me [1 specific thing from this] without letting me scroll up.

```

*Founder Reply Rules on Hijack Posts:*

* **Standard hijack:** Do not give empty praise. Reply within 12–24h with one concrete scenario: *"Locked in. Pretend we're grabbing coffee in 2 days and I push back on this: [1 realistic snag]. Don't answer yet—I'll ping you in 48 hours."*
* **Early close (`"closed it at 3 min"`):** Validate it immediately: *"That's a real win—Good Students finish bad videos out of guilt, Knowledge Executives close the tab. Run this once more tomorrow on a video that actually earns your time."*

**5. Day 5–6 Coffee Test Ping & Course 2 Unlock:**

* **48 hours after their Hijack post**, reply to your own comment on their thread:
`@[Name] 48 hours is up. Don't scroll up—what's your answer?`
* **After they reply cold**, unlock **Course 2 (`Encoding`)** and send this 2-line DM:
`Day 0 you were blank on what you watched yesterday. Today you just pulled that idea cold 48 hours later with zero notes. I unlocked Encoding—Week 2 is how we make 20 of these stick for 30+ days.`

### Step D: Daily 10-Minute Founder Operating Cadence

Run this checklist once per day inside Skool (no external tools required at launch; optional Zapier webhook on "New Member" + 48h delay can remind you of Step 4):

1. **DMs (3 min):** Reply to new Auto-DM `"blank"` / topic responses; point them to `🔍 Bookmark Autopsies`.
2. **Autopsies (3 min):** Comment on new `🔍 Bookmark Autopsies` posts (name the trap + give them 1 concrete question for their next scroll), then open their profile in **Members** and toggle **Course 1** on.
3. **48-Hour Coffee Queue (2 min):** Open `🧪 Bouncer Hijacks`, check posts dated **2 days ago**, and drop the `@[Name]` cold-check ping. Unlock **Course 2** for anyone who answered yesterday's ping.
4. **Hour-48 Stall Check (2 min):** Open **Members**, filter `Joined: 2 days ago` with `0 posts`, and send the A/B/C Stall DM.

## 4. How We Will Test If It's Good (Falsification Scorecard)

Track these 7 metrics across your **first 20–30 trial members** in a simple spreadsheet updated every Sunday using Skool's Members tab, DM inbox, and Classroom progress bars.

| Metric (Day 1–7) | How to Measure in Skool | Target | Red-Flag Signal (Broken Loop / Bingeing) |
| --- | --- | --- | --- |
| **1. Mirror Reply Rate (Day 0)** | `%` of joins replying to Auto-DM (`"blank"` or topic) within 24h | `≥ 65%` | `< 35%` replies, or generic *"Thanks, excited!"* replies ignoring the test. |
| **2. Autopsy Activation (48h)** | `%` of joins completing a Bookmark Autopsy (public post or `A`-option DM) within 48h | `≥ 55%` | High `"blank"` DM replies (`> 60%`) but `< 25%` posting an Autopsy. |
| **3. Hijack Execution (Day 3–4)** | `%` of Course 1 unlocks posting in `🧪 Bouncer Hijacks` within 48h | `≥ 55%` of unlocks | `75%+` of Course 1 lessons checked off with **0** Hijack posts (course bingeing). |
| **4. Honest Kill Rate** | `%` of Hijacks reporting an early tab-close (`"closed at 3 min"`) or admitting a gap | `15%–35%` | `0%` early closes + polished, essay-style summaries (signals secret note-taking / "Good Student" performance). |
| **5. Coffee Test Cold Rate (Day 5–6)** | `%` of Day-5 `@mention` pings getting an unedited cold reply within 24h | `≥ 65%` of pings | Ghosting the ping, or overly polished AI/note-copied replies. |
| **6. Drip-Only Lurkers** | `%` of joins completing `≥ 4` daily drip lessons with `0` Autopsies and `0` Hijacks | Track conversion split | High Drip-Only Lurker share (`> 40%`) **combined with** high Day-6 cancellation (means the drip is acting as a free newsletter substitute). |
| **7. Day-7 Retention Lift** | `$67` conversion rate: **Coffee Test Completers** vs. **Non-Completers** | `≥ 2.5×` higher for Completers | Flat conversion between Completers and Non-Completers (means the loop isn't driving perceived transformation). |

### Explicit Pivot Rules (After First 20–30 Trial Members)

* **If Mirror Reply Rate `< 40%`:** Cut the Auto-DM down to 3 sentences total.
* **If Mirror Replies `> 60%` but Autopsy Activation `< 40%`:** Make the Bookmark Autopsy **DM-only** and reserve public posting strictly for Day 3 (`🧪 Bouncer Hijacks`).
* **If Course 1 lesson completion `> 70%` but Hijack Execution `< 30%`:** Course 1 has too many lessons unlocked at once—strip Course 1 down to **only** `2. Mission Before Input` and `5. Interrogate the Material` until their first Hijack is posted.
* **If Drip-Only Lurkers cancel at Day 6 while Loop Completers convert:** Tighten the bottom CTAs in the daily drip lessons (or shorten the essays) so reading never feels like "enough." If Drip-Only Lurkers convert strongly too, leave the drip untouched.

# critique of the plan

### Overall Verdict

This is a massive upgrade over where you started. Whoever/whatever generated this actually listened to the cognitive principles: anchoring on X bookmarks and YouTube watch history meets your buyer in their real habit, the `"blank"` Auto-DM removes shame, the Day 0 → Day 5 arc directly targets Day-7 conversion, and the Falsification Scorecard (especially **Honest Kill Rate** and **Drip-Only Lurkers**) is legitimately sharp.

**However, if you launch this exact spec as written, it will break in five predictable places**—mostly around **7-day timeline math**, **friction before payoff**, and **Skool's actual UI mechanics**. 

Here are the 5 structural flaws to fix before you build it.

---

### 1. The Day 0 → Day 1 Redundancy + Manual-Unlock Dead Zone (Biggest Conversion Risk)

Look at what you’re making a new paying-intent trialist do before they get *any* actual method:
1. **Day 0 Auto-DM:** *"Think of your last saved YouTube video/X thread. Can you remember it? Reply `'blank'`."*
2. Wait for founder to reply 1:1 and tell them to go post a Bookmark Autopsy.
3. **Day 1 Public Post:** *"Grab your last saved YouTube video/X thread. What did you remember? (`'nothing'` counts.)"*
4. Wait up to **24 hours** for founder to manually toggle Course 1 on.

**Two things go wrong here:**
* **Curiosity decay:** You open a clean Loewenstein information gap on Day 0 (`"blank"`), and then instead of letting them act on that itch, you ask them to repeat almost the exact same confession publicly in a forum—and then sit in a locked waiting room for up to 24 hours.
* **The 7-day math breaks on normal human delays:** If someone joins Monday, stalls until your Wednesday Hour-48 DM, posts their Autopsy Wednesday night, gets Course 1 unlocked Thursday morning, reads lessons and runs a Hijack Friday… **48 hours later is Sunday—Day 7/8, *after* their $67 card charge.** Your primary proof-of-value event misses the billing cliff.

**Surgical Fix:**
* **Collapse Day 0 and Day 1, and start the clock earlier.** Make the Auto-DM point straight to the 3-line Autopsy (or accept their DM reply *as* the Autopsy for Day 0—don't make them do the same recall test twice).
* **Don't gate the Hijack protocol behind a manual unlock.** Put the 2 short lessons required to run the Bouncer Hijack (`2. Mission Before Input` + `5. Interrogate the Material`) directly into **Day 1** of the open Start Here track, so a member can do **Autopsy (Day 0–1) → Hijack (Day 2–3) → Coffee Test (Day 4–5)**. That buys you a 48-hour safety buffer before Day-7 billing. Use the manual unlock for *bonus/deeper* Course 1 material or Course 2 (`Encoding`).

---

### 2. You Built a 15-Lesson Binge Trap Inside an Anti-Binge System

Count the lessons unlocked during the 7-day trial in this spec:
* **Course 0:** 7 daily drip lessons (`0` through `6`).
* **Course 1:** 8 lessons unlocked all at once after the Autopsy.
* **Total:** **15 lessons + 4 interactive tasks in 7 days.**

This directly contradicts your own diagnosis. Even the spec's own Pivot Rule confesses to the flaw: *"If Course 1 lesson completion > 70% but Hijack Execution < 30%: strip Course 1 down to only lessons 2 & 5."* 

Why wait 30 churned trialists to fix an error you already spotted on paper? And why drip conceptual essays like `6. Why Goals Are Making You Miserable` on Day 6 when you're trying to train *less consumption, more encoding*? Track B (a daily reading habit) actively competes with Track A (an action habit) and creates the exact "Drip-Only Lurker" problem you're worried about.

**Surgical Fix:**
* **Cut Course 1's trial payload down to ONLY the 2 lessons needed for the Hijack** (`Mission Before Input` + `Interrogate the Material`). Move the other 6 lessons to unlock *after* their first Hijack post (or into Week 2).
* **Cut Course 0 from 7 lessons to 3–4 short, tactical triggers** synced strictly to the actions (Day 0: Mindset + Autopsy; Day 2: Why Autopsies Fail + Hijack setup; Day 4: Why Cold Retrieval Works; Day 6: How Week 2 Scales This). Move pure-essay pieces like `Why Goals Are Making You Miserable` into post-Day-7 content so the trial feels like a **drill**, not a newsletter.

---

### 3. Skool’s UI Breaks the "Don't Scroll Up" Coffee Test

Look at Step C.5:
> *48 hours after their Hijack post, reply to your own comment on their thread: `@[Name] 48 hours is up. Don't scroll up—what's your answer?`*

In Skool, clicking an `@mention` notification drops the user **directly into that post**, with their original Day-3 summary and your Day-3 question sitting visually right above the reply box. Telling a human brain "don't look at the text two inches above your cursor" destroys the integrity of a cold-retrieval test—they'll catch keywords in peripheral vision and either peek out of habit or feel like the test was fake.

**Surgical Fix:**
* **Run the 48-Hour Coffee Test in Skool DM, not as a thread reply.** Send a clean DM: *"48 hours is up—without opening the Community tab, how would you answer [the pushback scenario]?"*
* Bonus: DMs trigger a cleaner notification, feel higher-stakes and more personal right before billing, prevent accidental peeking, and make the follow-up Course 2 unlock DM seamless in the same thread.

---

### 4. The "Daily 10-Minute Cadence" Will Silently Break Around Member #15

The spec assumes Skool has CRM features it doesn't actually have:
* Skool has **no native filter** for `Joined: 2 days ago AND 0 posts` (you have to sort Members by newest and manually click/scan profiles).
* Skool has **no native reminder** for *"show me Hijack posts from 48 hours ago that I haven't pinged yet."*
* Writing a custom diagnostic reply to every Autopsy + inventing a custom "realistic snag" coffee pushback for every Hijack + tracking 48-hour clocks manually + toggling Course 1 & Course 2 permissions per member is **not 10 minutes/day** once you pass ~10 active trialists—it's 30–45 minutes of fragmented admin where people *will* slip through the cracks and miss their Day-5 ping.

**Surgical Fix:**
* **Use a dead-simple 1-tab tracker (Notion, Airtable, or Google Sheet)** from Day 1 with 5 columns: `Name | Join Date | Autopsy (Y/N) | Hijack Date → Coffee DM Due Date | Status`. If you don't track due dates outside Skool, you will miss Coffee Tests.
* **Standardize 3 reusable "Coffee Pushback" prompts** so you aren't inventing bespoke Socratic scenarios from scratch for every YouTube video (e.g., *1. "Explain how you'd apply this to your current week in 2 sentences," 2. "What's the main case where this advice actually breaks?", 3. "If a skeptical client challenged this, what's your rebuttal?"*).

---

### 5. The $67/Month Value Gap ("Remembering a YouTube Video" ≠ "Knowledge Executive")

Using YouTube/X bookmarks is a **great Day-0 wedge** because it's instant and zero-friction. 

**The risk:** On Day 6, right before paying **$67/month** (which is high-ticket for Skool—close to $800/year), a sharp solo knowledge worker asks: *"Okay, cool, I remembered one YouTube video 48 hours later. Is that worth $67 every month?"*

Your `README.md` promises: *"Turn information into clear thinking and better output... ship meaningful output every week."* Right now, the Hijack template stops at *"what changed how I think/act"*—it's still anchored to consumption, not **output**.

**Surgical Fix:**
* **Upgrade Line 1 of the Bouncer Hijack** from *"the 1 thing I actually needed before hitting play"* to:
  > **`1. LIVE WORK BOTTLENECK:`** *The specific decision, draft, client problem, or project I'm working on this week that this video/thread might help with.*
* **Upgrade the Coffee Test** to ask for **applied recall, not trivia recall**: *"Without peeking, how does what you extracted change [that specific work bottleneck] this week?"* Now Day 5 proves the actual $67/mo promise: turning raw inputs into usable judgment on real work.

---

### Quick Skool Platform Fact-Check
* **7 single-lesson modules in Course 0:** Technically works for daily drip in Skool, *but* visually it stacks 7 folders with 6 padlocks on the left sidebar. If you trim Course 0 to 3–4 tactical modules labeled clearly (`Day 0: The Mirror`, `Day 1: The Bouncer`, `Day 4: The Coffee Test`), it looks intentional and matches your `README`'s anti-overwhelm rule.
* **Level 2 unlock later:** Good instinct to keep unlocks manual at launch (`<15` active commenters). Level 2 (5 points) in Skool requires 5 likes from *other* members—if you turn that on too early in a quiet community, nobody can ever unlock Course 1.

### Bottom Line: Should You Ship It?
**Yes—after applying Fixes #1, #2, and #3.** Keep the Auto-DM, the Bookmark Autopsy, the Bouncer Hijack, the 48-hour Coffee Test, and the Falsification Scorecard—those are genuinely strong. Just:
1. Eliminate the Day 0/Day 1 double-confession and don't manually gate the 2 Hijack lessons,
2. Cut the trial classroom down from 15 lessons to ~5 tight tactical ones, and
3. Deliver the 48-hour Coffee Test in DM (tied to a real work bottleneck) tracked on a 5-column sheet.