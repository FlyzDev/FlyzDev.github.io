# FlyzDev.github.io
Compatibility mirror for published FixtureKit documentation and downloads

`fixturekit/` is a copy of `docs/` in [Flyziken/fixturekit](https://github.com/Flyziken/fixturekit), served at https://flyzdev.github.io/fixturekit/. That address is the one the pages name as canonical. Do not edit the copy here; change the source and let it be mirrored.

`.github/workflows/sync-fixturekit.yml` runs once a day and on demand. When the copy differs from the source it pushes the branch `sync/fixturekit` and opens a pull request; merging that pull request publishes the update. The job uses no secret.

- Opening the pull request needs the repository setting "Allow GitHub Actions to create and approve pull requests". With the setting off the job still pushes the branch, then fails with a link to open the pull request by hand.
- GitHub pauses scheduled workflows in a repository with no activity for 60 days. Run the workflow by hand or re-enable it if that happens.
