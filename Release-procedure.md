1. Consider, which changes (aka commits) you want to release into master.
2. Determine the new version number, following [semantic versioning](http://semver.org) spec.
3. Move the relevant commits into a new branch `release/releases-x.x.x`
4. Ensure, all version numbers a up-to-date
  1. Be sure the API version is correct (new hooks shouldn't be added to already existing API versions)
  2. Update the version number in `package.json` (and elsewhere?)
5. Push `release/releases-x.x.x` to github
6. Open a pull request from `release/releases-x.x.x` to `master`