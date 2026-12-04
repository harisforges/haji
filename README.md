# Haji Duo Tournament

Season 2 is finished (1–3 Dec 2026). **Champions: skylinerust_ & TawaJeroris** · Runner-up:
[Haji]BAMBANG & Kelpo. Full results: [`seasons/season-2/results.md`](seasons/season-2/results.md).

Interactive tournament hub for a duo **Arena Breakout: Infinite (PC)** tournament.

Live page: https://claude.ai/artifact/6mYakaFo5UUZdsRMEs6XkX

## Sign-ups
Players sign up with just their name at https://ecomforges.com/haji-duo-tournament-s2-register/
(a public Breakdance form, no login). While the organizer has the tournament page open on
claude.ai, it reads new form entries through the ecomforges connector every 30 seconds and
adds them to the Duo draw player pool, skipping duplicate names. The pool holds 20 players
(10 duos), first come first served; later sign-ups join a waitlist and move up when a spot opens.
The cap is editable in Admin → Event info.

## Duo draw
Duos are random. The organizer puts every player in the pool and spins the wheel live
on the **Duo draw** tab: one spin picks a duo's first player, the next spin picks the
partner. Everyone with the page open sees the same spin at the same time. When the draw
is done, the **Bracket draw** wheel places each duo into the next bracket slot, one live
spin at a time; the finished order becomes the bracket.

## Format
Single elimination, head-to-head, pairing seeds 1 & 2, 3 & 4 and so on. When a round has an
odd number of duos, one duo gets a golden ticket and skips that round: in round 1 it's the
last seed drawn; in later rounds it's spun live on the Bracket draw tab. With 3 duos left, the
two raid winners play the upper semifinal (winner to the Final) and its loser plays the golden
ticket duo in the lower semifinal (winner to the Final). With 10 duos: Round 1 (5 raids),
Quarterfinals (2 raids + golden ticket), Semifinals (upper + lower), Final (3 games, loot added up).
All raids are on TV Station. A live spin decides who raids first in the upper semifinal and the
Final; in the lower semifinal the golden ticket duo raids first.
After round 1, matchups of 4 or more duos are also spun live on the Bracket draw tab: each
spin fills the next slot, and slots 1 & 2, 3 & 4 meet. Both duos run one raid; the duo whose two players
extract the higher total loot value (Koen, from the end-of-raid summary) advances.
A player who dies or fails to extract scores 0.

## Bonus items
Each extracted bonus item adds to that raid's loot value, so it counts toward who advances:
Secret document +30M, Thermal imager +10M, Utopia +7M, Thermal scope +5M, any other red item
+3M, Dogtag +2M (Koen). A wiped duo scores only what they put in retrieval (loot and bonus
items); safe-box items don't count. Standings show Loot, Bonus and Total loot.

## Pages
- **Bracket draw**: second live wheel that seeds the drawn duos into the bracket
- **Duo draw**: live spin wheel, drawn duos, player pool (organizer adds players, spins, undoes, restarts; stream mode for screen sharing)
- **Overview**: countdown to the draw or next raid, live raid, stats, biggest hauls
- **Bracket**: live bracket; organizers click a raid to enter loot, map, time and live status
- **Standings**: one table per round (each round counts on its own), ranked by that round's total loot
- **Schedule**: raids by day in the viewer's local time
- **Rules & prizes**, **Hall of fame** (Season 2 champion fills in automatically)
- **Admin** (page owner only): results & schedule, player pool and sign-up sync, duo names and players, seeds, event info, hall of fame

## Files
- `haji-duo-s2.html`: the page (published as a claude.ai artifact; shared data lives in the artifact database)
- `seed/`: placeholder event info and the example bracket the database was first filled with

## Season archive
`seasons/season-2/` holds the final state of every part of the live page (event info and rules,
bracket with all results, duo draw, bracket draw) plus a readable `results.md`. The Season 2
winners are also saved as Hall of fame entries in the live page, so they stay after a reset.

## Starting Season 3
The sign-up page on ecomforges.com (`/haji-duo-tournament-s2-register/`, page 289) was set back
to **draft** after Season 2, so it no longer appears on the site. Its form still stores
submissions in WordPress (Breakdance → Form Submissions). To run Season 3:

1. **Sign-ups:** republish the WordPress page (rename it for Season 3 if you like). In the
   tournament page's Admin → Event info, put the link in **Sign-up page link**. Syncing into the
   duo draw restarts only while that link is set.
2. **Event info:** set Season to 3, the dates, prizes, rules and sponsors. Season 2's champions
   stay in the Hall of fame.
3. **Reset the live data:** in Admin, unlock the bracket, restart the duo draw and clear the
   player pool. Or ask Claude to reset the bracket, duo draw and bracket draw in one go, keeping
   the event info and Hall of fame. Past form sign-ups are remembered as already seen, so they
   won't flow back in.
4. **Format:** pairs 1-2, 3-4 and so on; a golden ticket in odd rounds; matchups and raid order
   spun live; upper/lower semifinal with 3 duos left; a 3-game Final with loot added up; bonus
   items; retrieval-only scoring for wiped duos; per-round standings. All of it is in
   `haji-duo-s2.html`.
