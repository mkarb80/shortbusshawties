# Learnings 2026-12-29

No performance numbers: 29 posts are live, but stats read 0 because the dead token blocks the pull. No best/worst, no pivot.
Wrote 0 posts (need 0). Schedule unchanged (12-14, 20-22). Queue: 20 ready (~10 days, validated, 0 rejected).
BLOCKER: nothing has posted for 71 days (last post Oct 19 8:41 PM PT). The weekly token refresh failed again Dec 28 5:08 PM PT (run 52422670222): OAuth error 190, session invalidated by a password change or security reset.
Fix: regenerate IG_ACCESS_TOKEN by hand and update the repo secret. The weekly refresh cannot do it.
Second problem: GitHub runs the "hourly" jobs only every 4-8 hours. All 3 post runs since the last readout (Dec 28 9:43 AM, 5:50 PM, Dec 29 1:29 AM PT) landed outside the windows, so some slots will be missed even with a new token.
The daily data job is hit the same way: its last analysis was Dec 19 (latest run was 5:56 AM PT today, before its 9am hour).
