# **Hours of Operation** 
Pull Request should only be merged into the **main** branch during these hours.

|**Time Zone**|**Opens**|**Closes**|
| :- | :- | :- |
|India - **IST**|Monday, 9am |Friday, 4:30am|
|Basel - **CET**|Monday, 4:30am|Friday, 12am|
|San Jose - **PST**|Sunday, 8:30pm|Thursday, 3pm|
# **Communications** 
🚨 For the latest changes to MILO Stage Process please see the [Office Hours Summary](https://wiki.corp.adobe.com/display/WP4/MILO+Stage+Office+Hours).

Most of the comms will happen in slack. 

#milo-stage
This is where general conversation and news will be shared. This is specific to items on the stage branch or that need to be.

#milo-sots
This is where the MPoC will alert the SOTs the give feedback on a release to prod.

#milo-point-of-contact
This is where MPoCs go to hand over operations when their shifts end. 

#milo-dev
This is where general conversation happens for non-stage affairs. 
# **Pull Request to Stage Branch** 
This process is the [same](https://github.com/orgs/adobecom/discussions/997) as its always been (when we went straight to main) with a few extra steps. 
Simply raising the PR doesn't mean it's on track to be merge into the **stage** branch. 
For a PR to be merged into **stage** the follow must happen:

- All checks have passed. 
  - If a check is unable to pass a comment needs to be made in the PR explaining why. 
- Stakeholders (PMs, Designers, Collaborating teams, etc.) have approved the feature, fix, etc. when applicable use the feature branch for this.
- The PR has been verified and the "verified" label is applied.
- The "Ready for Stage" label is applied.
- IF it's a potential feature [breaking changes](https://github.com/adobecom/milo/wiki/Breaking-changes) add the "high-impact" label.

Exceptions for a PR to be merged into **stage**:

- "zero impact" label is applied.
- "new-feature" label is applied.
- "trivial" label is applied.
- CSO.

*Only [MPoCs](https://github.com/orgs/adobecom/teams/mpoc) and [Admins](https://github.com/orgs/adobecom/teams/admins) are permitted to merge PRs into **stage**.* Please do not abuse this 🙏🏾

Once the PR is marked as ready to be merged it will be placed in a first in/first out (FIFO) queue. From here it will be merged into **stage**. 
We are currently allow around a maximum 4 PRs to be merged into stage at any given time. These PRs should have no over lapping code to make reverting painless when needed. 
PRs are not permitted to stay stage for more than 24 hours. After 24 hours it will be removed and sent to the back of the queue. This is why it's important PRs on stage are truly ready!
When a PR is merge into **stage** it is consider finished in most scenarios. From this point the SOTs will simply confirm it's not breaking their sites and approve it move on to production. 


Example PR into [**stage**](https://github.com/adobecom/milo/pull/1952). 
In this example you can see 1 check failed and a reason given. 

# **Pull Request to Main Branch** 
When a Pull Request is raised against **main** the follow must happen:

- The "Ready for Main" label is applied.
- the "run-nala" label is applied
- All SOTs are assigned to it. 
- The description should list all the PRs included in the batch.
- Do **NOT** add the "needs-verification" label, it's redundant. 

Pull Request should only be merged into the **main** branch after sign off has been given from at least 4 out of the 5 the Sign-Off Teams (SOTs). 
SOTs will add their respective sign-off labels to signal they are happy with the release to go live. They may also approve the PR, but the SOT label is the true signifier.

Once the "Ready for Main" is merged the process will begin again. 

Example PR into [**main**](https://github.com/adobecom/milo/pull/1994).
# [**MILO Point of Contact (MPoC)**](file:///C:/pages/viewpage.action?pageId=3096561529)
The MPoC is in charge of keep the process moving along smoothly. If you need assistance or have question they should be your first point of contact. 
Some task they handle are:

- Make a decision on which CSOs path will follow.
- Unblock the team with GitHub related messes.
- Remind the SOTs to get the reviews of the PRs into **main**  done in a timely manner.
- Remind the broader team to get their regular PRs done.

More on their roles, responsibilities and **schedule** can be found [here](https://github.com/adobecom/milo/wiki/MILO-Point-of-Contact-(MPoC)). 
A full list of MPoCs can be found [here](https://github.com/adobecom/milo/wiki/MILO-Point-of-Contact-(MPoC)#milopointofcontact(mpoc)-personnel).
There is a MPoC for the 3 major time zones. (IST, CET and PST)

[MPoC Wiki](https://github.com/adobecom/milo/wiki/MILO-Point-of-Contact-(MPoC))

[MPoc Handbook](https://github.com/adobecom/milo/wiki/MPoC-Handbook)

# **Sign-Off Teams**
Sign-Off teams are responsible for approving PRs before they are merged from **stage** to **main**. 
Their only focus is confirming that the new changes don't break their site. Any other questions about the feature, it's usage, etc should have been addressed before the merge. 

|**Team**|**IST Contact**|**Euro Contact**|**US Contact**|
| :-: | :-: | :-: | :-: |
|BAcom|||[Dennis Li](file:///C:/display/~denli) |
|Creative Cloud|[Sigadam Venkata Ramesh](file:///C:/display/~venkatas) <br>Backup Contacts are ([Aishwarya Mathuria](file:///C:/display/~mathuria) , [Suhani Jain](file:///C:/display/~suhjain) & [Amit Sarangi](file:///C:/display/~sarangi) )||[Ruchika Sinha](file:///C:/display/~tek10248) |
|Doc Cloud||[Nadiia Sokolova](file:///C:/display/~cod41013) |[John Fernandez](file:///C:/display/~rea71768) |
|Homepage||[Ilyas Stephane Turkben](file:///C:/display/~tuerkben) |[Sean Choi](file:///C:/display/~seanchoi)|
|MILO Intent Quizzes|||[Jacky Sun](file:///C:/display/~xiasun) [Josias Vargas](file:///C:/display/~ste24265) |
# **Managing PR Queue** 
PRs will be merged based on their priority, the priority is set on the Jira ticket. 
If a PR is a blocker or critical the "high-priority" label should be added to make sure it is pushed to the top of the queue. 
After priority is consider PRs will be merge using the FIFO system. 
***Remember PRs are only considered for merge to stage if they have the "Ready for Stage" label. If this label isn't applied they'll be looked over.***
# **Scheduled Release**
If you have a release that has to go live at a specific time please work w/ the MPoC to coordinate.
Scheduled release will be treated as "high-priority". 
# **CSOs**
There are normally 2 tracks when it comes to CSOs. **New introduced** or **existing**. 
Below is a matrix which shows how the MPoC will deal with either track.

|milo**emergency**matrix|**Stage**|**Prod**|
| :- | :- | :- |
|**Newly introduced**|Revert offending PR|Revert offending PR|
|**Existing**|<p>Revert the active PR on stage **OR** Sync stage it with prod</p><p>**THEN**</p><p>Merge PR with CSO fix</p>|Merge PR with CSO fix after it’s gone through the process with effected SOTs.|

The MPoC schedule tries to follow the MWP On-Call one. 
If the MPoC isn't the on-call resource they should expect to be called to action if there's a CSO durning their shift. 
