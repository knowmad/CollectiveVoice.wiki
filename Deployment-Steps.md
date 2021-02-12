Steps for deploying new versioning. 

_NB: This work should be done on the develop branch then merged back to main._

1. Update version
    - CV.lib (line 10 and line ~194)
    - README.md
    - Changes


2. Update copyright dates
    - CV.lib
    - README.md

3. Commit edits

4. Merge to main - `git merge --no-ff -m "Bumped version number to 1.0.4" develop`

5. Tag - `git tag -a v1.0.4 -m "my version 1.0.4"`
