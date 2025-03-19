A guideline on how to get your changes to production on a time-crunch.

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