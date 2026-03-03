A guideline on how to get your changes to production for emergencies.

### CSO

#### Check the latest "Stage to Main" PR and identify the PR that caused the CSO
<img width="699" alt="Screenshot 2025-03-21 at 11 56 08" src="https://github.com/user-attachments/assets/f0f42d43-aff9-4e2a-b637-2735fe898fc8" />

#### At the bottom of that offending PR, you'll find a 'revert' button
<img width="940" alt="Screenshot 2025-03-21 at 11 57 52" src="https://github.com/user-attachments/assets/fc56e0a4-9185-40f4-9628-17bc5f01c09c" />

#### Open a Pull Request
  - Create two separate pull requests: one targeting the stage branch (A) and another targeting the main branch (B) with the same set of changes.
  - This ensures that the same changes are proposed to both branches simultaneously.

<img width="500" alt="Screenshot 2025-03-21 at 12 00 10" src="https://github.com/user-attachments/assets/46894ba8-62f7-4e50-866b-00707b17162e" /> 
<br> <img width="611" alt="Screenshot 2025-03-21 at 12 02 01" src="https://github.com/user-attachments/assets/54087791-4951-4a73-bd8a-386fd7e94af2" /> 
<br> <img width="610" alt="Screenshot 2025-03-21 at 12 02 12" src="https://github.com/user-attachments/assets/070fd0ea-cfb4-451c-86a6-1afd3c6ab762" />

#### Get QE Approvals
  - Secure QE approval for both pull requests (A, B) to ensure they can be merged into the stage and main branches.
  - The PR should contain a "Ready for Stage" or "Ready for Main" label.
#### Merge into Stage for Testing
  - Once you have QE approval, merge the PR (A) into the stage branch ('squash'). This step is solely for testing purposes and branch parity.
  - Note: You will not merge the entire stage branch into main.
#### Merge Directly to Main
  - Use the 'merge' option (not the default 'squash') to merge the PR (B) directly into the main branch.
  - By merging the PR (B) directly to main, you bypass any changes that might currently exist on the stage branch.





--- 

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