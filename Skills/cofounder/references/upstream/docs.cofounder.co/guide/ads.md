# Ads

Source: https://docs.cofounder.co/guide/ads
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Run paid ads on the ad accounts your company already has. Research what works, create campaigns, cap spending, and track results.

Run campaigns on Google, Meta, LinkedIn, TikTok, and other platforms.
Compare ads, choose an account, set a spending limit, and check delivery
and results.

Any member can see accounts, campaigns, and results. A company admin
connects ad accounts and authorizes spending.

Use `ads_changes_list` to see pauses, resumes, budget changes, creates,
ad copy edits, and keyword changes made through Cofounder. Edits in Ads
Manager are outside this history. An admin can reverse an eligible change
with `ads_changes_rollback` by supplying its `change_id` and a `reason`.
Spend limits still apply. Creates and previously reversed changes can't be
rolled back.
