## Process Overview
The current process is to create a `batch` of PRs that get placed into a Release PR from Stage to Main. Essentially, the process is merging select PRs into the Stage branch, and then following steps to create a Release PR from Stage into Main. Certain PRs in the queue get precedence to be placed into a batch first. Once the Release PR is created there are specific steps for adding labels and communication. There is still active discussion surrounding a few topics such as the maximum number of PRs in a release batch, and the usage of `trivial` and `zero-impact` labels and how those modify the process. 

The steps are as follows:
1. Check that there are no PRs merged into the Stage branch
2. Select PR(s) to be merged
3. Merge PR(s) to Stage
4. Create Release PR Stage -> Main
5. Merge Release PR to Main

## Check that there are no PRs merged into the Stage branch
* check that there is not a current release batch PR entitled `[Release] Stage to Main`
* compare Stage to Main to see if there are PRs already merged into Stage

## Select PR(s) to be merged
* filter by the 'Ready for Stage' label
* check for items labeled `high priority` and prioritize those getting into the batch. see [High Priority label](#high-priority-label)
* sort asc by creation date and select the oldest PRs first for the Release batch

### PRs with failing checks
Remove the `Ready for Stage` label and link to this [discussion](https://github.com/orgs/adobecom/discussions/997) to educate the PR initiator on how to get all checks passing. PRs with failing checks are not qualified for merging. If the PR initiator has a response to the PR failing checks, please discuss with them in #milo-stage or during Office Hours and document in a comment on the PR. 

## Merge PR(s) to Stage
* when merging a PR into Stage, use the 'Squash' option
<img width="313" alt="image" src="https://github.com/adobecom/milo/assets/6617234/0f30c44e-c025-44e4-95cf-f5dbb26a550e">

## Create Release PR Stage -> Main
### PR Format
* title: [Release] Stage to Main
* body: A list linking to each PR in the batch
### Labels
* if it is only a single PR in the batch and the PR had the label 'new-feature', please add that label to the release PR
* if all feature PRs had the label 'trivial', please add that label to the release PR (see [trivial and zero impact](#trivial-and-zero-impact))
* add the 'run-nala' label to the PR so our automatic integration tests are run 
* if all the checks are passing, add the 'Ready for Main' label
### Reviewers
* add all the Sign-Off Teams (SOTs) as reviewers. There have been exceptions but currently we want to keep the process the same for all release PRs. see [trivial and zero impact](#trivial-and-zero-impact)
** in the review drop down, search by `sot` and add the 5 teams found there (miq/homepage/bacom/document cloud/creative cloud)
### Communication
* communicate that the next batch is ready for sign off in #milo-sots and/or #milo-stage

## Merge Release PR to Main
* when merging, use 'Merge Commit' option
<img width="345" alt="image" src="https://github.com/adobecom/milo/assets/6617234/d7714a74-79dc-4380-9b2c-baef473c365e">

## Additional Important Information
### PR Limits
Each merge from stage -> main can contain a maximum of 3 PRs. (This is a flexible arbitrarily decided number, that's up for [discussions](https://github.com/orgs/adobecom/discussions) and we can increase or decrease this given good arguments and community agreement). In reality we've been doing as many as the MPoC feels comfortable with, capping around 6-8 total.

Any `zero-impact` PR can be included on top of the 3-6 PRs per stage -> main sync.

### High Priority Label
The _high priority_ label takes precedence when deciding which PRs to merge. Every _high priority_ PR needs a reasonable explanation on why it is _high priority_ and gets merged before the other PRs. (Is it a blocker? Is it a major bug? Is there an important deadline?)

### Trivial and Zero Impact Label
There needs to be additional discussion about the process surrounding the trivial and zero-impact labels. At the current moment, the desire is to still have SOTs review Release batches only comprised of these PRs as it ensures consistency of practices and could help prevent unforeseen issues. 

### Stage is out of sync with main
If Stage is out of sync with Main it is often because the main branch has a commit which the stage branch doesn't. It can be because someone squashed and merged stage to main, which creates a new squashed commit on main, but with no reference to the stage branch. It can be because changes were made directly to main which were not made to stage (this should technically never happen, but it has).
Whatever the reason, the way to resolve this desync is by doing the following: 
1. Pull both stage & main
2. Create a new branch from stage called `main-to-stage-sync`
3. Merge the main branch into the `main-to-stage-sync` branch
4. Create a PR to get this merged to stage. Here it is **extremely important**, that the merge is not squash merged into stage. It must be normally merged. This is because you're creating a new bundled commit when you squash and losing the reference to the commit hash/es on main that stage needs to see. Otherwise the stage branch won't have a way to know that it has all the commits from main.   
