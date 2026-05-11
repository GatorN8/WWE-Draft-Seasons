# WWE Fantasy Live Auto Season Update

This update removes the fixed/default season behavior.

## What changed
- New leagues no longer need a hardcoded season default.
- The UI calculates the current fantasy season live based on the date.
- Current order:
  1. SummerSlam Season
  2. Survivor Series Season
  3. Royal Rumble Season
  4. WrestleMania Season
- League cards and league dashboards show the live calculated season.
- Season page explains the live Big 4 cycle.

## Supabase
No destructive database change is required.

If starting fresh, run:
1. supabase/schema.sql
2. supabase/seed.sql

If you already have Supabase set up, this update can be uploaded and redeployed without rerunning SQL.
Existing stored season values are ignored by the main UI because the current season is calculated live.