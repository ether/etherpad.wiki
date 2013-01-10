1. Consider, which changes (aka commits) you want to release into master ([This commit comparison view](https://github.com/ether/etherpad-lite/compare/master...develop) is quite useful)
2. Determine the new version number, following [semantic versioning](http://semver.org) spec.
3. Move the relevant commits into a new branch `release/releases-x.x.x` [using this git flow technique] (http://mclear.co.uk/2012/10/03/using-git-flow-to-release-new-version/)
4. Ensure, all version numbers are up-to-date
  1. Be sure the API version is correct (new endpoints shouldn't be added to already existing API versions)
  2. Update the version number in `package.json` (and elsewhere?)
5. Create a new entry in the changelog, documenting all changes.
6. Push `release/releases-x.x.x` to github
7. Open a pull request from `release/releases-x.x.x` to `master`
8. Once the pull request is merged into master, tag the the merge commit with `x.x.x`
9. Create a new windows build
  1. Run `bin/buildForWindows.sh`
  2. Name the resulting zip file: `etherpad-lite-win-x.x.x-<git-sha>.zip`
  3. Ask John McLear to upload the file to beta.etherpad.org (https://github.com/ether/etherpad-lite/downloads) *Temporary until we can find a better solution
10. Update the docs
  1. Build the docs with `make docs`
  2. Put the contents of `out/doc/` into a new directory `doc/vX.X.X/` inside [ether.github.com](https://github.com/ether/ether.github.com)
11. Adjust all links on [ether.github.com](https://github.com/ether/ether.github.com)
  1. Update the version numbers on all download buttons
  2. Update the documentation link (version number in url and text) on the website 
12. Push [ether.github.com](https://github.com/ether/ether.github.com) to github
13. Put up some notices on relevant sites, announcing the new release as well as possibly critical changes it introduces.
14. Pull master branch over develop
15. Update the beta.etherpad.org instance using git pull

Note that steps 9.3 and 14 are for Etherpad Site Admins