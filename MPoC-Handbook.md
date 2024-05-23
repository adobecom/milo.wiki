## Process Overview
The current process is to create a `batch` of PRs that get placed into a Release PR from Stage to Main. Essentially, the process is merging select PRs into the Stage branch, and then following steps to create a Release PR from Stage into Main. 

### PRs with failing checks
Remove the `Ready for Stage` label and link to this [discussion](https://github.com/orgs/adobecom/discussions/997) to educate the PR initiator on how to get all checks passing. PRs with failing checks are not qualified for merging.

## Merge Release PR to Main
* when merging, use 'Merge Commit' option
<img width="345" alt="image" src="https://github.com/adobecom/milo/assets/6617234/d7714a74-79dc-4380-9b2c-baef473c365e"> after 4 SOT sign offs have been added to a stage->main PR.

## CSOs
Due to the shipped automation MPoCs will only need to step in, in CSO cases and to merge to production. The [automation discussion](https://github.com/orgs/adobecom/discussions/2206) offers guidance on how to proceed during a CSO.