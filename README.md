# go.pachydermindustries.com

Link files for the CutCast app (Pachyderm Industries). A texted plan or decision carries a link such as
`https://go.pachydermindustries.com/t#CODE`; on a phone with CutCast the link opens the app directly.

- `.well-known/assetlinks.json`: lets Android open these links in CutCast (debug signing key now; add the release key before the store release).
- `t.html`: shown only when CutCast is not installed or the link did not open it. It shows the code so it can be pasted into CutCast.

The code after `#` is never sent to this site: browsers keep it on the phone. The page has no scripts from anywhere else and no tracking.
