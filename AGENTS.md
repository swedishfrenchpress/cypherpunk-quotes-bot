# Cypherpunk Quotes Bot

A bot that posts quotes to Nostr, plus a web dashboard for browsing them. The bot is `bot/index.ts`. The dashboard in `src/` started from the MKStack template, so much of `src/` is template code the bot does not use.

## Quotes

- Quotes live in `src/data/quotes.json`, which the bot and the dashboard share.
- Check every new or edited quote word for word against its primary source (the original document, an official transcript, the author's own site, or a faithful archive such as nakamotoinstitute.org). Quote sites and memory are not enough: earlier audits removed many quotes that turned out to be fabricated or misattributed.
- If no primary source can be reached, leave the quote out and say so.
- Give each quote a unique `id` in the form `author-slug-001`. Do not reuse the id of a removed quote.

## Posting

- Running `npx tsx bot/index.ts` with `NOSTR_PRIVATE_KEY` set publishes a real post to public relays. Do not run it as a test. The workflow's `dry_run` input skips posting.
- `.github/workflows/post-quote.yml` is the source of truth for the schedule (every 8 hours). The README still says every 4.
- The workflow commits `bot-state.json` after each post. That remembers recent quotes and stops GitHub from disabling the schedule for inactivity, so keep the file tracked and the commit step in place. Pull before pushing, because the bot commits to the branch too.
- The relay list is defined twice, in `bot/index.ts` and `src/lib/botService.ts`. Change both together.

## Checks

- `npm test` runs the type check, ESLint, Vitest and a production build. Run it after code changes, because the GitHub test workflow only runs by hand.
- Wrap component tests in `TestApp` from `src/test/TestApp`, which supplies the providers they need.

## Reference

- Nostr hooks, relays, event kinds, tags, login, uploads or encryption: `docs/NOSTR_GUIDE.md`
- Comments: `docs/NOSTR_COMMENTS.md`
- Infinite scroll: `docs/NOSTR_INFINITE_SCROLL.md`
- Direct messages: `docs/NOSTR_DIRECT_MESSAGES.md`
- AI chat: `docs/AI_CHAT.md`
