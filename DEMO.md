# CareerOS demo: from confusion to a clear next step

Open the application in Preview. On a first visit, the peaceful Bhagavad Gita introduction appears with the supplied Sanskrit verse and Telugu/English meanings. Choose **Enter experience**, or skip immediately. Replay it later in **Profile & Settings**.

## A four-minute walkthrough

**The problem, 20 seconds.** Students often have tutorials, advice, and applications scattered across tools but still cannot answer, “What should I do next?” CareerOS connects those steps in one intentional workspace.

**Discover, 60 seconds.** Open Career Discovery and answer the nine Career DNA questions. Answers persist as you go. Results explain which stated preferences align with each path. Compare two paths, read prerequisites and progression, then choose a direction. These rule-based recommendations are guidance—not a scientifically validated personality test or prediction.

**Learn, 45 seconds.** Open My Learning. The chosen career has a six-milestone roadmap with resources and practice. Expand a milestone, follow its resource, and mark it complete only if you actually did the work. Open the Career Gap Analyzer to see self-reported skills, learning signals, missing foundations, and linked project evidence separately. No arbitrary hiring-readiness score is used.

**Build, 45 seconds.** Open Project Lab, create a bounded project, add technologies and milestones, save notes, and attach a real repository URL if available. Milestone completion is self-reported. A repository link is evidence supplied by the student, not externally verified code quality. Return Home to see the Intelligent Next Step respond to the available data.

**Get guidance, 40 seconds.** Sign in to use the protected AI mentor. Enable profile context only if you consent to sharing a compact profile/progress summary with the AI provider. Send a question. Responses come from the configured GPT-6 Luna provider; there are no prerecorded or fabricated replies. Conversation history, Markdown, copying, regeneration, and clearing are supported. Browser speech recognition/playback are capability-dependent and user-triggered.

**Show progress, 30 seconds.** Edit the portfolio and open its live preview. Create or paste resume text, then use the browser’s print dialog to save PDF. Resume review and job-description comparison open a draft prompt in the real mentor; the student reviews and sends it. Interview Studio saves one text answer at a time and forwards selected answers for real mentor feedback. Analytics show actual workspace counts with explained denominators.

## Reproducible sample mode

In Profile & Settings, first export any workspace you want to preserve. **Load sample demonstration** replaces the current workspace only after a confirmation. A persistent banner identifies every sample student detail and progress item. It does not invent projects, job openings, achievements, or AI conversations. The sample contains Alex’s selected full-stack goal and two clearly fictional completed learning milestones, so Home recommends starting a practical project. Delete workspace data to return to an empty workspace.

## Storage and privacy

Guest progress is saved only in the current browser. Signed-in users have private, owner-scoped database workspaces. Guest and account data are deliberately separate; signing in does not silently import guest data. Account registration/recovery uses the configured Manus OAuth provider. Workspace export downloads private JSON. Confirmed workspace deletion removes CareerOS data, not the separate Manus account. Unsynced browser edits are recovered with an explicit browser/account-copy choice. Multi-device simultaneous editing currently uses last-write-wins whole-document synchronization; export valuable work before merging sessions.

## What is not claimed

The opportunity hub contains maintained source directories and a manual application tracker—not a live verified job feed. Public portfolio hosting, uploaded-PDF extraction, proactive push/email notifications, adaptive AI assessment, and a distributed multi-replica rate limiter are not configured in this MVP. Voice depends on browser support and microphone permissions and has not been tested on the user’s device. Print/PDF uses a real browser print window, which may require allowing pop-ups.

## Evidence from this build

TypeScript checking and a production build passed. The automated suite covers domain rules, owner scoping, input validation, context behavior, provider failures, session behavior, and rate limiting. The managed database migration was applied additively and its table confirmed. A profile/progress JSON round-trip succeeded in a rolled-back database transaction, leaving no fixture user behind. One small live AI smoke call succeeded. HTTP checks confirmed application health, all declared page paths, a valid JSON route manifest, logged-out state, and rejection of unauthenticated workspace access. No browser-driven end-to-end, microphone, print-dialog, or OAuth-login interaction test was performed; these remain manual checks in Preview.
