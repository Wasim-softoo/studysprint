# Reflection

**1. Which /grill-me recommendation did you disagree with, and why?**
It recommended re-showing missed cards at the end of the same session; I said no, because the Leitner rule already sends a missed card to box 1 so it comes up first next time. Re-queueing would make sessions possibly endless and add a second ordering rule to build and test.

**2. What did you cut from scope, and why?**
Login, editing or deleting decks and cards, import/export, and statistics. For a 2-hour build, a small app that is tested, committed and live beats a bigger one that isn't.

**3. Name one bug or mistake that a test or git diff caught (or would have caught).**
The live page crashed to "This page couldn't load" whenever the database failed; I reproduced it with Playwright, then wrote tests for a function that turns database errors into fix-it hints. The hint showed the real cause: Supabase hadn't granted table access to the server's key.

**4. What's the difference between your CLAUDE.md rules and a skill like tdd?**
CLAUDE.md holds this project's standing rules (stack, commands, secrets, validation limits) and loads every session. A skill like tdd is a reusable recipe for one kind of job that works in any project and is used only when the job fits.

**5. Why must .env.local never be committed, and where do the keys live in production?**
It holds the Supabase secret key, which bypasses row level security, so anyone who finds it in a public repo can read or wipe all the data. In production the keys live in Vercel's Environment Variables, read only by server code through process.env.