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
# **Pull Request to Stage & Main Branch** 
Please carefully read those two discussions to get started: https://github.com/orgs/adobecom/discussions/2206 & https://github.com/orgs/adobecom/discussions/997

# **Pull Request to Main Branch** 
Pull Request should only be merged into the **main** branch after sign off has been given from at least 4 out of the 5 the Sign-Off Teams (SOTs). 
SOTs will add their respective sign-off labels to signal they are happy with the release to go live.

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
