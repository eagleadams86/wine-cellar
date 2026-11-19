# Wine Cellar

The wine you own, what it is worth, and **when to drink each bottle**.

**Live: https://eagleadams86.github.io/wine-cellar/**

A single-file web app in the eagleadams86 family — no build step, no account needed, works
offline. Your cellar lives in your browser; sign in with Google only if you want the same
cellar on your other devices.

## What It Does

- **Cellar tab** — tiles for bottles, value, and how many bottles are *past their window*,
  *drink soon*, *ready* and *holding*; the full cellar table, which opens in drinking order (past
  window first, then the windows that close soonest — so it doubles as the list of what to open
  next), sortable, filterable, with Copy and CSV. Cellar, Opened and Pairings read the same way: dashboard
  tiles first, then the tables that group it (which filter the list), then the list you work in.
  History is one list.
- **Cellar Makeup** (above the Cellar list) — what your cellar is made of right now: every wine with
  bottles left, grouped by **grape**, **region**, **sub-region**, **type**, **Drink By** (the year
  the window closes, soonest first — when bottles start running out of time) and **Where It Is**
  (the place you keep them) — and by Look Up's style profile (**Sweetness**, **Body**, **Acidity**,
  **Tannin**, **Style**, **Notes**) — with how many
  wines and bottles, each one's **share** of the cellar, and how many of those bottles are
  **ready** to open this year (Ready, Drink Soon or Past Window). Most bottles first; every heading
  sorts. A name counts as written, ignoring only capitals and extra spaces — a Tempranillo blend
  has its own row, apart from Tempranillo. Find never changes it; the status tiles narrow it (see below).
- **The grouping tables are filters too.** Press a row in Cellar Makeup — Napa Valley, say — and
  the Cellar list shows only those wines, while the other tables recount to them (Grape now
  lists Napa's grapes, with Napa's bottles and shares). Press a row in another table to narrow
  further (wines in both). The other rows of the table you picked from fade but stay — press one to
  add it (either one). A row with
  none of the picked wines stays in its table at 0, dimmed and locked, so the page never jumps. A picked row is marked with a ✓; press it again,
  or **Clear** on the card or in the list, to let it go. Pressing a status tile (or ticking the Status box) narrows the tables the same way — on
  the Opened and Pairings tabs, their tiles do too — while the tiles themselves always count everything. **What You Like** (Opened tab) and
  **What Pairs Well** (Pairings tab) work the same way on their lists.
- **The status tiles are filters.** Press **Past Window**, **Drink Soon**, **Ready** or
  **Holding** to show just those wines in the Cellar list, and again to take it off; several can
  be on at once, each marked with a ✓. The **Status** box in the Cellar is the same filter as a
  list of tick boxes in priority order — Past Window, Drink Soon, Ready, Hold, No Window — and
  **Clear** lets them all go. The page stays where it is when you press a tile.
- **Load Sample Data** fills the cellar with invented wines to try the app on — with opened bottles and a
  spread of rated pairings, so What Pairs Well has something to show — and adds to anything
  already there rather than replacing it. The button goes away once a wine or bottle of your own is in
  the cellar.
- **Paid per bottle** in the wine window records what one bottle actually cost (to the cent).
  Once any wine has one, the Cellar table grows a **Paid** column that says, under each price,
  whether you paid **under value**, **in range** or **over value** against the Value Each range —
  in words, never colour. It goes into the CSV, a pasted
  list can carry a **Paid** (or Price Paid / Cost) column, and a share link carries it only if you
  tick **What you paid** in the Share window.
- **Enter saves** the wine window, Opened a Bottle, a pairing's window, Paste a List and Check Wines — anywhere
  but a text area (Notes, the pasted list), where Enter is a new line. On a focused button, Enter
  presses that button.
- **Date added** in the wine window starts on today for a new wine and can be changed to the
  day the bottles really arrived (never later than today). Pasted wines are added today. The
  date is optional for any wine — leave it blank, or tick **Just the year** and give only the year.
- **Came from** is your own words — a wine club, a shop, a gift — and the box offers back the
  ones you have used before. (It used to be three fixed choices; those became words.)
- **Point at a row to see the rest of the wine** — the bubble (Money Map's row tip) lists every
  field its window has that the table has no column for: type, the style profile, where it came
  from, when it was added and whether a label photo is kept. Then the wine's notes, if it has any;
  a small dot after the name still says it has notes. The Opened and Pairings lists do the same —
  an opened bottle's window and style profile, a pairing's four meal labels. On a phone, tap the
  row to see it all in its window.
- **Opened tab** — every bottle you have opened, with the date, the wine's region, grape and what
  you paid (copied when you press Opened One, so the log reads the same after the wine is edited
  or deleted; Paid shows once any bottle has one), your 1–5 rating (in half points — a 4.5 is a 4.5) and a note. **Held Up** says how the bottle had
  aged — Great, Fine, Faded or Gone, coloured like Timing — kept apart from the rating, so the rating can judge the glass the
  way you would at its peak and an old bottle isn't graded on a curve; the column shows once any
  bottle has one. Pairing ratings take half points too. **Find** narrows
  the list by any of those words, like the Cellar's.
  Press a line to change **anything** on it — the wine's name, vintage, region, grape, price,
  drinking window, where, date, rating, Held Up and note. That changes the line only, never the wine in
  the Cellar, and the bottle count is left alone.
  Each line also says its **Timing** and **Age** (see below), and **Where** it was opened once any
  line has a place.
  Point at a line for what the list doesn't show — its drinking window, a hidden Paid or Where,
  and whether it came from your Cellar or was logged elsewhere.
- **History tab** — what happened to every wine, newest first: added, added from a list, changed
  by hand, looked up by Claude (what you **took** and what you **left**, with Claude's confidence
  and websites), opened, put back and undone — and every **pairing** too: planned, had, changed
  by hand (status, day, rating, note) and undone, named by its meal, opening its pairing when
  pressed; each pairing's window shows its own History. Each line says what changed from what to what;
  Claude's explanation of a drinking window is kept only when you took that window. **Find**
  searches the wine, the fields and the values (accents folded, so "vocal" finds Vöcal); **What**
  narrows to a kind — Added, Changed by Hand, Claude, Claude's Offers Left, Opened or Put Back,
  Pairings, Undone — and **Field** to entries touching, say, Window. Every heading sorts, Copy and CSV
  export it, and pressing a line opens its wine. The same list is under **History** at the foot
  of each wine's window. Each wine keeps its **last 20 entries** — the whole cellar syncs as one
  document capped at 1 MB, so History is kept small and never holds the text of your notes. An
  Undo never erases History: it adds an "Undone" entry saying what it put back. A deleted wine's
  History goes with it. **Opened bottles keep their own History too** — a change made in a bottle's
  window (rating, note, the day it was opened, where, the wine's details, the photo) is listed under
  the bottle's label and opening date, pressing it opens that bottle, and the same list sits at the
  foot of the bottle's window. A bottle logged by hand starts with an "Opened one" entry; one taken
  from the Cellar is already recorded on its wine. Removing a bottle removes its History with it.
- **Log Bottle** — for a bottle opened at dinner, a winery or a tasting: type the wine, press
  **Look Up with Claude** to fill its region, grape and drinking window, and save. It goes straight
  onto the Opened tab and its dashboard without ever being in the Cellar.
- **Opened at the Right Time** — tiles at the top of the Opened tab count the bottles **Opened**, and how many were
  **Early** (before the window opened), **In Window** and **Late** (after it closed), set against
  the window the wine had on the day it was opened, plus the **Average Age** from vintage to
  opening. Press Early, In Window or Late to narrow the list to them, or tick them — and No
  Window — in the list's **Timing** box beside Find; Clear takes them off.
- **Table pills.** Cellar Makeup, What You Like and What Pairs Well each start with a row of
  pills, one per table: press one to show its table, press it again to hide it (a pressed pill
  has a ✓). Hiding a table lets go of any row you'd pressed in it. Your choice is remembered on
  this device. Cellar Makeup starts with everything but four of the style tables (Body and Notes
  shown), What You Like with Grape, Region, Sub-region, Style and Notes, What Pairs Well with Food
  and Grape. The tables pack into columns, so a short one fills the space under another.
- **What You Like** — your opened bottles grouped by grape, by region and by their wine's style
  profile (pick the tables with the pills) —
  so a few months in it can say you rate earthy, high-acid wines above jammy, full-bodied ones —
  with how many you
  opened, how many you rated and the average stars of those, best-rated first. Press a heading to
  sort; press a row to narrow Bottles Opened to it (see Cellar Makeup above). Find never changes
  either card, and both hide until a bottle is opened. Names count as written, capitals and
  extra spaces aside.
- **Consistent names from Look Up** — Claude writes a region as "Area, State or Country", and a
  grape as the single grape when it is 75% or more of a wine labelled by grape, a classic blend's
  name (**Bordeaux blend**, **Rhône blend**, **Port blend**, **Champagne blend**) — a red Bordeaux
  is a Bordeaux blend, not a "Merlot blend" — or else the lead grape and "blend", and is sent the names already in your cellar so it
  reuses your spelling. A finer sub-district goes in the wine's **Sub-region** (e.g. Stags Leap
  District), shown after the region in both lists, copied onto opened bottles, and counted in What
  You Like's own Sub-region table. Run **Check
  Wines** to bring older wines into line — it only changes what you tick.
- **Folding cards** — every card on every tab (At a Glance, Cellar Makeup, Cellar; Opened at the
  Right Time, What You Like, Bottles Opened; Pairings at a Glance, What Pairs Well, Pairings;
  History) folds up to its heading
  (press the heading band, as in Money Map). Which ones you folded is remembered on this device.
- **When a list doesn't fit as a table** — on a phone, or a half-screen window — it turns into
  a stack of cards, one to a line so it still reads in its sort order: the wine and its status
  pill on top, the labelled fields below in columns, so on the Cellar, Opened, Pairings and History lists
  every field sits in the same place on every card as you scroll (2–6 columns depending on the
  list's width; region takes two, a note the whole line; on a phone the pill sits under the name). It switches whenever the table could not give each
  text column about two words a line, so it never scrolls sideways or squeezes into tall rows.
  This covers all four tab lists and the paste preview. The column headings
  become a row of **Sort by** buttons. It is layout only: Copy and CSV still export the full table.
- **Type starts as Not set** — a new wine has no type until you pick one or Look Up finds
  it, so a white saved in a hurry isn't recorded as red.
- **Editing saves as you go** — change a box in a saved wine, opened bottle or pairing and it is
  saved as you leave the box; the window closes on **Done** (or Escape, or a tap outside, which
  save too). **Undo** (↩ in the header) is the way back, and takes the whole window back as one
  step; its **History** gets one entry for the window. Boxes that disagree — a high value under
  the low one, a window that ends before it starts, an emptied name — aren't saved, and the
  window says "Not saved yet" until they agree. **Adding** a wine, logging a bottle, Opened One
  and adding a pairing still ask: Cancel or Save, because "never mind" is the one thing saving as
  you go can't say.
- **Closing a wine's window keeps your place** — Done, Save, Cancel, Opened One or a tap outside
  leaves the cellar where it was, so you can work down a long list on a phone. Every window
  opens at its top.
- **Opened One** and **Delete Wine** are in the wine's own window (press its row) — Delete
  folded away under **Delete This Wine**, so it is never one slip from Save: Opened One
  takes a bottle off the count and writes a line in that log, saving first whatever you had
  changed in the window. Press a line on the Opened tab to change its date,
  rating or note, or to **Remove This Bottle** (folded away at the bottom of the window) — which puts the bottle back on the count, so a
  mistaken press is easy to undo. A pairing had with that bottle goes back to planned.
- **＋ Add Wine and ✦ Check Wines sit at the top of the Cellar**, above Find, so
  adding a wine never means scrolling past the whole cellar. Once the list is taller than the
  window, the same buttons turn up under it as well. **＋ Log Bottle** does the same on the Opened tab.
- **Paste a List** — the **paste a list** link in the Add Wine window — reads the table Claude writes
  when you ask it to look wines up — see below.
- **✦ Check Wines** looks up the wines you pick with Claude in one go — see below.
- **✦ Pair Meal** (on the **Pairings** tab) — type or paste what you're eating and Claude picks up to three bottles from
  your cellar for it; plan one for later or open it, and rate the pairing on the **Pairings** tab —
  see below.
- **Pair With a Meal** (in an opened bottle's window) — note what you ate with a bottle you've
  already opened, and **✦ Ask Claude** writes a short note on how the two went together — see below.
- **↩ Undo** (⌘Z / Ctrl+Z) walks back through this sitting's changes, one Save at a time —
  Money Map's undo, ported. Up to twenty steps; an edit, an Opened One, a pasted list, a
  restore and even Delete All Data are each one step. The button asks first, because there
  is no redo; ⌘Z goes straight back. The history lives in memory, so a reload starts it
  fresh, and it clears when another tab or another signed-in device changes the cellar —
  undoing past their work would overwrite it.
- **Accents don't matter when you search.** Every Find — the Cellar's, the Opened list's and ⌘K —
  matches "resonance" to Résonance, "coeur" to Cœur and "rebel's" to Rebel’s, in either direction.
- **📌 Pin the tabs** — the pin at the right-hand end of the tab row holds Cellar, Opened,
  Pairings and History at the top of the window while the page scrolls under them, as in Money
  Map, Flow Metrics, Sprint Predictability and League Night. Off until you turn it on, and
  remembered on this device. On a phone, where the header scrolls away, the row sticks at the very
  top instead. Tabbing back up the page never leaves a control hidden under it.
- **Find** (⌘K), **Settings** (when Drink Soon starts — this year, or one, two or three years
  before a window closes; **Show wines with no bottles left**; your Claude key), **Back Up**
  (a JSON backup and Restore; two CSVs, Wines and Opened Bottles, each the whole list whatever
  the table is showing; Delete All under **Start Again** — which keeps your settings, theme and
  Claude key), **Share** (a read-only link with the data inside it — Cellar and Opened only,
  since Pairings and History never travel in a link. You choose **which wines**: those with
  bottles left, only what is ready, or everything. Notes, where a wine is kept and where it
  came from ride only if you tick that box, what you paid only if you tick that one, and the
  opened list only if you tick the third; **Preview It** shows what the reader will see),
  four themes plus Auto — the family's chrome.
- **A blank browser opens on a welcome card** — Start Fresh, **Load Sample Data** (invented
  wines that reach every feature) or Restore a Backup.
- **A switched-off button looks switched off** — Add and Look Up in the paste window before anything is pasted, Start in Check Wines with no wine selected, Copy Link while the share window is working: dimmed, with the "not allowed" cursor, rather than looking pressable and doing nothing. It comes from `theme.css` (pack rule 20, 2026-10-23), not this page.

## Look Up with Claude

**✦ Look Up with Claude** in the wine window and the paste window asks Claude (Opus 5.5) to search
the web for a wine and come back with its value, drinking window, region, sub-region, grape and type, its
**style profile**, plus the pages it used.

- **The style profile** is the wine's typical style as critics' and the producer's tasting notes
  describe it — or, failing those, as its grape, place and vintage make likely: **Sweetness** (Dry,
  Off-dry, Medium sweet, Sweet), **Body** (Light, Medium, Full), **Acidity** and **Tannin** (Low,
  Medium, High; tannin reds only), **Style** (Fruit-forward, Balanced, Earthy and savoury) and up
  to four **Notes** from a fixed list of families: Red fruit, Black fruit, Citrus, Orchard fruit,
  Tropical fruit, Floral, Herbal or green, Spice, Oak and vanilla, Butter or cream, Earthy,
  Mineral, Leather or tobacco, Honey or nutty, Jammy or dried fruit. It is the wine's usual
  profile, not your bottle on one night — an old bottle will have moved on. It sits in a
  **Style profile** fold in the wine window (and an opened bottle's), where you can change any of
  it; an opened bottle with none takes its wine's, so profiling a wine lends it to the bottles
  you've already opened. Codes, not free text, so the grouping tables can group by them.
  **Pair Meal** sends each wine's profile, so it can match weight to weight and acid to acid.

- **A wine pasted twice is looked up once** — the rows merge on Add, so the second lookup would
  be paid for and thrown away.
- **It fills only what is empty.** Anything you typed or pasted stays. In the wine window each
  line of Claude's answer — value, window, region, sub-region, grape, type — has its own **Use this**, so you
  can take its value and keep your window; a line that already matches says "✓ in the box", and
  **Use all of Claude's answer** takes everything. Editing a saved wine, what it fills and what
  you take is saved straight away (Undo takes it back); adding one, nothing is saved until Save
  or Add. The wine's **History** records what you took and what you left. Your notes are
  never written to.
- **It is told where the bottle came from.** What's in **Came from** goes with the question
  ("Came from, in the owner's words: Wine Access"), and Claude searches that shop first — the
  shop that sold it usually still lists it, at about what you paid. Leave Came from blank to
  send nothing.
- **A non-vintage wine is dated from its bottling.** For an NV wine the **Added** date goes too,
  as "bottled no later than", and Claude counts the drinking window from bottling rather than
  from today — a tawny Port is ready the day it is bottled and does not improve after. A bottling
  date visible in the label photo wins. Enter just the year if that is all you know.
- **It says how sure it is of the bottle** — sure of the wine, probably the right wine, or could
  not find it. That badge is only about *which* bottle; how firm the value and window are is on
  their own lines ("est.", "my estimate"), so a wine nobody sells any more can still be "Sure of
  the wine". A **Label read** badge beside it means a label photo went along and Claude read it.
  When it can't find the wine it fills nothing rather than guess; its History says it was tried.
- **It remembers when.** Each wine keeps the time Claude last answered for it — from this window
  or Check Wines — saved the moment the answer arrives, even if you change nothing. The wine
  window shows it beside the button ("Checked 12 days ago"). It syncs and backs up with the wine,
  is never in a share link, and Undo leaves it alone. Renaming a wine clears it.
- **A source that names a different wine is left out.** If a page's address names a specific
  bottle (it has a vintage year in it) and shares no word with the wine looked up, it is dropped
  from the sources and the panel says so — Claude may have taken a figure from it, so check the
  value. Found on 2026-10-23: a lookup of the 2019 Albret Lastra Reserva cited a Wine Access page
  for a 2012 Bodegas Resalte de Peñafiel. A search page, a producer page or a region page stays.
- **Windows are usually Claude's estimate.** Critics' published windows are mostly behind
  paywalls, so in testing it found a named critic's window for one wine in twenty; the note says
  "estimate" when that is what it is. Values come from real listings (Wine-Searcher, merchants,
  auction results) when there are any.
- **It needs your own Claude API key** (Settings → Look Up with Claude). The key stays in that
  browser — never synced, backed up or shared — in a password field so a password manager can
  carry it. Every page on `eagleadams86.github.io` can read this browser's storage, so use a key
  made just for this app with a low monthly spend limit in the Claude Console.
- **Cost: about $0.05 a wine** with prompt caching (measured on four wines, 2026-10-25: $0.040–0.053
  and 14–17 seconds each; it was $0.137 uncached). Most of a lookup is Claude reading search results,
  and the search tool re-reads them inside one call — cached, a re-read costs 5% of the normal
  input price. The instructions every wine shares are cached too, so Check Wines and a pasted list
  reuse them. It is capped at 3 searches and low effort per wine; the paste window and Check Wines run eight lookups at a time — the cost is per wine, so more at once is only faster (40 wines take about 2 minutes, not 4½). The first starts alone and the rest three seconds later, so they reuse its cache instead of each paying to write their own. A "too many requests" answer is waited out and retried twice before that wine is marked failed. **Closing the window stops
  them** — Cancel, Escape or a click outside — so nothing keeps running (or billing) behind it.
  A key Claude rejects stops the whole paste at once and says why.

### Label Photos

**Add Label Photo** in the wine window takes a photo (the camera and library on a phone, a file
on a Mac); you can also drag a photo file onto the window or paste one (⌘V). **From the Photos
library on a Mac, in Chrome, export first:** in Photos choose File → Export → Export 1 Photo (JPEG)
to the Desktop, then drag that file in. Chrome can't take a photo straight from Photos — the
picker's Photos pane copies it out again each time it is opened, which Chrome refuses, and ⌘C or
a drag from Photos hands over the iPhone's HEIC original, which Chrome can't open. Adding the
photo from the iPhone works directly. The window says which of these happened.

- **Press the thumbnail to see it large.** The photo opens over the window, as big as that
  window allows while keeping the photo's own shape — a tall bottle fills the height, a wide
  shelf the width. Press anywhere, the ✕, or Escape to put it away; the window under it, and
  anything typed there, is untouched. The kept copy is about 800 px on its long side, so on a
  big screen it can look a little soft.
- **Look Up reads it.** The photo goes to Claude with the question, so it matches the exact
  producer, wine and vintage printed on the label instead of what was typed. A photo alone is
  enough: with the Wine and Vintage boxes empty, Look Up fills them from the label (a name you
  typed is kept), and the panel shows "The label reads …".
- **The label's name and vintage are offered, never forced.** When what you typed differs from the
  label — "Vocal" for a "Vöcal" label, say — the panel offers the name with its own
  **Use this** (Use All never renames a wine), and Check Wines offers it as a line. Check Wines
  starts it ticked only when it is the same name spelled the label's way. A front label that
  prints only the producer re-spells that word in YOUR name ("Vöcal Cabernet Wheeler Vineyard"),
  rather than cutting the name down to "Vöcal"; a label with words yours lacks is offered whole.
  "The same name" ignores accents, capitals and apostrophes; a longer or different name, or a
  different year, starts unticked. To type an
  accent yourself on a Mac, hold the letter key and pick it, or press Option-U then the letter
  for ö.
- **What it changes, and what it doesn't.** A photo makes *which bottle* surer — fewer typos,
  fewer wrong-wine pages. It does not make the value or the window surer: those still come from
  the web, and a label rarely prints a drinking window.
- **Cost: about a cent more a lookup.** The photo is shrunk to 1568 px on the device first —
  about 1,600 input tokens, roughly $0.006 on Opus 5.5 at full price (less once cached), so it adds
  about a cent to a lookup at most.
- **A small copy is kept with the wine** (800 px, up to about 200 KB) and shown in its window,
  with Replace and Remove. It lives in this browser's IndexedDB — not localStorage, which every
  app on this site shares — and, when signed in, in its own Firestore document beside the cellar
  (`winecellar/{uid}/photos/{wineId}`), fetched only when that wine is opened. The cellar itself
  holds only `photoAt`, the time it was taken, so a cellar full of photos never nears Firestore's
  1 MB-a-document limit.
- **Opened bottles keep one too.** Log Bottle and an opened line's edit window have the same
  photo row and Look Up reads it the same way; **Opened One** copies the wine's photo onto the
  line, so the Opened tab still has it after the wine is deleted.
- **Never in a share link.** In a backup unless you untick **Include label photos**, which starts ticked (the backup
  offered before Delete All always includes them).
- **Deleting waits for the next load.** Removing a photo or deleting its wine takes it away from
  the device and the cloud the next time the app opens, because Undo can bring the wine back
  until then.

### Check Wines

**✦ Check Wines** at the top of the Cellar runs the same lookup on the wines you pick — any
wine with bottles left (finished wines are skipped), eight at a time. It offers the **style
profile** like any other line: ticked when the wine has none, left alone when it has a different
one (a second reading of the same wine is not better evidence). A wine with a label photo sends its kept
copy with the question, as Look Up does, so the label settles which bottle it is (about a cent
more for each such wine; the cost shown up front doesn't count it).

- **You choose which wines.** Every wine has a box and says when it was last checked. The window
  opens with the wines **not checked in the last 90 days** selected; **Select Not Checked In**
  with its menu (30 days, 90 days, 6 months, a year) picks again, and **Select All** /
  **Select None** do what they say. Once a wine's answer arrives its box goes away until the
  check ends — the only tick boxes left in its panel are the changes to save — and the Select
  buttons skip it. A wine whose lookup failed keeps its box, still selected, to try again.
- **It says the cost first** — how many selected wines, about how many dollars and minutes — and
  looks nothing up until you press **Check N Wines** (it can't be pressed with none selected).
  **Stop Checking** keeps what has come back.
- **Then you choose, line by line.** Each wine gets a panel with one ticked line per thing Claude
  says differently, each saying **why** it starts ticked or not. The rule is better evidence wins:
  - **Ticked:** an empty box; a value from current prices (over an estimate or older prices — even
    the same numbers, which clears your "estimate" box); a
    critic's published window over an estimate; your region or grape rewritten the usual way
    when it is the same place or grape ("Stags Leap District, Napa Valley, CA" → "Napa Valley,
    California").
  - **Left unticked:** an estimate replacing real prices or a published window; one estimate
    replacing another; a window you typed yourself; a region or grape that means something else.
    A type you chose is never pre-ticked; one not set yet is filled like an empty box.
  Any line can still be ticked or unticked by hand. **Tick All** ticks every line on offer and then becomes **Untick All**. A wine
  Claude could not find offers nothing (its History says it was looked for), and one that already matches says so.
- **Save Ticked Changes** appears once something is ticked, and saves it all at once, so one **Undo** takes the whole check back. Each
  checked wine's History says what was taken and what was left — one entry per check.
- **Closing the window ends the check** — Save, Cancel, Escape or a click outside. The lookups
  stop, and the answers and anything ticked but not saved go with them, so reopening starts fresh.
  That never re-bills a wine by itself: each one checked today opens unselected. A key Claude
  rejects stops the check at once and says why.

What is sent, and only when you press the button: the wine's vintage, name, region and grape;
where it came from, if you filled that in; for a non-vintage wine, the date you added it; its
label photo, if it has one; and the region and grape names already in your cellar, so Claude
spells them your way. Nothing else — no notes, prices or locations.
The page calls `https://api.anthropic.com` directly — the one host added to its security policy
for this, as a data call only, never a script.

## Pair Meal and the Pairings Tab

**✦ Pair Meal** (at the top of the Pairings tab) asks Claude what to open with
dinner. Type a dish — "grilled lamb chops with rosemary" — or paste a whole recipe, and press
**Find Pairings** (⌘/Ctrl+Enter in the box).

- **What comes back:** the classic styles for the dish ("Northern Rhône Syrah", "Chablis"), then
  up to three bottles **from your cellar**, best first, each with a sentence on why. Bottles in
  their window are preferred; a Hold bottle is only picked when it is clearly the best match, and
  is marked *still young*. If nothing you own suits the dish, it says so and what to buy instead —
  it never pads the list with weak matches.
- **Each pick has three buttons:** **Plan for Later** (name the meal, optionally pick a day — it
  goes on the Pairings tab and in the wine's window as "Planned for: …"), **Opened One** (takes the
  bottle off the count and records the pairing as had) and **Open Wine**. The last answer stays
  for the page's life, so you can come back to it after opening a wine.
- **The Pairings tab** opens on two dashboard cards. **Pairings at a Glance** has tiles for
  **Planned**, **Coming Up** (the next dated meal), **Overdue** (a planned day gone by), **Had**
  and your average **Pairing Rating**; press Planned, Overdue or Had to narrow the list to those
  (several at once). The list's **Status** box is the same filter as tick boxes, as on the Cellar
  and Opened tabs — a tile and its box always agree — and **Clear** lets them all go. **What Pairs Well** is the Opened tab's What You Like for
  pairings: the pairings you've had, with how many, how many you rated and the average
  **pairing** rating, best first; every heading sorts, names as written. Its pills choose which
  of these tables to show (Food and Grape to start; the choice is remembered on this device):
  - **Food** — the main ingredient: Red Meat, Poultry, Pork, Fish & Seafood, Vegetarian, Cheese,
    Dessert, Other.
  - **Flavour** — what leads the dish, usually the sauce: Tomato, Cream or Butter, Savoury, Herb or
    Green, Citrus or Tangy, Sweet or Glazed, Smoky or BBQ, Plain.
  - **Weight** — Light, Medium or Rich. **Heat** — No Heat, Mild or Hot.
  - **Grape** — the wine's.

  A wine pairs with the sauce, the weight and the heat as much as with the meat — a pepperoni and a
  Hawaiian pizza are both pork, but one is Tomato and the other Sweet. Pair Meal and Ask Claude
  fill all four labels for you (Ask Claude only fills ones still Not said, so pressing it on an
  older pairing tags it); a pairing you add or edit has a dropdown for each. A pairing saved as
  **Spicy** before these labels existed now reads as Heat: Hot. Press a row to narrow the list to
  those pairings, planned ones included. Find never changes either card; the Planned / Overdue / Had tiles narrow What Pairs Well (it counts only had pairings, so Planned alone dims it all).
- **The list** has every pairing: planned ones first (soonest day first, undecided
  last, a day gone by marked *Was planned*), then the ones you've had, newest first. Find
  searches meals, wines, notes and Claude's notes. Press a line
  to change it, **rate how the pairing went** (separate from the bottle's own rating on the Opened
  tab) and add a note. A planned pairing has **We Had It — Opened One**, which opens the bottle
  and marks the pairing had, linked to that opened line. A pairing linked to an opened bottle
  keeps that bottle's name, and its wine can't be changed. **＋ Add Pairing** notes one without
  asking Claude.
- **Cheap on purpose: about 1.5¢ a meal** (measured 2026-10-26 on four real meals, Opus 5.5 at
  low effort, 5–10 seconds each). There is no web search — pairing is knowledge Claude already
  has — and the cellar goes as one short line per wine with bottles left, never notes, prices,
  photos or History. A pasted recipe is cut at 4,000 characters. Prompt caching is deliberately
  off: a cache write costs more than plain input and only pays back if you ask again within five
  minutes.
- **Pair With a Meal** is for the other way round — the bottle came first. Open the bottle's line
  on the **Opened** tab and press **Pair With a Meal**: the pairing window opens with that bottle
  fixed, marked had, dated the day you opened it. Type the meal ("pepperoni pizza") and press
  **✦ Ask Claude** — it writes **Claude's Notes**, two short sentences on how this bottle, at its
  age and as you said it held up, suited the dish, and fills in the meal's labels you haven't.
  The notes are yours to edit (a new pairing is saved by **Save**; an existing one saves as you
  go), and the pairing links to the
  opened line. A bottle can go with more than one meal — dinner and the next day's lunch — so the
  button always starts a new pairing (it reads **Pair With Another Meal** once there is one), and
  the meals the bottle has already been paired with are listed above it under **Paired With**,
  each opening its own pairing. Claude is told the meal, the wine's
  name, vintage, type, grape, region, sub-region and drinking window, when it was opened and how
  old it was, your Held Up and note for the bottle, and your rating and note for the pairing —
  never its price or where you bought it. About
  **1–2¢ and 4–10 seconds** a note (measured 2026-10-31). **Claude's Notes** is also editable on
  any pairing, and History records that it changed (not what it said).
- Uses the same API key as Look Up. The recipe is never stored; a pairing keeps only the meal's
  short name. Pairings sync and back up with the rest of the cellar but never go in a share link,
  and a shared snapshot shows no Pairings tab.

## How a Status Is Decided

Nothing is typed in: every status is worked out from the wine's drinking window and the
current year, so the cellar stays right as time passes.

| Status | Means |
|---|---|
| **Hold** | the window hasn't opened yet |
| **Ready** | inside the window, with time to spare |
| **Drink Soon** | inside the window, and it closes within the time set in Settings (a year by default) |
| **Past Window** | the window closed in an earlier year — the one to open next |
| **No Window** | none recorded |

The tiles count **bottles you still have**. Value is per-bottle value × count, shown as a
range; wines with no value are left out and the page says how many bottles that is.

## Adding Wines From a List

Press **＋ Add Wine**, then **paste a list** in the window's opening line, and paste one wine per line, straight from a chat or a spreadsheet.
Two shapes are understood:

- **A list with a header row** — CSV (like the Cellar table's own ⬇ CSV), tab-separated or a
  Markdown table. Columns are found by name, in any order: **Wine**, Vintage, Region, Grape,
  **Bottles**, **Value** (or Value Each / Price), **Window**, **Where**, Type (or Colour), Notes. Other
  columns (Status, Verdict) are read past. Quoted cells may contain commas.
- **Claude's lookup table** with no header needed — **Wine · Approx. value · Drink window ·
  Verdict**, in that order, tab-separated, Markdown, or lined up with spaces.

Each wine starts with its vintage (`2019 Sample Hill Reserva`, or `NV …`), or ends with it
(`Sample Hill Reserva 2019`). A name may itself start with a number: `1000 Stories Zinfandel`
keeps its 1000 (it cannot be a year), and when a Vintage column or a year after the name says
something different — `1924 Double Black Cabernet 2021` — that is the vintage and the leading
number stays in the name. The parser reads:

- values like `$40-$70`, `$1,200–$1,500`, `~$25–35 (estimate)`, `$20-$25 est.` (both keep the *estimate*
  flag) and `~$36 list, ~$20–27 street` (the street price wins);
- windows like `2027–2034`, `2025–30`, `2026-2026`, `Now–2031` or `Now through 2031` (Now = this
  year), `Drink now`, `2030+`, `by 2029` or `until 2029` (an end), `Hold until 2029` (a start); an empty window stays empty (*No window*),
  and so does a lone year like `2028`, which could be a start or an end;
- a Region cell written `Region · Sub-region`, as the Cellar's own CSV writes it, back into the two fields;
- the bottle count from a Bottles column, or `x2` / `(3 bottles)` in the wine cell; one
  bottle otherwise;
- a Where column per wine — the box in the window fills in only where the list says nothing;
- the type from a Type or Colour column, or guessed from the grape and name: Port, Tawny, Sherry,
  Madeira → fortified; Sauternes, Tokaji, ice wine, late harvest → dessert; Champagne, Brut, Prosecco → sparkling; rosé → rosé; Chardonnay, Sauvignon
  Blanc, Riesling and other white grapes → white; everything else red. The preview shows the
  guess so it can be checked.

A Status or Verdict column is never stored — the status is worked out from the window. The
same vintage and name pasted again adds bottles to the wine you have (filling in a missing
value, window, region or grape) rather than making a second row — and so does a wine listed
twice in the same paste, which the preview marks *Adds to the same wine above*. You see every
line before anything is added.

## Cloud Sync

Sign-in uses Google Identity Services (a popup straight to `accounts.google.com`), and the
cellar is one Firestore document per Google account: `winecellar/{uid}` holding
`{ state, updatedAt, rev }`. The module is Golf Handicap's, ported whole — including the two rules
the family learned the hard way: the first sign-in with data on both sides **asks** which copy
to keep, and an empty copy never overwrites one with data in it. A signed-in device that was opened with no signal starts syncing by itself when the signal
returns (2026-11-12; before, it waited for a reload). **The app no longer mistakes its own save for another device's** (2026-11-19). Two saves close together both reached Google, and then Google's echo of the FIRST one arrived; the app read it as a change from somewhere else, stepped the screen back one save and said "Synced from another device" — with one device and nothing else open. It now remembers the copies it has already moved on from and ignores them when they come round again. Found in Money Map. **An edit made offline never
overwrites a newer copy from another device** (2026-10-26): every save carries a version number
that goes up by one, a save is sent only if the cloud is still the version this device last saw,
and if another device saved in between the two are **combined** (2026-10-29) rather than one
replacing the other. An offline edit waits on this device and goes up, through the same check,
when the connection comes back. A save that fails part-way no longer flashes an older copy
(2026-11-12): a copy that arrived while it was being sent is looked at straight away rather
than replayed after the next save that works. Device clocks no longer decide anything. Nothing from Google is
fetched until you reach for the sync button (or were already signed in on this device).

**When both devices changed the cellar, both sets of changes are kept.** Each device remembers
the copy it last synced, so it can tell what each side actually changed since then: a wine
renamed on the phone and a tasting note typed on the laptop both survive, a pairing planned on
one and a bottle moved to a new rack on the other both arrive. A wine's History is joined from
both, and a bottle opened on each device takes two off the count, not one. You are only asked
about something **both** devices changed to different values — the window names each one (for
example "Opened bottle “2019 Example Ridge Pinot Noir”, 24 Oct 2026 · Rating — this device: 3 of 5;
Google: 4 of 5") and your choice settles just those; everything else is kept either way. When a
device has no remembered copy to compare against (the first sign-in on it, or the first sync
after this update), the window falls back to choosing a whole copy, but it now shows when each
copy was last saved, marks the newer one, and lists what is different. The remembered copy stays
in this browser and is removed by Delete All Data. The window can't be dismissed with Escape — sync waits
for an answer, so it reopens until you pick one. A copy saved by a **newer** version of the app is
never offered to be overwritten: it is kept as it is, and this page asks you to reload.

Firebase project **`winecellar-fa733`** (free Spark plan). Set up 2026-10-23:

- Authentication: Google provider on; `eagleadams86.github.io` in Authorized domains.
- Firestore: `(default)` database in `nam5`; rules as in [`firestore.rules`](firestore.rules)
  — each account may read and write only its own document. Nothing here deploys them; if the
  console rules change, change that file to match.
- Google Cloud → Credentials → *Web client (auto created by Google Service)*: Authorized
  JavaScript origins include `https://eagleadams86.github.io` and `http://localhost:8025`. That
  client ID is `GOOGLE_CLIENT_ID` in `index.html`; serving locally on any other port means
  sign-in only works in production.

The config in `index.html` is Firebase's public client config, not a secret — access is
enforced by the rules. An anonymous probe should be refused:

```bash
curl -s "https://firestore.googleapis.com/v1/projects/winecellar-fa733/databases/(default)/documents/winecellar/probe"
```

(`PERMISSION_DENIED` is right. A probe can't tell correct per-account rules from locked ones —
only a real sign-in can.)

## Privacy and Security

Everything stays in this browser unless you sign in. See [privacy.html](privacy.html). Like
every page on `eagleadams86.github.io`, it ships a Content-Security-Policy and loads no
third-party script except Google's sync code, which is fetched only for sync. Every field is
type-checked and capped at the data boundary (`normalizeState`), so a backup, a share link
or the cloud can never plant anything the app did not expect. Notes are capped at 600
characters, opened-bottle notes too.

## Files

| File | What It Is |
|---|---|
| `index.html` | The app — markup, styles, logic and the sync module |
| `theme.css` | The family palette, a byte-copy of `~/claude-theme-pack` — never edit it here |
| `tests.html` | The suite: loads the real app in a hidden frame; localhost only |
| `privacy.html` | The privacy policy |
| `sw.js`, `sw-kill.js` | Offline shell (network-first) and its escape hatch |
| `manifest.webmanifest`, `icon-*.png`, `favicon.ico` | Install as an app; `make_icons.py` draws the glass |
| `firestore.rules` | Checked-in copy of the deployed Firestore rules |
| `.github/workflows/` | CI: `tests.yml` runs the suite headless, `codeql.yml` scans the code |
| `CLAUDE.md`, `LICENSE`, `NOTICE`, `.nojekyll` | Design notes, the MIT licence, the ownership notice, and the switch that stops Pages running Jekyll |

## Running It Locally

```bash
python3 -m http.server 8025
```

Open `http://localhost:8025/` for the app and `/tests.html` for the suite (381 tests; the
`EXPECTED` floor in the file fails the run if any go missing). CI runs the same page headless
on every push, plus CodeQL.

Started from the family starter (`~/claude-starter`) on 2026-10-23.
