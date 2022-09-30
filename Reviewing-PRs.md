## Non-code related things to check when reviewing PRs.

1. Is the block name intuitive for authors?
2. Are the variant names intuitive for authors? How do they map to Consonant?
3. Is the solution correctly using areas of concern: page, sections, blocks?
4. Templates should never modify any DOM inside blocks.
5. Blocks should never modify anything outside their own context.
6. Should the block be an auto-block / link-block?
7. Is the authoring brittle or unintuitive?
8. Is the performance expected to be bad (i.e. embedding an outside service) or is the block expected to be performant and cause no performance regressions?