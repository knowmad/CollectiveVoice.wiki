Steps for deploying new versioning. 

_NB: This work should be done on the develop branch then merged back to main._

1. Checkout `develop` branch

2. Update version
    - CV.lib (line 12 and line ~244)
    - Changes


3. Update copyright dates (on change of year)
    - CV.lib
    - README.md

4. Commit edits
    - `git commit -m'Prepare for new release'`

5. Merge to main
    - `git checkout main`
    - `git merge --no-ff --no-commit -m "Release version 1.x.x" develop`

6. Review the changes then commit
    - `git commit`

7. Tag the commit - `git tag v1.x.x`

8. Push tag to remote - `git push --follow-tags`

9. Create a release on github -> https://github.com/knowmad/CollectiveVoice/releases
    - click "Draft New Release"
    - set 'Tag version' to same as above, e.g., 'v1.x.x'
    - create a 'Release title' that summarizes the release
    - add notes from `Changes` files to the description of the release