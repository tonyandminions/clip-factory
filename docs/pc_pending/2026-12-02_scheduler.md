# Scheduler 12-02 night (~23:45 ET): changes to copy into the PC

The PC folder (Documents\Side Business) isn't connected to this scheduled task (no connected folders on desktop-ig4sgro), so `Posting Schedule 11-18.md` and the Activity Log were NOT updated. Copy this in (rule 9: version copy first, never overwrite). The Speed chat's native posts for 12-03/04 couldn't be checked.

## Clean-up (Metricool, 12-02 23:40 to 12-10)
- Metricool had nothing scheduled in range. No Instagram, no TikTok without card, no SEGA/#Ad, nothing to move, no "Submit ..." task retimed.
- No warnings in platform_strategy.json (Analyst 12-02: TikTok healthy-idle, FB WATCH (no Reels to judge), YouTube throttled, X not in Metricool).

## Fill (zero-supply rule, platform_strategy cross_platform 12-02)
Queue has **0 ready clips**. Following the Analyst's zero-supply rule, two proven mechanic clips go to a platform they never ran on, inside their 14-day window (both moments 11-19):
- **Thu 12-03 12:10 · TikTok** · MIKKAA_GatorFight_TT (explainer card "GTA 6 wildlife: Alligators fight each other in the wild.", run-97). Caption: "GTA 6 alligators fight each other in the wild 🐊 MissMikkaa found out and her nature-doc voice is perfect "…the younger, more powerful male has been victorious" #gta6 #gta6gameplay #missmikkaa". Metricool uuid 5723555066724501252. (Ran on FB 11-26: 999.)
- **Thu 12-03 15:10 · Facebook Reel** · BP_DriverFightsBack_TT (card version, per facebook.originality). Caption: "GTA 6 drivers fight back when you steal their car 😭 Burnt Peanut found out the hard way "this guy's crazy" 🎬 twitch.tv/theburntpeanut #theburntpeanut #gta6". Metricool uuid -7904846996916319728. 15:10 instead of 18:10: keeps it inside the 14-day window (moment added 11-19 22:05Z) and 3 h clear of a Fresh Pick at 18:10. (Ran on TikTok 11-28: 589.)
- dedupe_check flags both as the same moment - expected: each goes to a platform it has never been on (one moment = one post per platform).
- Caps 12-03: TT 1 · YT 0 · FB 1 · X 2 (by hand). 18:10 left open for the Fresh Pick (TT+YT+FB still fit).

## Schedule rows
| Day | 10:10 | 12:10 | 15:10 | 18:10 |
|---|---|---|---|---|
| Thu 12-03 | – | MIKKAA GatorFight (card) · TT | BP DriverFightsBack (card) · FB | open for the Fresh Pick |
| Fri 12-04 | – | – | – | open for the Fresh Pick |

## X: Justin posts by hand (X isn't connected in Metricool)
| Day | Time | Clip | Caption | Media |
|---|---|---|---|---|
| Thu 12-03 | 10:10 | MIKKAA_GatorFight_v2 | MissMikkaa narrates two GTA 6 alligators fighting like a nature doc 🐊 #missmikkaa #GTA6 | https://raw.githubusercontent.com/tonyandminions/clip-factory/out/run-66/MIKKAA_GatorFight_v2/MIKKAA_GatorFight_v2_HQ.mp4 |
| Thu 12-03 | 15:10 | LACY_PolarBear | LACY freed a polar bear in a GTA 6 random event… it did not go well 😭 #LACY #GTA6 | https://raw.githubusercontent.com/tonyandminions/clip-factory/out/run-93/LACY_PolarBear/LACY_PolarBear_HQ.mp4 |
No X line for 12-04: every remaining clip not yet on X is past its window (mechanic > 14 days, reaction > 7) or excluded from X by its campaign.

## Queue
0 ready clips. After 12-03 15:10 nothing is scheduled; new clips now come only from the daily Fresh Pick (Justin's grabs).

## Activity Log line (append to Logs\Activity Log 2026-12.md; create it if missing)
- 2026-12-02 23:45 ET · Scheduler · zero-supply fill: MIKKAA gator card -> TikTok 12-03 12:10, BP driver fights back card -> FB Reel 12-03 15:10; X by-hand 12-03 (gator 10:10, LACY polar bear 15:10); queue 0 ready · queue.json, posted_sources.json, Metricool (PC not connected: docs/pc_pending/2026-12-02_scheduler.md)
