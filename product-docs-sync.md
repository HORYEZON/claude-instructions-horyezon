# Product docs sync to horyezon.dev

horyezon.dev offers each product's `Docs/User_Training.md` as a download on its case study (PDF with the horyezon.dev watermark, or .md), and both that and `Docs/Progress_Timeline.md` in its Admin → Docs. They come from copies in horyezon.dev's `content/docs/`. Whenever a task in a product repo (kalamari.arts, scriptovernovel.music, kstudio, questboard) changes either doc and is pushed, refresh those copies as the delivery workflow's last step:

1. In `../horyezon.dev`, check the branch (`git -C ../horyezon.dev status`).
   - **On `main`:** go on.
   - **On another branch:** a horyezon.dev session is mid-task there. Don't switch its branch or commit into it. Skip the sync, and say so in your report: that session's ship (and every later one) runs it.
2. Run `yarn docs:sync` there. It reads each product's **pushed** docs (`origin/main`), never a working copy, and writes only `content/docs/`.
   - **"Nothing was synced" with a secret:** remove the secret from the product's doc, rotate it, push, then sync again. Never weaken the check, and never print the value.
   - **"DOCS_SECRET isn't in .env":** stop and tell the owner. Don't make a new secret unless they say so: Vercel would no longer open the sealed timelines.
   - **"Everything was already up to date":** you're done; there's nothing to commit.
3. Run horyezon.dev's pre-push checks (its `CLAUDE.md` says how). The build draws every User Training PDF, so a doc that breaks the PDF fails here, not on Vercel.
4. Commit **only** `content/docs/`, staged by explicit path, with a message like `docs: sync kalamari.arts v7.22`. Then `git pull --rebase` and push horyezon.dev's `main`. It's data, not a horyezon.dev release: no version, no Progress Timeline entry, no Ship log draft.

**Why:** the owner, 12/12/26: "eveytime na may new featured or bug fixes si claude code dynamically niya inupdate itong file so dapat sync din ito sa loob ng each projects codebase at sa horyezon.dev." The products keep their own docs; horyezon.dev keeps copies so visitors and the admin can download them.

**How to apply:**

- horyezon.dev's repo is **public**. The sync leaves out emails and phone numbers. It seals the Progress Timelines (admin-only, D36) with `DOCS_SECRET` from horyezon.dev's `.env`, so GitHub only ever gets `Progress_Timeline.md.sealed`. Never commit a plain `content/docs/*/Progress_Timeline.md`; `.gitignore` blocks it, so don't force it.
- A product that gains a doc, or a new product with docs: add it to horyezon.dev's `lib/docs/sources.ts` (in a horyezon.dev task), then sync.
- `yarn docs:sync --check` (needs no secret) says whether any copy is behind. horyezon.dev runs it before each of its own ships, and catches up when it is.
