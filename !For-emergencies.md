## CSO

<h3>What Is a CSO?</h3>A <b>Critical Site Outage (CSO)</b> is when a production issue is severely impacting users on adobe.com. The goal is to revert the offending change as fast as possible while keeping <code>stage</code> and <code>main</code> in sync.<br><h3>Complete CSO Process — Step by Step</h3><b>Step 1 — Identify the Offending PR</b><br><ul><li>Check the latest <b>"Stage to Main"</b> release PR on GitHub.</li><li>Identify which PR in that batch caused the issue.</li><li>Use logs, RUM data, or Splunk dashboards to confirm root cause.</li></ul><br><b>Step 2 — Open a Blocker Jira Ticket</b><br><ul><li>Create a <b>Blocker</b> priority Jira ticket.</li>

<li>Include: description of the outage, affected pages/features, and the suspected offending PR.</li></ul><br><b>Step 3 — Raise Two PRs (Dual-PR Strategy)</b><br><blockquote><b>Rule: You must raise two separate PRs — one targeting <code>stage</code>, one targeting <code>main</code>. They must contain identical changes.</b></blockquote><ul><li><b>PR (A) → <code>stage</code>:</b></li><ul><li>Use the GitHub <b>"Revert"</b> button on the offending PR (creates a clean revert PR).</li><li>If the revert button isn't available, manually create the revert branch off <code>stage</code>.</li></ul><li><b>PR (B) → <code>main</code>:</b></li><ul><li>Create a new branch <b>off <code>main</code></b>.</li><li>Cherry-pick <b>only the revert commit</b> from the stage revert PR.</li><li>Do <b>not</b> merge the entire stage branch — this avoids dragging in untested stage code.</li></ul></ul>

<br><b>Step 4 — Get Approvals</b><br>

PR | Required approvals | Notes
-- | -- | --
Stage PR (A) | 2 approvals | At least 1 code owner recommended
Main PR (B) | 3 approvals | At least 1 code owner required; only Admins can merge

<br><b>Step 5 — Notify in <code>#milo-dev</code></b><br>Post in <b>#milo-dev</b> tagging:<br><ul><li><code>@milo-eng</code> (Milo core team)</li><li>Milo Admins who can merge to main</li></ul>Include:<br><ul><li>Short CSO description</li><li>Jira CSO ticket link</li><li>Links to both PRs (stage + main)</li><li>Ask admins to be ready to merge main once approvals and QA sign-off are in</li></ul>

<br><b>Step 6 — Submit the Slack Emergency Workflow (Mandatory)</b>
<br>Submit the <b>"Milo Critical and Exceptional Releases"</b> Slack workflow (see Slack Emergency Workflow for full details). This is a <b>required tracking step</b>.<br><blockquote>You can find the Workflow inside of the <code>#milo-dev</code> channel under workflow tabs </blockquote><ul><li>QA must respond <b>in the workflow thread</b> and sign off that stage is OK before the Milo team merges to main.</li></ul>

<b>Step 7 — Merge Sequence</b><br><ol><li style="list-style-type:decimal"><b>Merge PR (A) to stage</b> using <b>squash merge</b>.</li><li style="list-style-type:decimal"><b>Validate on stage</b> — QA and impacted teams confirm the fix works.</li><li style="list-style-type:decimal"><b>Milo Admin merges PR (B) to main</b>.</li><li style="list-style-type:decimal"><b>Verify on production</b> — impacted team, SOTs, and/or original reporter confirm.</li></ol>

<h3>CSO During an RCP Window</h3>The process is the same as above, with one addition:<br><ul><li><b>VP approval is required.</b> Fill in the VP approval field in the Slack workflow.</li><li>Outside of RCP, VP approval is <b>not</b> required — admin + SOT + QA sign-off is sufficient.</li></ul><hr/>

## Slack Emergency Workflow

### "Milo Critical and Exceptional Releases" Workflow
This is a **Slack Workflow** Builder form used to track any Milo code deployment that happens **outside the normal automated proccess**. This includes: 
* **CSO/ emergency fixes**
* **RCP window exceptions**
* **Scheduled releases** that can't go through normal automation

### How to trigger It 
1. Go to `#milo-dev` (or related Milo channels where the shortcut is available).
2. find the **"Milo Critical and Exceptional Releases"** workflow inside of thge **"Workflow"** tab.
3. Start the Workflow.
4. Fill in the form.

### What Happens After Submission
1. The workflow posts a message in **#milo-dev** with the request summery and PR/Jira links.
2. `@milo-eng` (Milo-core Team) is automatically notified.
3. **QA must respond in the workflow thread** and sing off that stage is OK.
4. Once QA sings off, a **Milo Admin** performs the merge to main.

### Key Points 
* This workflow is **mandatory** for all CSO/emergency merges - it is the official tracking mechanism.
* It does **not** auto-trigger on label changes or pipeline events - it is always **manually submitted** by the requester.