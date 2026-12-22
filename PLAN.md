# Quiz Lock: Plan

Status: ✅ done · 🟡 partly done · ⬜ not started · ⏸️ later · ❌ removed

| | Feature | Status |
|---|---|---|
| A | Background kill fix | ✅ |
| B | Uninstall protection (Parent mode only) | 🟡 |
| C | Release basics | ⬜ |
| D | Walk-to-Unlock | ❌ (code still in app, to be removed) |
| E | Exam Countdown | ✅ |
| F | Fake crash / kids screen | ❌ |
| G | Make your own questions (by hand) | ✅ |
| G-AI | Photo/PDF and YouTube video to questions with AI | ⏸️ after the app is final |
| H | Ads | ⬜ |
| I | Kids Lock | ✅ |
| J | Previous year papers (PYQ) for all exams | ⬜ |

---

## A. Background kill fix ✅
For Redmi, Realme, Vivo, Oppo and others that kill background apps.
1. Steps to lock the app in recent apps
2. Opens Xiaomi "No restrictions" and Realme/Oppo "Allow background activity" screens
3. Watchdog that restarts the lock service after a kill
4. Battery optimization is a required permission
5. Autostart is confirmed by the user, not a fake ✅
6. Home screen shows whether the lock is really running

## B. Uninstall protection 🟡
- Student mode: the student can uninstall the app any time.
- Parent mode: the app can't be removed without the PIN.
- Sideloaded APKs leave out the accessibility service, because Play Protect in India blocks
  sideloaded apps that have one. It comes back in the Play Store build
  (`flutter build appbundle --android-project-arg withGuard=true`).
- Still to do: in-app Accessibility disclosure screen (required by Google Play).

## C. Release basics ⬜
- Permanent upload signing key (kept by the owner, never committed: this repo is public)
- Privacy Policy and Terms page
- Real payments (Google Play Billing), remove the "Testing: Premium ON" switch
- Set the GitHub default branch back to `main`
- ✅ Catch a locked app instantly (accessibility events)

## D. Walk-to-Unlock ❌
Removed from the plan: a free way to skip would cut ad income.
The code is still in the app and has to be taken out.

## E. Exam Countdown ✅
- Shown above the quiz: "NEET: only X days left!" and "Today you've spent Y on locked apps"
- The user enters the exam name and date

## F. Fake crash / kids screen ❌
Removed from the plan.

## G. Make your own questions ✍️ (paid feature)
- ✅ By hand: 25 free, unlimited with paid. New questions come first for 3 days.
- ⏸️ AI from photo/PDF, after the app is final:
  - 1 free trial: 20 questions made, 10 unlocked
  - Paid: 30 scans a month. Photo = 15 questions, PDF = 2 per page (max 30, up to 20 pages)
  - Two modes: make questions from text, or pull out printed questions
  - No answer key: "AI answer" tag and no penalty
  - Blurry or non-study photos don't use up a scan
  - "This question is wrong" button
  - Gemini Flash-Lite on the paid tier, key kept on a server (never in the app)
  - Before building: test cost and quality on 10 real pages, then set the price
- ⏸️ YouTube video link, same AI server (Gemini takes the link directly, no download):
  - 🎓 Explain video: short notes, key points and formulas, each with a timestamp
    ("12:30: Newton's third law") that opens the video at that point. Hindi/Hinglish too.
  - 📝 Make quiz from video: 10-20 MCQs from the lecture, shown first on locked apps for 3 days,
    each tagged "▶️ Video 12:30" so a wrong answer leads back to that part.
  - Every 30 minutes of video = 1 scan; max 1-2 hours per video. Rough cost ₹2-8 per hour.
  - Public videos only (not private, unlisted or paid courses).
  - Paid feature with 1 free trial, like photo/PDF.
  - Pitch: "Watch the lecture, take the quiz, unlock your phone."

## H. Ads ⬜
- Watch an ad to skip the quiz, as many times as the user wants. One skip opens the app for 15 minutes.
- No ad skip in Parent mode or Kids Lock.
- Paid users see no ads (they can only unlock with the quiz).
- Banner only on the app's own screens (Home, Settings, My questions).
- No banner on the quiz overlay for now: ads over other apps or on the lock screen break
  Google Play and AdMob rules. Maybe later, if the quiz becomes our own full-screen activity.

## I. Kids Lock ✅ (paid)
- When a child opens a game on the parent's phone it gets locked; PIN or fingerprint opens it
  for 15/30/60 minutes
- "Kids Lock" button in Quick Settings

## J. Previous year papers (PYQ) ⬜
- All exams shown in the app from day one; the user picks their exam.
- Three levels: Exam → Subject → Chapter. The user ticks subjects (and optionally chapters).
- Tag on each question, e.g. "📄 NEET 2023 · Biology · Genetics".
- Question packs live on a server and download per exam, so new exams and years need no app update.
- Exams without PYQ yet show "coming soon" and use general questions or the user's own.
- Weak topics: "40% wrong in Physics", more questions from weak topics (maybe paid).
- Free vs paid: last year's paper free, all years paid.
- Check every answer against the official answer key. Text questions first, diagrams later.
- Shared subjects: SSC, Railways and Banking share Reasoning, Maths, GK and English;
  UPSC and MPSC share most of GS. Build those banks once and reuse them.
- Under 18: ask age once at start; under-18 users get non-personalized ads only
  (India's DPDP law, fully in force around May 2027).

Order:

| Phase | Exams |
|---|---|
| 1 | UPSC Prelims + NEET |
| 2 | SSC + Railways |
| 3 | MPSC + Banking |
| 4 | JEE (needs a way to show maths formulas) + CBSE |

Subjects:

| Exam | Subjects |
|---|---|
| UPSC Prelims | GS: History, Geography, Polity, Economy, Environment, Science & Tech, Art & Culture, Current Affairs; CSAT |
| NEET | Physics, Chemistry, Biology (Botany + Zoology) |
| JEE Main | Physics, Chemistry, Maths |
| SSC | Reasoning, General Awareness, Maths, English |
| Railways | Maths, Reasoning, General Awareness, General Science |
| Banking | Reasoning, Maths, English, General Awareness |
| MPSC | Like UPSC, plus Maharashtra History, Geography and Economy |
| CBSE | Subjects of each class |

## Going live (Google Play)
- Owner: Play Console account ($25 once, ID check), payments profile, 12+ testers for 14 days
  of closed testing, Firebase project, Gemini paid key (for G-AI), talk to a CA about tax.
- Play Console forms: data safety, content rating, target audience, Accessibility and
  foreground service declarations with videos, reviewer instructions, store listing.
