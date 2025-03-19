### Contributing. Your guide from branch to stage to production
To start out with, you should be reading the wiki on [submitting PRs](https://github.com/adobecom/milo/wiki/Submitting-PRs) & there is a lengthy discussion about the [stage process](https://github.com/orgs/adobecom/discussions/2206) we have implemented as well as an [announcement](https://github.com/orgs/adobecom/discussions/2302) from the milo core team.

Let's highlight the most important aspects here:

### Getting your code to production
- Devs: open PR, 2 developer approvals, green light from PM & Consonant on the PR/Jira as needed, all Github checks pass, assign QE
- QE: apply "Ready for Stage" label after testing
- If the conditions ☝️ pass (reviews, checks, label) the PR will automatically be queued to be merged into Stage 
- Once a stage "batch" PR gets created, the batch gets merged on India/EU/US working hours once 4 SOT sign offs are provided & checks are passing

_Note: The "queue" is not obvious, but you can investigate the most recent [workflow runs](https://github.com/adobecom/milo/actions/workflows/merge-to-stage.yaml) to see why your PR was merged or not. If still unsure, reach out to #milo-dev_

### Fast-Tracking Pull Requests to Production for CSOs and VP approved exceptions
- **Open a Pull Request:**
  - Create a pull request or revert-PR for your changes to both the stage and main branches.
  - This means you are proposing the same changes to both branches at the same time.
- **Get QE Approvals:**
  - Obtain QE approval to merge your PR into the stage branch.
- **Merge into Stage:**
  - Once approved, merge your PR into the stage branch.
  - After merging, get a sign-off from at least one QE to confirm everything works as expected on stage.
- **Merge Directly to Main:**
  - Use the 'merge' option (not the default 'squash') to merge the PR directly into the main branch.
  - As you opened a PR directly to main, you bypass any changes that might currently be on stage.

_Note: When you merge stage into main, there might be some differences in commit hashes. This could include extra commits from stage in the main branch, but you can safely ignore these differences._

### Allowing for exceptions
There is an ongoing [discussion](https://github.com/orgs/adobecom/discussions/2394) which we'd love you to chime in on...

### PR Labels
  - Every PR must be tested. QE should apply the **'Ready for Stage'** label only after a PR has received approvals, all checks have passed, and testing is complete.
  - The **'high impact'** label will trigger a message in #milo-community & #milo-changelog for PRs that require additional review from consumers, GWP, design, etc.
  - The **'high priority'** label will prioritize PRs in the merge queue. Please reserve this label for JIRA BLOCKERS only.