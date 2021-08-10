Releasing:
1. Create a new release branch `release/vX.Y.Z`
2. `lerna version --no-git-tag-version X.Y.Z`
   * When asked are you sure you want to create these versions, say yes.
3. Push your changes back up.
4. `npm login --registry=https://npm.pkg.github.com`
4. `git checkout main`
5. `git merge --no-ff release/v0.2.0 -m "Merging release v0.2.0"
6. `lerna publish --force-publish --no-push --yes from-package`
7. ``
