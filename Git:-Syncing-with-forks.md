not ready yet:

### Moving from Savannah wget to wget2 repository

### Syncing Savannah 'wget2' repository with forks (e.g. on Github)
- git clone git://git.savannah.gnu.org/wget/wget2.git
- cd wget2
- git add remote darnir https://github.com/darnir/wget2
- Update all branches regularly with 'git pull --all'

- Fast-forward merge darnir/new-feature into master:
  - git merge --ff-only darnir/new-feature
  - git push
  - git push rockdaboot wget2
- If out-of-sync (Fast-Forward not possible) and you want to avoid the 'merge commit':
  - git checkout darnir/new-feature
  - git format-patch HEAD~3
  - git checkout master
  - git am <created patch files>
  - git push
  - git push rockdaboot wget2
