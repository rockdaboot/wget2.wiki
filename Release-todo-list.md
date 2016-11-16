- Increase/set version numbers (wget2 and libwget) in configure.ac
- Update NEWS
- make distcheck
- tag repo
```
git commit -a -m "Release Vx.y.z
git tag -s -m "Releasev Vx.y.z" wget2-x.y.z
git push --follow-tags
```
   - [ ] Update on-line manual.
   - [ ] Upload triplet to ftp-upload.gnu.org/incoming/ftp or /incoming/alpha
   - [ ] Send announcement to bug-foo@gnu.org
   - [ ] Send announcement to help-foo@gnu.org
   - [ ] Send announcement to info-gnu@gnu.org
   - [ ] Send announcement to coordinator@translationproject.org
   - [ ] Publish announcement in the savannah news.
   - [ ] Update the FSD entry.
   - [ ] Create release in freecode (freshmeat).
