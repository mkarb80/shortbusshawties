# Learnings 2026-12-31

No performance numbers: 29 posts are live, but stats read 0 because the dead token blocks the pull. No best/worst, no pivot.
Wrote 0 posts (need 0). Schedule unchanged (12-14, 20-22). Queue: 20 ready (~10 days, validated, 0 rejected).
BLOCKER: nothing has posted for 73 days (last post Oct 19 8:41 PM PT). A post was tried Dec 30 1:18 PM PT (run 52842009072) and failed: OAuth error 190, session invalidated by a password change or security reset.
Fix: regenerate IG_ACCESS_TOKEN by hand and update the repo secret. The weekly refresh cannot do it.
Second problem: GitHub runs the "hourly" jobs only every 4-8 hours. Of the 3 post runs since the last readout, only that one landed in a window (the others: Dec 30 6:38 PM, Dec 31 2:46 AM PT), so some slots will be missed even with a new token.
The daily data job did hit its 9am hour yesterday (first time since Dec 19), but it got no numbers because of the token.
