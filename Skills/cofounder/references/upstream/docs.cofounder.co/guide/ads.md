# Ads

Source: https://docs.cofounder.co/guide/ads
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Run paid ads on the ad accounts your company already has. Connect them, research what works, create campaigns, cap spending, and track results.

Run paid ads on the ad accounts your company already has, on Google, Meta,
LinkedIn, TikTok, and other platforms. Your agent researches what works,
sets up campaigns, keeps spending under a daily limit you control, and
reports how they perform.

Any member can see accounts, campaigns, and results. Connecting existing ad
accounts requires a company admin, as do spending actions through the direct
API or dashboard.

Cofounder records campaign pauses, resumes, budget changes, creates, ad copy
edits, and keyword changes in a change ledger. List recent changes and revert
one if it should not have happened. The list shows Cofounder writes only, not
edits made in Ads Manager:

```sh
cofounder ads changes list
cofounder ads changes rollback --change-id <change_id> --reason "Budget was raised by mistake"
```

Rolling back is admin only. It re-runs the stored reversal through the normal
write path, so spend limits still apply.
