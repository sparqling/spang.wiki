### URLs
The following URLs are redirected:
* https://purl.org/spang => https://spang.dbcls.jp
* https://purl.org/net/spang => https://spang.dbcls.jp
* https://purl.org/net/spang/library/ (partial) => https://spang.dbcls.jp/library/

### Maintenance
* `$ n.run browserify` & `$ up`
* Edit files
  * `web/library.html` (change commit ID)
* `$ addweb/library.html`
* `$ g.commit Update version`
* `$ n.version.patch` & `$ push`

### Issues
* docs/contents/command.md をアップデートする。
  * 情報が古く、`--prefix`とかも残っている
* lib/sarch_db_name.js の先頭行のrequire()にconstを付けたら、動かなくなった。
* aliasの利用がかなり便利であることが分かってきた.
  * 問題は、スクリプトの中でspangを呼び出すと、~/.spang/alias の場所が認識できなくなり、エイリアスが使えないこと.
* パラメータ置換だけなら、実は構文解析は必要ないのではないか。`${hoge}`をMustashで置換すれば。
  * 構文解析が必要なのは、formatterと、あと関数は置換とか。