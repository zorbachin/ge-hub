# Newsletter Issue 02: review and send (for Etan)

**Preview:** https://zorbachin.github.io/ge-hub/newsletter/issue-02.html (opens once GitHub Pages is on, see step 1)

What's in this issue: a Chanukah and year's-end opener with the reply ask teased at the top, then Growth Element Wrapped 2026 (52 days), your swipe vote, the team growing, the tip of the week, and the booking button.

## 1. Turn on GitHub Pages (one time)
Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.** Wait about a minute. These pages should then load:
- Newsletter preview: https://zorbachin.github.io/ge-hub/newsletter/issue-02.html
- Vote page: https://zorbachin.github.io/ge-hub/vote/?issue=2026-12&choice=tech-tips
- Wrapped: https://zorbachin.github.io/ge-hub/wrapped/

## 2. Review
- Open the preview on desktop and on your phone.
- Tap each of the four vote buttons (Tutorials, Tech tips, Tech news, Inspiring). Each one opens the vote page with that topic already marked "more".
- Check that the Wrapped link opens the carousel.
- Copy changes go in `newsletter/issues/2026-12-10-issue-02.json`. Ask Claude to rebuild, or run `python3 scripts/build.py` from the ge-newsletter folder.

## 3. Votes
Votes save to Supabase, project **ge-command**, table **`newsletter_votes`** (columns: issue, choice, tutorials, tech_tips, tech_news, inspiring, favourite, more_list, note). To see them, open Supabase → Table editor → `newsletter_votes`, or run:
```sql
select choice, count(*) from newsletter_votes where issue = '2026-12' group by choice order by 2 desc;
```
The table needs to be approved and created first (Zorba is handling that in the deploy thread). Until then, the vote page opens but votes don't save.

## 4. Send (Resend)
From the `ge-newsletter` folder, with `.env` filled in (`NL_ASSET_BASE=https://zorbachin.github.io/ge-hub/newsletter/assets/`):
1. `python3 scripts/send.py test issues/2026-12-10-issue-02.json`: sends a proof to both of you.
2. Both founders say go on this exact proof.
3. `python3 scripts/send.py draft issues/2026-12-10-issue-02.json`: creates the broadcast and prints its id.
4. `python3 scripts/send.py send <id> --confirm`, or add `--at "2026-12-11T09:00:00+02:00"` to schedule it.

Settings agreed on Dec 10: click tracking off, list of about 300, send tonight or before Shabbat on Friday.
