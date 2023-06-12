The following URLs are redirected:
* https://purl.org/net/spang
* https://purl.org/net/spang/library/ (partial)
* https://purl.org/spang

### Memo for repository maintenance
* `$ n.run browserify` & `$ up`
* Edit files
  * `web/library.html` (change commit ID)
* `$ addweb/library.html`
* `$ g.commit Update version`
* `$ n.version.patch` & `$ push`

### Issues
* docs/contents/command.md が古く、--prefixとかも残っている.
* lib/sarch_db_name.js の先頭行のrequire()にconstを付けると、なぜか動かなくなる.
