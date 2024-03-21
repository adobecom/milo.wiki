## Check there is no PR in Stage branch
* check for 'Ready for Main' labeled PRs
* check if Stage is not ahead of Main

## Select PR to be merged
* filter by 'Ready for Stage' label
* sort asc by creation date

## PRs with failing checks
Remove the `Ready for Stage` label and link to this [discussion](https://github.com/orgs/adobecom/discussions/997) to educate the PR initiator on how to get all checks passing. PRs with failing checks are not qualified for being merged.

## Merge PR to Stage
* when merging, use 'Squash' option
<img width="313" alt="image" src="https://github.com/adobecom/milo/assets/6617234/0f30c44e-c025-44e4-95cf-f5dbb26a550e">


## Create PR Stage -> Main
* if the feature PR had the label 'new-feature', please add the same on the release PR (Stage -> Main)
* if the feature PR had the label 'trivial', Stage -> Main PR can be merged without SOT approves
* add the 'run-nala' label to the PR so our automatic integration tests are run. 
* if all the checks are passing, add the 'Ready for Main' label

## Merge PR to Main
* when merging, use 'Merge Commit' option
<img width="345" alt="image" src="https://github.com/adobecom/milo/assets/6617234/d7714a74-79dc-4380-9b2c-baef473c365e">

## PR Limits
Each merge from stage -> main can contain a maximum of 3 PRs. (This is a flexible arbitrarily decided number, that's up for [discussions](https://github.com/orgs/adobecom/discussions) and we can increase or decrease this given good arguments and community agreement). In reality we've been doing as many as the MPoC feels comfortable with.

Any zero-impact PR can be included on top of the 3 PRs per stage -> main sync.

## High Priority Label
The _high priority_ label takes precedence when deciding which PRs to merge. Every _high priority_ PR needs a reasonable explanation on why it is _high priority_ and gets merged faster than other PRs. (Is it a blocker? Is it a major bug? Is there an important deadline?)

## Stage is out of sync with main
This has happened before and is often because the main branch has a commit which the stage branch doesn't. It can be because someone squashed and merged stage to main, which creates a new squashed commit on main, but with no reference to the stage branch. It can be because changes were made directly to main which were not made to stage (this should technically never happen, but it has).
Whatever the reason, the way to resolve this desync is by doing the following: 
1. Pull both stage & main
2. Create a new branch from stage. Let's call it main-to-stage-sync
3. Merge the main branch into the main-to-stage-sync branch
4. Create a PR to get this merged to stage. Here it is **extremely important**, that the merge is not squash merged into stage. It must be normally merged. This is because you're creating a new bundled commit when you squash and losing the reference to the commit hash/es on main that stage needs to see. Otherwise the stage branch won't have a way to know that it has all the commits from main.   
