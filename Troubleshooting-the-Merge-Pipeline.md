## When Things Go Wrong — Edge Cases

### Checks Are Failing on Your PR

If your PR has failing checks, it will not be picked up by the merge-to-stage automation, even if it has the `Ready for Stage` label.

**What to do:**

1. Check the failing workflow run in the PR's "Checks" tab.
2. Common failures:
3. **Unit tests** — fix the failing test or the code that broke it
4. **ESLint / code compatibility** — fix lint errors in your changed .js files
5. **CLA check** — ensure you are part of the adobecom org.
6. The **PR reminders bot** runs daily and will comment on your PR if checks are failing, nudging you to fix them.

### PR Is Stuck in "needs-verification"

If your PR has the `needs-verification` label, it needs E2E testing before it can proceed.

**What to do:**

1. **Coordinate with QE** to complete verification.
2. Once verified, QE replaces `needs-verification` with `verified`.

### PR Is Ready but Not Being Merged to Stage

Your PR has approvals, passing checks, and `Ready for Stage` — but it's not being merged.

**Possible reasons:**

* **Batch is full:** The automation merges up to 9 PRs per batch. Your PR will be picked up in the next cycle (4 hours).
* **RCP is active:** The merge-to-stage automation pauses during RCP windows. Check the RCP schedule.
* **Stage freeze is active:** Stage freezes begin 4 days before weekend/Monday RCPs (Thu–Sun). No stage merges during this period.
* **Higher-priority PRs:** high-priority PRs are merged first. Normal PRs wait if the batch is filled by higher-priority ones.

### Stage-to-Main PR Is Not Merging

The release PR exists but isn't being merged to production.

**Possible reasons:**

* **Not enough SOT sign-offs:** 4+ SOT labels are required. Check which teams haven't signed off yet.
* **Outside working hours:** Main merges only happen Mon–Thu, 08:00–20:00 UTC.
* **RCP is active:** Main merges pause during RCP windows.
* **Checks failing on the release PR:** If stage has issues, the release PR checks may fail.

### PR Was Marked Stale

PRs with no activity for 7 days are automatically labeled `Stale`. After **7 more days**, they are closed.
How to prevent this:

* Keep your PR active (push updates, respond to reviews).
* PRs with the `Ready for Stage` label are exempt from the stale bot.

### Revert merged via normal automation: 

If your stage **revert PR** gets picked up by the regular stage-to-main batch (SOT approved and merged automatically) before your dedicated main PR is merged, the **main PR** becomes redundant.
In this case, simply **close the main PR**, the revert is already live on production.


_Note: You can also look through the adobecom discussion board, you might find your specific issue in there with a fix so it is worth checking it out here:_
_https://github.com/orgs/adobecom/discussions_

