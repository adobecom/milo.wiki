A guideline on how to get your changes to production for emergencies.

### CSO


### Changes during RCP with VP approval
This features getting your changes to production, by-passing any changes that are currently on stage to simplify QE efforts and lower the risk of merging to production.
- **Open a Pull Request:**
  - Create two separate pull requests: one targeting the stage branch (A) and another targeting the main branch (B) with the same set of changes.
  - This ensures that the same changes are proposed to both branches simultaneously.
- **Get QE Approvals:**
  - Secure QE approval for both pull requests (A, B) to ensure they can be merged into the stage and main branches.
- **Merge into Stage for Testing:**
  - Once you have QE approval, merge the PR (A) into the stage branch ('squash'). This step is solely for testing purposes and branch parity.
  - Note: You will not merge the entire stage branch into main.
- **Merge Directly to Main:**
  - Use the 'merge' option (not the default 'squash') to merge the PR (B) directly into the main branch.
  - By merging the PR (B) directly to main, you bypass any changes that might currently exist on the stage branch.