# December · Coming Home to Myself

A single-file self-love tracker: month-by-month goals (December 2026 is the trial run; each new month can copy the previous month's goals) with a month-in-review page, (tick days, running totals, or book tracking with pages and a finish date), daily mood and note, a daily quote, a 2027 goals tab, a day-wise journal (multiple timestamped entries per day, with edit, delete and search), and a Wisdom tab with two parts. **Read**: the full Hanuman Chalisa and 44 key Bhagavad Gita verses grouped by theme (Devanagari, transliteration, English and Hindi meanings in `scriptures.js`), verse of the day, bookmarks, continue-where-you-left-off, read-aloud with the device's own voices (Hindi for the original, English or Hindi for the meaning), and "Explain with an example" from Claude. **Guide me**: describe how you feel and Claude offers verses from the Bhagavad Gita and/or Hanuman Chalisa with meaning, how they apply, a story, a small practice and an affirmation (uses the artifact `sample` capability; works only inside Claude).

## Run it
Open `index.html` in a browser, with `scriptures.js` next to it. No build step, no dependencies (fonts load from Google Fonts if online).

## Storage
- **Outside Claude:** saves to the browser's `localStorage` (key `selflove-dec-v2`) on that device only. The footer shows "Offline · saved on this device only".
- **Inside a Claude artifact (Pro and above):** the page calls `claude.use("db")` and syncs to the signed-in user's private store: one doc per month under `tracker/months/<YYYY-MM>` (the old `state` doc, December before months existed, is migrated into `2026-12` and left in place as a backup), doc `y27` (2027 tab), and one doc per day under `journal/days/<YYYY-MM-DD>` (journal), one doc per guidance under `guide/sessions/<id>`, reading prefs in `reading` ({bm, last, lang}) and saved verse explanations under `reading/explain/<verseId>`. Local fallbacks: `localStorage` keys `selflove-journal-v1`, `selflove-guide-v1`, `selflove-read-v1` and `selflove-explain-v1`. See `initSync()`, `save()` and `push()`.
- **Themes:** the ✦ button by the title picks Original, Temple dawn, Lotus, Moonlight or Diya night. The choice is kept per device in `localStorage` key `selflove-theme`.
- To sync elsewhere, replace the `remote`/`remoteY` `.get()` / `.set()` calls in `initSync()`/`push()` with your own backend (e.g. Supabase, Firebase).

## Data shape
```
tracker/months/<YYYY-MM>: { month, goals:[{id,e,n,k:"days"|"total"|"book",t,u}], done:{goalId:{day:value}},
         fin:{goalId:{day:1}}, mood:{day:1-5}, note:{day:text}, rev:{proud,learned,carry}, upd }
y27:   { theme, vision, items:[{id,t,c,q,s:0|1|2,note}], upd }
journal/days/<YYYY-MM-DD>: { date, entries:[{id, at(ms), text, ed?}], upd }
guide/sessions/<id>: { id, at, feeling, src, r:{acknowledge, teachings:[{source,ref,original,meaning,forYou}], story, practice, affirmation, care}, savedJ? }
```
Conflict rule: per document, the copy with the newer `upd` timestamp wins.

## Ideas to build next
Link 2027 goals to monthly habits, weekly review prompts, export/import JSON backup, reminders.
