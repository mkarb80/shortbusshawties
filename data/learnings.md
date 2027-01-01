# Learnings 2027-01-01

No performance numbers: 29 posts are live, but stats read 0 because the dead token blocks the pull. No best/worst, no pivot.
Wrote 0 posts (need 0). Schedule unchanged (12-14, 20-22). Queue: 20 ready (~10 days, validated, 0 rejected).
BLOCKER: nothing has posted for 74 days (last post Oct 19 8:41 PM PT). The Instagram token was last tested Dec 30 1:18 PM PT (run 52842009072) and rejected: OAuth error 190, session invalidated by a password change or security reset. No run has tried it since.
Fix: regenerate IG_ACCESS_TOKEN by hand and update the repo secret. The weekly refresh cannot do it.
Second problem: GitHub runs the "hourly" jobs only every 4-8 hours. All 4 post runs since the last readout (Dec 31 10:41 AM, 4:29 PM, Jan 1 12:12 AM, 8:39 AM PT) landed outside the windows, so some slots will be missed even with a new token.
The daily data job missed its 9am hour yesterday; its last analysis was Dec 30.
