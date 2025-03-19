### Getting your code to production
- Devs: open PR, 2 developer approvals, green light from PM & Consonant on the PR/Jira as needed, all Github checks pass, assign QE
- QE: apply "Ready for Stage" label after testing
- If the conditions ☝️ pass (reviews, checks, label) the PR will automatically be queued to be merged into Stage 
- Once a stage "batch" PR gets created, the batch gets merged on India/EU/US working hours once 4 SOT sign offs are provided & checks are passing

_Note: The "queue" is not obvious, but you can investigate the most recent [workflow runs](https://github.com/adobecom/milo/actions/workflows/merge-to-stage.yaml) to see why your PR was merged or not. If still unsure, reach out to #milo-dev_

### Fast-Tracking Pull Requests to Production for CSOs and VP approved exceptions
- **Open a Pull Request:**
  - Create two separate pull requests (or revert-PRs): one targeting the stage branch and another targeting the main branch with the same set of changes.
  - This ensures that the same changes are proposed to both branches simultaneously.
- **Get QE Approvals:**
  - Secure QE approval for both pull requests to ensure they can be merged into the stage and main branches.
- **Merge into Stage for Testing::**
  - Once you have QE approval, merge the PR into the stage branch ('squash'). This step is solely for testing purposes and branch parity.
  - Note: You will not merge the entire stage branch into main.
- **Merge Directly to Main:**
  - Use the 'merge' option (not the default 'squash') to merge the PR directly into the main branch.
  - By merging the PR directly to main, you bypass any changes that might currently exist on the stage branch.

_Note: When you merge stage into main, there might be some differences in commit hashes. This could include extra commits from stage in the main branch, but you can safely ignore these differences._

### PR Labels
  - Every PR must be tested. QE should apply the **'Ready for Stage'** label only after a PR has received approvals, all checks have passed, and testing is complete.
  - The **'high impact'** label will trigger a message in #milo-community & #milo-changelog for PRs that require additional review from consumers, GWP, design, etc.
  - The **'high priority'** label will prioritize PRs in the merge queue. Please reserve this label for JIRA BLOCKERS only.
