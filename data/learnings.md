# Learnings 2026-12-28

No performance numbers: 29 posts are live, but stats read 0 because the dead token blocks the pull. No best/worst, no pivot.
Wrote 0 posts (need 0). Schedule unchanged (12-14, 20-22). Queue: 20 ready (~10 days, validated, 0 rejected).
BLOCKER: nothing has posted for 70 days (last post Oct 19 8:41 PM PT). The Instagram token was retested Dec 27 10:18 PM PT (run 52238356913) and rejected again: OAuth error 190, session invalidated by a password change or security reset.
Fix: regenerate IG_ACCESS_TOKEN by hand and update the repo secret. The weekly refresh cannot do it.
Second problem: GitHub runs the "hourly" jobs only every 4-8 hours. The other 2 post runs since the last readout (Dec 27 11:42 AM, 3:48 PM PT) landed outside the windows, so some slots will be missed even with a new token.
The daily data job is hit the same way: its last analysis was Dec 19 (latest run was 4:23 AM PT today, before its 9am hour).
