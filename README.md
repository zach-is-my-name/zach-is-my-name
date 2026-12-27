### Building [Charli](https://charli.chat)

I build **[Charli](https://charli.chat)**, a voice-based language teacher for people who already speak some Spanish, French, Italian, Portuguese, German, English, or Mandarin and want to reach real fluency.

I spent years visiting Mexico and talking with native Spanish speakers, and still learned very little Spanish—for a simple reason: polite people don't correct your mistakes. You can be understood every day and keep the exact same errors for years. Charli is built around the moment someone finally *does* correct you, explains the pattern in your own language, and lets you carry it straight back into conversation.

*(Charli's codebase is private; [charli.chat](https://charli.chat) and [how Charli teaches](https://charli.chat/how-charli-teaches/) are the public window into the live product on Web, iOS, and Android.)*

---

### Where this is going

Charli didn't start as an AI product.

My original thesis—and still my end-goal—is economic: **channel capital from the Global North to the Global South by having native speakers in the Global South teach learners in the Global North**, directly, without a platform taking a 30% cut.

I built the peer-to-peer stack first (rooms, session timing, direct cross-border settlement). Then I hit a mundane engineering snag: to test the conversation pipeline I needed two-sided diarized transcripts, so I built an AI teacher as a test harness (`robo-test-mode`) to play the other side of the call.

It turned out to be a better first product than the marketplace:

1. **It solves the cold-start problem.** Two-sided marketplaces die waiting for demand. An AI teacher gives learners something genuinely useful on day one and builds the learner base that human teachers need.
2. **It separates mechanics from nuance.** Once the AI handles structural grammar and core error patterns, human teachers aren't stuck drilling conjugations—they can focus on style, register, culture, and lived local speech.

So I shipped the AI teacher as V1, preserved the P2P architecture, and am building toward bringing human teachers back into the loop once the learner side is ready.

---

### Under the hood (for engineers)

Charli runs on **Cloudflare Workers + Durable Objects**, **Supabase**, and **React / React Native** across Web, iOS, and Android. A few of the harder problems I work on:

- **Verbatim speech recognition:** Standard ASR silently "fixes" learner errors into what you *meant* to say—which destroys the teaching signal. Charli preserves what you actually said so corrections match your real speech.
- **Named error taxonomy:** Mistakes are classified across four dimensions (morphology, tense, vocabulary, grammar) into language-specific error classes, explained in 12 native languages, and practiced quietly inside ordinary conversation rather than drills.
- **Real dialects and places:** 7 languages, 50 dialects, and 75 improvised scenarios set in real places—because Mexican Spanish, Colombian Spanish, and Rioplatense are not the same thing.

---

### Outside Charli

Drawn to Mexico, open civic tools, urban data, and software that moves value across borders cleanly.

- **Try Charli:** [charli.chat](https://charli.chat) · [iOS](https://apps.apple.com/app/id6803979383) · [Android](https://play.google.com/store/apps/details?id=chat.charli.mobile)
