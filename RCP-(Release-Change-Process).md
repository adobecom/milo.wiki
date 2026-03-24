## RCP Release Change Process

### What Is an RCP?

An RCP (Restricted Change Period) is a scheduled freeze window during which production deployments are restricted or paused. RCPs protect production stability during high-risk periods (holidays, major events, etc.).

### How RCPs Affect the Milo Pipeline
Phase | Effect
-- | --
**Stage freeze** (4 days before weekend/Monday RCPs) | `merge-to-stage` pauses. No new PRs are merged to stage.
**Active RCP** | Both `merge-to-stage` and `merge-to-main` pause completely.
**Pre/Post RCP** (7-day window around RCPs) | Batch size increases from 9 to 12 to clear the backlog.
**Short RCPs** (under 24 hours) | Treated differently — excluded from some freeze restrictions.

### RCP Notifications 

The <code>rcp-notifier</code> workflow sends Slack reminders to <code>#milo-dev</code>:<br><ul><li><b>13 days before</b> RCP start</li><li><b>6 days before</b> RCP start</li><li><b>When stage freeze activates</b></li></ul><h3>Deploying During an RCP</h3>If you must deploy during an RCP (e.g., a CSO fix):<br><ol><li style="list-style-type:decimal">You need <b>VP approval</b>.</li><li style="list-style-type:decimal">Follow the <b>dual-PR strategy</b> (see Emergency / CSO Process):</li></ol><ul><li>PR (A) → stage (squash merge)</li><li>PR (B) → main (merge commit, not squash)</li></ul><ol><li style="list-style-type:decimal">Submit the <b>"Milo Critical and Exceptional Releases"</b> Slack workflow (see Slack Emergency Workflow).</li><li style="list-style-type:decimal">Only a <b>Milo Admin</b> can perform the merge to main during RCP.</li></ol><h3>2026 RCP Schedule</h3>The RCP dates are defined in the repo at <code>.github/workflows/helpers.js</code>. There are <b>12 RCP windows</b> in 2026, ranging from short (3-hour) windows to multi-week holiday freezes. The final RCP of the year runs <b>Dec 14, 2026 – Jan 2, 2027</b>.<br><blockquote>Always check <code>helpers.js</code> for the most current RCP dates, as they may be updated.</blockquote>