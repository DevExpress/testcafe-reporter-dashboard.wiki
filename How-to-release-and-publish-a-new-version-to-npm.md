0. Let the Team Lead know
1. Refresh master locally
2. Update version in package.json and package-lock.json (e.g. `v0.2.6-rc.1`) and commit it.
3. Add new tag with version number (e.g. `v0.2.6-rc.1`). For example, via GitHub:
* Releases -> Draft new release
* Type version number to the title textbox and create a tag via the `Choose a tag` drop-down box
* Check "This is a pre-release" if need
* Click "Publish release"

4. Fetch from upstream. Make sure that the current branch is master and a new tag exists.
5. Log in to npm. If you are not in the DevExpress organization, ask TeamLead
6. Launch the `npm run publish-please` command. Note that running this script with Yarn (`yarn run publish-please`) does not seem to work as you can't authenticate to npm properly this way.
