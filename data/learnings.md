# Learnings 2026-12-24

No performance numbers: 29 posts are live, but stats read 0 because the dead token blocks the pull. No best/worst, no pivot.
Wrote 0 posts (need 0). Schedule unchanged (12-14, 20-22). Queue: 20 ready (~10 days, validated, 0 rejected).
BLOCKER: nothing has posted for 66 days (last post Oct 19 8:41 PM PT). The Instagram token was rejected on the last real attempt, Dec 22 9:56 PM PT (OAuth error 190, session invalidated by a password change or security reset).
No posting attempt since then, so the token has not been retested: all 4 post runs (Dec 23 11:56 AM, 4:18 PM, 11:24 PM, Dec 24 7:40 AM PT) landed outside the windows and skipped.
Fix: regenerate IG_ACCESS_TOKEN by hand and update the repo secret. The weekly refresh cannot do it (failed 6 weeks running).
Second problem: GitHub runs the "hourly" jobs only every 4-8 hours, so even with a new token some posting windows will be missed.
The daily data job is hit the same way: its last analysis was Dec 19.
