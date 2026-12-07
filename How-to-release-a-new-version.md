The process for maintainers.

Search the Git history for commits beginning with "Prepare" for examples. (Example minor release [Prepare v1.15](https://github.com/tmewett/BrogueCE/commit/2f4c18bb48e242d2a9221c3fd8c0f84fcceed526) and patch release [Prepare v1.15.1](https://github.com/tmewett/BrogueCE/commit/1ba4240b7a928ddf0ffb772717bf1d433cd63804))

1.  Try to give any downstreams (Web, iPad) a heads-up in advance.
1.  Ensure 'release' and 'master' branches are clean of local changes.
1.  Ensure 'release' and 'master' branches are up-to-date with the remote.
    - git fetch origin
    - git checkout release && git pull -r
    - git checkout master && git pull -r
1.  If minor-level version (changing Y in X.Y.Z):
    1.  Merge 'release' into 'master'.
        - git checkout master
        - git pull origin master
        - git merge --no-ff release
        - Fix merge conflicts
        - git push origin master
    1.  Remove all uses of `BROGUE_VERSION_ATLEAST`.
        - grep -Ir BROGUE_VERSION_ATLEAST .
1.  Reset the 'gha-build' branch to 'release' and check out 'gha-build'. (Our GitHub Actions are configured to always build the 'gha-build' in release mode, so this is how we'll get the release builds.)
    - git fetch origin
    - git checkout -B gha-build origin/release
    - git push --force-with-lease origin gha-build
1.  Update version numbers in:
    - Rogue.h
    - Info.plist
    - the variants Globals files; each should be incremented with the same policy as the Brogue main mode
    - the seed catalog preamble in SeedCatalog.c, if the dungeon contents (items or machines) have changed
1.  If minor-level version: Delete test recordings in `test/`.
1.  Add an entry to the top of `CHANGELOG.md` containing the current change files in `changes/`. Look at previous entries and try to follow the format closely. You can run `tools/bullet-points changes/*.md` to process the files into a bulleted list to get you started.
1.  Delete the changes files
    - git rm changes/*.md
1.  Commit all above and push the 'gha-build' branch.
    - git add .
    - git commit -m "Prepare vX.Y.Z"
    - git push origin HEAD
1.  Download artifacts from gha-build Action. Test with `tools/gha-release` or equivalent.
    - https://github.com/tmewett/BrogueCE/actions
1.  Make version tag `vX.Y` or `vX.Y.Z`.
    - https://github.com/tmewett/BrogueCE/releases/new
1.  Merge 'gha-build' into 'release'.
    - git fetch origin
    - git checkout release
    - git pull origin release
    - git merge gha-build
    - git push origin release
1.  If minor-level version: merge 'master' into 'release'.
    - git fetch origin
    - git checkout release
    - git pull origin release
    - git merge master
    - git push origin release
1.  Push 'master', 'release', and the tag.
1.  [Make release on GitHub](https://github.com/tmewett/BrogueCE/releases/new).

        {summary}
        
        <details>
        <summary>Changes</summary>
        
        {changelog}
        
        </details>
1.  Post to /r/brogueforum. [Example v1.15 post](https://www.reddit.com/r/brogueforum/comments/1r0ik6i/brogue_community_edition_115/) 

        Adventurers,

        An update for Brogue CE is now available!

        [Download for Windows, Mac, and Linux](https://github.com/tmewett/BrogueCE/releases)
        
        {summary}
        
        {changelog}
1.  Post to roguelikes Discord.
1.  If minor-level version: cross-post to /r/roguelikes.
1.  Add a new entry to the table on [the wiki](https://brogue.wiki/wiki/Main_Page).
