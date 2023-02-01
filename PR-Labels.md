## Labels

**release** = we send a release email using your PR title & body.

**verified** = it's been tested by someone (that isn't the PR requestor)

**trivial** = no one needs to test this

**run-nala** = run automated regression tests
**@block-name** = run automated tests that strictly effect a particular block or feature, i.e. '@marquee'

**do-not-merge** = branch should not be merged 

## When to use

You need to have either verified or trivial to be able to merge.

Don't add the release label unless you want to send an email to a lot of people and you know your grammar is top notch.

If you've added a new feature then generally the release label should be added. If it is just a bug fix or hot-fix then no release label.

Add run-nala any time you would like to run the test automation for regression. If you have updated a specific type of block, you can add specific labels as well that allow to just select those tests instead of running all of them. For example, if you made an update to the marquee block in a PR, you would choose both the 'run-nala' label and the '@marquee' label. Then only the marquee tests would run.

**do-not-merge**
If you have a PR that needs just a bit of time due to feedback, the Do Not Merge label can be used to indicate that.  This label should only be used for a day or two max though.