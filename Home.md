## Publish and Release a new Release Branch
1. Create a new release branch `release/vX.Y.Z`
2. `lerna version --no-git-tag-version X.Y.Z`
   * When asked are you sure you want to create these versions, say yes.
3. Push your changes back up.
4. `npm login --registry=https://npm.pkg.github.com`
4. `git checkout main`
5. `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
6. `git push` -- to push main
7. [TO BE AUTOMATED] `lerna publish --force-publish --no-push --yes from-package`
8. [TO BE AUTOMATED] `hub release create -t main vX.Y.Z -m "vX.Y.Z Release"`
9. `git checkout develop`
10. `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
11. `git push` 
