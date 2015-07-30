The central MMT repository is https://svn.kwarc.info/repos/MMT. Therefore all changes you make must be eventually committed to this SVN repository. The easiest way to do this is simply using `svn`.

This github repository is essentially a mirror of our SVN repository and you are supposed to never push directly to any of the branches `mirror-svn`, `gh-pages` and the current default branch named `stable`. (There is no branch `master`.)

The branch `mirror-svn` is automatically kept in-sync with our SVN repository via a post-commit hook. The number of commits in this branch is (supposed to be) the number of svn revisions. (If something goes wrong, it needs to be reset.)

The branch `gh-pages` is also trigged by the same svn post-commit hook. Compared to `mirror-svn` `gh-pages` should (in most cases) have an additional commit with all the changes created by `(cd src; sbt deploy; sbt apidoc)`. Therefore our `gh-pages` provides up-to-date jars and API documentation.

Since compilation takes some time the branch `gh-pages` will be updated a couple of minutes later than `mirror-svn`. Furthermore, the branch `gh-pages` will always be completely rewritten by a forced push to replace out-dated jars and documentation with up-to-date versions. The branch `gh-pages` is supposed to be read-only for browsing. If compilation fails for a commit the branch `gh-pages` will not change until a next commit (to SVN) makes compilation succeed again.

The default branch `stable` merely limbs behind the branch `mirror-svn`. It provides the jars and documentation of the SVN repository that is considered to be stable. The sources in this branch should always be compilable. From time to time the `stable` branch can be advanced to `mirrors-svn` branch by:

```
git fetch
git checkout stable
git merge --ff-only mirror-svn
git push
```

Check for travis build errors of `mirror-svn` and ensure that your local branches are up-to-date with the remote origin. Since svn only keeps a linear history, pulling the branches `stable` or `mirror-svn` should be done using `git pull --ff-only`.

### Development using git instead of svn

You are free to create and work with (any amount) of other branches, but you are never supposed to push to the remote branch `mirror-svn`. You need to get your changes into the SVN repository via a git-svn-clone created by `git svn clone https://svn.kwarc.info/repos/MMT`. The first time this operation takes quite a while, but ones it is there, pulling in further changes is done using:

```
git svn fetch
git svn rebase
```

Let us assume your git-svn-clone (with a master branch) is located at `/tmp/MMT` and your local git-clone (with branch `mirror-svn`) at `$HOME/MMT`. To be able to move your git-commits into the git-svn-clone you need to add your local git repository as a remote to your git-svn-clone first:

```
cd /tmp/MMT
git remote add mine file://$HOME/MMT
```

Use `git config -l` to see if you have proper `remote.mine` entries.


 