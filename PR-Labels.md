## Labels

### Required Labels

Every PR MUST have one of these 4 labels:

**verified** = it's been tested by someone (that isn't the PR requestor)

**trivial** = small and uncomplicated adjustments, which should still be tested but can be included easier in a stage batch

**needs-verification** = this PR needs to be tested before getting merged

**zero-impact** = Purely technical change (Unit tests, Github Actions, automation, etc. - NO consumer facing CSS/JS/Code)

### Extra Labels
**Ready for Stage** = this PR has been looked at approved by PM, design, GWP, etc. It is also verified and has 2 code reviews. This NEEDS to be applied to get merged to stage and production after ALL checks and reviews have passed.

**high priority** = this PR needs to have a corresponding Jira ticket with the priority of Blocker, Critical or Major. It can also be a engineering dependency that will postpone other developments

### Communication Labels

There are 3 labels that will trigger emails that contain the PR title and description.

**new-feature** = Anytime a new block, tool or feature is being submitted this label should be used. This label will trigger a milo email announcing the addition of the feature.  This email is sent to devs, authors and PMs so it is suggested that the beginning of the PR description describes in non-dev-speak what the feature is all about.  Email is sent to Grp-Milo-Release.

In addition please have some sample/testing docs available outlining basic enhancements and any authoring details needed. This will be used to update the sidekick block library and provide authoring documentation to the authoring community. If you have questions related to this please reach out to the Milo Core team members.

**high-impact** = Any change that all Milo consumers should be aware of.  E.g: breaking changes or a new feature that requires client setup.  This will send an email to Grp-Milo-Dev.  Any instructions of what consumers need to do should be included in the PR description.

### Other labels

**run-nala** = run automated regression tests

**@block-name** = run automated tests that strictly effect a particular block or feature, i.e. '@marquee'

**do not merge** = branch should not be merged 

## When to use

You need to have either verified or trivial to be able to merge.

Don't add the **new-feature** label unless you want to send an email to a lot of people and you know your grammar is top notch. 
* **new-feature** should be added for any feature enhancements or new blocks. See details above about what's needed when adding the **new-feature** label.

Add run-nala any time you would like to run the test automation for regression. If you have updated a specific type of block, you can add specific labels as well that allow to just select those tests instead of running all of them. For example, if you made an update to the marquee block in a PR, you would choose both the 'run-nala' label and the '@marquee' label. Then only the marquee tests would run.

**do not merge**
If you have a PR that needs just a bit of time due to feedback, the Do Not Merge label can be used to indicate that.  This label should only be used for a day or two max though.

## Project / Component Labels

In general project labels should not be created unless it's a very big task. Examples are Commerce & Gnav.

Please do not create a label for a specific block or small feature, we want to keep the label list short. As long as the dev includes the block name in the title or description, we can easily filter the PRs with a text search.