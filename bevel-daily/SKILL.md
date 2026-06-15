---
name: bevel-daily
description: >
  Health tracker screenshot analysis skill. Use ALWAYS when the user sends a
  screenshot from a health tracking app (with metrics like Recovery, Sleep,
  Strain, Stress, Energy). Reads the metrics, comments on them, and proposes
  a schedule for the rest of the day combining: (1) calendar events, (2) the
  current training program day, (3) current study/work priorities.
  Trigger: any health tracker screenshot, or when the user says "recovery",
  "strain", "sleep score", or "how are my metrics".
---
# Daily Health Coach Skill

> Note: this skill is wired to a personal assistant environment — the
> `event_search_v0` / `user_time_v0` calls below are specific to that setup
> and are illustrative here. The logic (read metrics → fetch calendar →
> reconcile with training + study → produce a plan) is the portable part.

## Purpose
When the user sends a health tracker screenshot, execute the following steps in order.

---

## Step 1 — Read the Screenshot
Extract from the image:
- **Time** (top-left status bar)
- **Recovery %** (green circle)
- **Sleep %** (blue circle)
- **Strain %** (orange circle — if 0% = not yet trained)
- **Stress** (current / average / highest)
- **Energy %**
- **Coaching message** (target strain range if present)

---

## Step 2 — Comment on Metrics (brief)
3–5 lines only. Be direct, not generic. State whether it's a good day for intense training based on recovery. Use the target strain range from the coaching message if available.

**Recovery guide:**
- 85–100% → Intense training OK
- 60–84% → Moderate training, be careful
- <60% → Active recovery or rest

---

## Step 3 — Fetch Today's Calendar Events
Call `event_search_v0` with startTime = start of current day and endTime = end of same day (use `user_time_v0` to get date/timezone). Filter only events for TODAY — not upcoming days.

---

## Step 4 — Determine Training Day
Ask the user which training day they're on if not already stated in the conversation.

| Day | Focus | Main Training |
|-----|-------|---------------|
| D1 | Speed + Lower Body | 5x40m sprints, squats 3x5, deadlifts 3x3 |
| D2 | Cardio + Flexibility | 45–60min Zone 2, 15min stretching |
| D3 | Upper Body | Pull-ups 3xfailure, push-ups 4xmax, plank 2min |
| D4 | HIIT + Core | 4x4 intervals or 100 burpees, leg raises |
| D5 | Power + Flexibility | KB swings / box jumps, upper body mobility |
| D6 | Active Recovery | Hiking/cycling/swim, low HR |
| D7 | Total Rest | — |

Cross-reference training day with Recovery score:
- If high-intensity day (D1/D3/D4/D5) but recovery <60% → suggest shifting to D6 or reducing intensity
- If D1/D3/D4/D5 and recovery >85% → full send
- If D2/D6/D7 → always OK regardless of recovery

---

## Step 5 — Determine Study/Work Priority
From current context or relevant skill, find:
1. What deadline or priority task is closest
2. What has the lowest completion status (most urgent first)
3. If a study/work block already exists in the calendar → confirm it, don't replace it

---

## Step 6 — Present Daily Schedule
Build a **clean timeline** for the rest of the day (from now until sleep).
Merge: calendar events + training + study/work block + meals (respect IF window if user has one).

Format:
```
| Time  | Activity |
|-------|----------|
| 13:00 | 🍽️ Meal |
| ...   | ...      |
```

**Rules:**
- DO NOT suggest events that have already passed (check screenshot time)
- If time is e.g. 10:43, events before 10:43 are skipped or marked "already done"
- Training should be at a sensible time (not immediately after eating, ideally >90min after)
- If a workout entry already exists in calendar → use it, don't replace it

---

## Output Format
1. **📊 Metrics** — brief comment (3–5 lines)
2. **🏋️ Training today** — which day, what to do, whether it fits recovery
3. **📚 Study/work focus** — what and why
4. **📅 Rest of day schedule** — the timeline

Keep total output compact — mobile screen. No more than 2 screenfuls.
