1. Consider, which changes (aka commits) you want to release into master.
2. Determine the new version number, following [semantic versioning](http://semver.org) spec.
3. Move the relevant commits into a new branch `release/releases-x.x.x`
4. Ensure, all version numbers are up-to-date
  1. Be sure the API version is correct (new hooks shouldn't be added to already existing API versions)
  2. Update the version number in `package.json` (and elsewhere?)
5. Create a new entry in the changelog, documenting all changes.
5. Push `release/releases-x.x.x` to github
6. Open a pull request from `release/releases-x.x.x` to `master`
7. Once the pull request is merged into master, tag the the merge commit with `x.x.x`
8. Create a new windows build
  1. Run `bin/buildForWindows.sh`
  2. Name the resulting zip file: `etherpad-lite-win-x.x.x-<git-sha>.zip`
  3. Upload the file on github (https://github.com/Pita/etherpad-lite/downloads)
9. Put up some notices on relevant sites, announcing the new release as well as possibly critical changes it introduces.