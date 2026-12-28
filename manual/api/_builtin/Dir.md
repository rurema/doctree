---
library: _builtin
include:
  - Enumerable
---
# class Dir < Object

ディレクトリの操作を行うためのクラスです。

## Class Methods

### def Dir.[](*pattern, base: nil, sort: true)                            -> [String]

ワイルドカードの展開を行い、パターンにマッチするファイル名を文字列の配列として返します。
flags を指定しない [m:Dir.glob] と同じです。パターンやワイルドカードの詳細は [m:Dir.glob] を参照してください。

- **param** `pattern` -- パターンを文字列で指定します。複数指定できます。

- **param** `base` -- [m:Dir.glob] の base と同じです。

- **param** `sort` -- [m:Dir.glob] の sort と同じです。

```ruby
p Dir["*"]           # => ["foo", "bar"]
p Dir["f*", "b*"]    # => ["foo", "bar"]
```

- **SEE** [m:Dir.glob]

### def Dir.glob(pattern, flags = 0, base: nil, sort: true)                -> [String]
### def Dir.glob(pattern, flags = 0, base: nil, sort: true) {|file| ...}   -> nil
### def Dir.glob(pattern, flags: 0, base: nil, sort: true)                 -> [String]
### def Dir.glob(pattern, flags: 0, base: nil, sort: true) {|file| ...}    -> nil

ワイルドカードの展開を行い、パターンにマッチするファイル名を文字列の配列として返します。
パターンにマッチするファイルがない場合は空の配列を返します。

ブロックが与えられたときはワイルドカードにマッチしたファイルを引数にそのブロックを 1 つずつ評価して nil を返します

- **param** `pattern` -- パターンを文字列か配列で指定します。
               配列を指定すると複数のパターンを指定できます。

- **param** `flags` -- [m:File.fnmatch] に指定できるフラグと同様のフラグを指定できます。
             このフラグを指定することでマッチの挙動を変更できます。
             キーワード引数 `flags:` でも指定できます。両方を指定した場合はキーワード引数が優先されます。

```ruby
p Dir.glob("*")                    #=> ["bar", "foo"]
#%since 3.1
p Dir.glob("*", File::FNM_DOTMATCH)  #=> [".", "bar", "foo"]
#%else
p Dir.glob("*", File::FNM_DOTMATCH)  #=> [".", "..", "bar", "foo"]
#%end
```

- **param** `base` -- カレントディレクトリの代わりに相対パスの基準にするベースディレクトリを指定します。
            指定した場合、結果の頭にはベースディレクトリはつかないので、絶対パスが必要な場合はベースディレクトリを追加する必要があるでしょう。
- **param** `sort` -- true ならワイルドカードや文字セット(鈎括弧)にマッチした結果をバイナリとして昇順にソートします。
            false を指定するとソートせず Ruby 2.7 までと同じ挙動になります。
            true の場合でも、配列で指定した複数のパターンや波括弧での順番は保存されます。

ワイルドカードには以下のものがあります。これらはバックスラッシュによりエスケープできます。ダブルクォートの文字列中では 2
重にエスケープする必要があることに注意してください。
ワイルドカードはデフォルトではファイル名の先頭の "." にマッチしません。

- **`*`**:
    空文字列を含む任意の文字列と一致します。
- **`?`**:
    任意の一文字と一致します。
- **`[ ]`**:
    鈎括弧内のいずれかの文字と一致します。- でつながれた文字は範囲を表します。鈎括弧の中の最初の文字が
    ^ である時には含まれない文字と一致します。
    ^ の代わりに ksh や POSIX shell のように ! も同じ意味で使えます。
- **`{ }`**:
    コンマで区切られた文字列の組合せに展開します。例えば、
    foo{a,b,c} は fooa, foob, fooc
    に展開されそれぞれに対してマッチ判定を行います。

    括弧は入れ子にできます。例えば、
    {foo,bar{foo,bar}} は foo, barfoo, barbar
    のそれぞれにマッチします。
- **`**/`**:
    ワイルドカード */ の0回以上の繰り返しを意味し、ディレクトリを再帰的にたどってマッチを行います。
    例えば,
    foo/**/bar は foo/bar, foo/*/bar,
    foo/*/*/bar ... (以下無限に続く)に対してそれぞれマッチ判定を行います。
#%since 4.1
- **`***/`**:
    `**/` と同じくディレクトリを再帰的にたどってマッチを行いますが、
    ディレクトリへのシンボリックリンクもたどります(`**/` はたどりません)。
    無限ループを避けるため、再帰でたどってきた途中のディレクトリ(祖先)を指すシンボリックリンクの中には入りません。
    そのリンク自身にはマッチします。
    同じディレクトリに別の経路で到達した場合は、それぞれ独立に探索します。

    `**/` と同じく、`***` がパスの 1 要素全体で後ろに `/` が続くときだけ再帰的になります。
    それ以外の `***` は `*` と同じです。
    例えば `***` は `*` と、`foo***/bar` は `foo*/bar` と同じです。
    Ruby 4.1 から使えます。[feature:17548]
#%end

  ```ruby
  # 一般的な例
  p Dir.glob("*")          # => ["foo", "bar", "baz"]
  p Dir.glob("./b*")       # => ["./bar", "./baz"]      先頭に "./" が付いている。
  p Dir.glob("*/")         # => ["foo/"]                ディレクトリのみにマッチする。
  p Dir.glob("wrong_name") # => []                      マッチしないと空の配列を返す。

  Dir.glob("b*") {|f| p f }

  # => "bar"
  #   "baz"

  # 複数のパターンを指定する例
  p Dir.glob(["f*", "b*"]) # => ["foo", "bar"]
  p Dir["f*", "b*"]        # => ["foo", "bar"]

  # ワイルドカードの例
  p Dir.glob("*")          # => ["foo", "bar"]
  p Dir.glob("fo?")        # => ["foo"]
  p Dir.glob("[^f]*")      # => ["bar"]
  p Dir.glob("{b,f}*")     # => ["bar", "foo"]

  # ベースディレクトリの例
  rbfiles = File.join("**", "*.rb")
  p Dir.glob(rbfiles)                 # => ["main.rb",
                                      #    "lib/song.rb",
                                      #    "lib/song/karaoke.rb"]
  p Dir.glob(rbfiles, base: "lib")    # => ["song.rb",
                                      #    "song/karaoke.rb"]
#%since 4.1

  # シンボリックリンクをたどる例(link は real へのシンボリックリンク)
  p Dir.glob("**/*.txt")   # => ["real/a.txt", "real/sub/b.txt"]
  p Dir.glob("***/*.txt")  # => ["link/a.txt", "link/sub/b.txt", "real/a.txt", "real/sub/b.txt"]
#%end
  ```

### def Dir.chdir           -> 0
### def Dir.chdir(path)     -> 0
### def Dir.chdir {|path| ... }          -> object
### def Dir.chdir(path) {|path| ... }    -> object

カレントディレクトリを path に変更します。

path を省略した場合、環境変数 HOME または LOGDIR
が設定されていればそのディレクトリに移動します。
カレントディレクトリの変更に成功すれば 0 を返します。

ブロックが指定された場合、カレントディレクトリの変更はブロックの実行中に限られます。ブロックの実行結果を返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
Dir.chdir("/var/spool/mail")
p Dir.pwd                    # => "/var/spool/mail"
Dir.chdir("/tmp") do
  p Dir.pwd                  # => "/tmp"
end 
p Dir.pwd                    # => "/var/spool/mail"

# ~ は展開されない
p Dir.chdir("~/.ssh")        # => Errno::ENOENT
```

#%since 3.3
- **SEE** [m:Dir.fchdir], [m:Dir#chdir]
#%end

#%since 3.3
### def Dir.fchdir(fd)    -> 0
### def Dir.fchdir(fd) { ... }    -> object

カレントディレクトリを、整数のファイルディスクリプタ fd が指すディレクトリに変更します。

ファイルディスクリプタを UNIX ソケット経由で渡したり子プロセスに渡したりする場合、[m:Dir.chdir] の代わりに fchdir を使うと TOCTOU (time-of-check to
time-of-use) 脆弱性を避けられます。

ブロックを指定しない場合、カレントディレクトリを fd の指すディレクトリに変更し、
0 を返します。

ブロックを指定した場合、カレントディレクトリの変更はブロックの実行中に限られます。
ブロックの実行結果を返します。

- **param** `fd` -- ディレクトリを指すファイルディスクリプタを整数で指定します。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
Dir.chdir("/var/spool/mail")
p Dir.pwd            # => "/var/spool/mail"

dir = Dir.new("/usr")
Dir.fchdir(dir.fileno)
p Dir.pwd            # => "/usr"
```

- **SEE** [m:Dir.chdir], [m:Dir#fileno], [m:Dir.for_fd]
#%end

### def Dir.chroot(path)    -> 0

ルートディレクトリを path に変更します。

スーパーユーザだけがルートディレクトリを変更できます。
ルートディレクトリの変更に成功すれば 0 を返します。
各プラットフォームのマニュアルの chroot の項も参照して下さい。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
p Dir.glob("*")   # => ["file1", "file2]
Dir.chroot("./")
p Dir.glob("/*")  # => ["/file1", "/file2]
```

- **SEE** <http://opengroup.org/onlinepubs/007908799/xsh/chroot.html>

#%since 4.1
### def Dir.delete(path, parents: false, ignore_non_empty: false)    -> 0
### def Dir.rmdir(path, parents: false, ignore_non_empty: false)     -> 0
### def Dir.unlink(path, parents: false, ignore_non_empty: false)    -> 0
#%else
### def Dir.delete(path)    -> 0
### def Dir.rmdir(path)     -> 0
### def Dir.unlink(path)    -> 0
#%end

ディレクトリを削除します。ディレクトリは空でなければいけません。ディレクトリの削除に成功すれば 0 を返します。

#%since 4.1
`parents` と `ignore_non_empty` は実験的なもので、予告なく変更される可能性があります。

#%end
- **param** `path` -- ディレクトリのパスを文字列で指定します。

#%since 4.1
- **param** `parents` -- true を指定すると、`path` を削除したあと、空の親ディレクトリも続けて削除します。

- **param** `ignore_non_empty` -- true を指定すると、`path` や親ディレクトリが空でない場合に例外を発生させず、そこで削除を止めて 0 を返します。`:parents` を指定すると、`path` 自身は削除できなければ例外が発生しますが、親ディレクトリが空でない場合や存在しない場合は例外を発生させず、そこで削除を止めて 0 を返します。`:parents` は `parents` が true の場合にだけ意味があります。

#%end
- **raise** `Errno::EXXX` -- 失敗した場合に発生します。
#%since 4.1
- **raise** `ArgumentError` -- `parents` が true か false でない場合や、`ignore_non_empty` が true、false、`:parents` のいずれでもない場合に発生します。
#%end

```ruby title="例"
Dir.delete("/tmp/hoge-jbrYBh.tmp")
```

#%since 4.1
`parents` が true の場合、`path` を削除したあと、親ディレクトリを `path` に近いほうから順に削除します。
`ignore_non_empty` を指定していなければ、空でない親ディレクトリに達したところで [c:Errno::ENOTEMPTY] が発生します。
例外が発生しても、それまでに削除したディレクトリは削除されたままです。
ファイルシステムのルートと、`./foo` のような相対パスの先頭の `.` は削除しません。

```ruby title="例"
Dir.mkdir("foo/bar/baz", parents: true)
p Dir.rmdir("foo/bar/baz", parents: true)  # => 0
p Dir.exist?("foo")                        # => false

Dir.mkdir("foo/bar", parents: true)
p Dir.rmdir("foo", ignore_non_empty: true) # => 0
p Dir.exist?("foo/bar")                    # => true

File.write("foo/file", "")
p Dir.rmdir("foo/bar", parents: true, ignore_non_empty: :parents) # => 0
p Dir.exist?("foo/bar")                    # => false
p Dir.exist?("foo")                        # => true
```

- **SEE** [m:FileUtils?.rmdir]
#%end

### def Dir.entries(path)                                        -> [String]
### def Dir.entries(path, encoding: Encoding.find("filesystem")) -> [String]

ディレクトリ path に含まれるファイルエントリ名の配列を返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
p Dir.entries('.') # => [".", "..", "bar", "foo"]
```

- **SEE** [m:Dir.foreach]
- **SEE** [m:Dir.children]

### def Dir.children(path)                -> [String]
### def Dir.children(path, encoding: enc) -> [String]

ディレクトリ path に含まれるファイルエントリ名のうち、
"." と ".." をのぞいた配列を返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
p Dir.children('.') # => ["bar", "foo"]
```

- **SEE** [m:Dir#children]
- **SEE** [m:Dir.each_child]
- **SEE** [m:Dir.entries]

### def Dir.foreach(path) {|file| ...}                                        -> nil
### def Dir.foreach(path, encoding: Encoding.find("filesystem")) {|file| ...} -> nil
### def Dir.foreach(path)                                                     -> Enumerator
### def Dir.foreach(path, encoding: Encoding.find("filesystem"))              -> Enumerator

ディレクトリ path の各エントリを表す文字列を引数として、ブロックを評価します。

ブロックが与えられなかった場合、各エントリを文字列として保持する
[c:Enumerator] オブジェクトを返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
Dir.foreach('.'){|f|
  p f
}
# => "."
#   ".."
#   "bar"
#   "foo"
```

- **SEE** [m:Dir.entries]
- **SEE** [m:Dir.each_child]

### def Dir.each_child(path) {|file| ...}                -> nil
### def Dir.each_child(path, encoding: enc) {|file| ...} -> nil
### def Dir.each_child(path)                             -> Enumerator
### def Dir.each_child(path, encoding: enc)              -> Enumerator

ディレクトリ path の "." と ".." をのぞく各エントリを表す文字列を引数として、ブロックを評価します。

ブロックが与えられなかった場合、各エントリを文字列として保持する
[c:Enumerator] オブジェクトを返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
Dir.each_child('.'){|f|
  p f
}
# => "bar"
#   "foo"
```

- **SEE** [m:Dir.foreach]
- **SEE** [m:Dir.children]
- **SEE** [m:Dir#each_child]

### def Dir.getwd    -> String
### def Dir.pwd      -> String

カレントディレクトリのフルパスを文字列で返します。

- **raise** `Errno::EXXX` -- カレントディレクトリの取得に失敗した場合に発生します(が、普通は失敗することはありません)。

```ruby title="例"
p Dir.chdir("/tmp") # => 0
p Dir.getwd         # => "/tmp"
```

#%since 4.1
### def Dir.mkdir(path, mode = 0777, perm: mode, parents: false)    -> 0
#%else
### def Dir.mkdir(path, mode = 0777)    -> 0
#%end

path で指定された新しいディレクトリを作ります。パーミッションは
mode で指定された値に umask をかけた値 (mode & ~umask) になります。
[man:mkdir(2)] も参照して下さい。
ディレクトリの作成に成功すれば 0 を返します。

#%since 4.1
`parents` は実験的なもので、予告なく変更される可能性があります。

#%end
- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `mode` -- ディレクトリのモードを整数で与えます。

#%since 4.1
- **param** `perm` -- `mode` と同じ意味のキーワード引数です。両方を指定した場合は `perm` が優先されます。

- **param** `parents` -- true を指定すると、存在しない親ディレクトリも作成します。また、`path` がすでにディレクトリとして存在していても例外を発生させず 0 を返します。

#%end
- **raise** `Errno::EXXX` -- ディレクトリの作成に失敗した場合に発生します。
#%since 4.1
- **raise** `ArgumentError` -- `parents` が true か false でない場合に発生します。
#%end

```ruby title="例"
p File.umask                                  # => 2
Dir.mkdir('t', 0666)
p "%#o" % (07777 & File.stat('t').mode)  # => "0664"
```

#%since 4.1
`parents` が true の場合、`mode` や `perm` は最後のディレクトリにだけ適用されます。
作成される親ディレクトリのパーミッションは 0777 に umask をかけた値になります。
すでに存在するディレクトリのパーミッションは変更しません。
`path` がディレクトリ以外のファイルとして存在する場合は [c:Errno::EEXIST] が、
`path` の途中の要素がディレクトリ以外のファイルである場合は [c:Errno::ENOTDIR] が発生します。

```ruby title="例"
File.umask(0022)
p Dir.mkdir("a/b/c", 0700, parents: true)  # => 0
p Dir.mkdir("a/b/c", parents: true)        # => 0
p "%o" % File.stat("a").mode               # => "40755"
p "%o" % File.stat("a/b/c").mode           # => "40700"
```

#%end
- **SEE** [m:FileUtils?.makedirs]

### def Dir.new(path)                                                      -> Dir
### def Dir.new(path, encoding: Encoding.find("filesystem"))               -> Dir

path に対するディレクトリストリームをオープンして返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- オープンに失敗した場合に発生します。

```ruby title="例"
require 'tmpdir'

Dir.mktmpdir do |tmpdir|
  d = Dir.new(tmpdir)
  p d.class         # => Dir
  p d.read.encoding # => #<Encoding:UTF-8>
  d.close

  d = Dir.new(tmpdir, encoding: Encoding::UTF_8)
  p d.class         # => Dir
  p d.read.encoding # => #<Encoding:UTF-8>
  d.close
end
```

- **SEE** [m:Dir.open]

### def Dir.open(path)                                                     -> Dir
### def Dir.open(path, encoding: Encoding.find("filesystem"))              -> Dir
### def Dir.open(path) {|dir| ...}                                         -> object
### def Dir.open(path, encoding: Encoding.find("filesystem")) {|dir| ...}  -> object

path に対するディレクトリストリームをオープンして返します。

ブロックを指定して呼び出した場合は、ディレクトリストリームを引数としてブロックを実行します。ブロックの実行が終了すると、ディレクトリは自動的にクローズされます。
ブロックの実行結果を返します。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
                [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- オープンに失敗した場合に発生します。

```ruby title="例"
require 'tmpdir'

Dir.mktmpdir do |tmpdir|
  d = Dir.open(tmpdir, encoding: Encoding::UTF_8)
  p d.class         # => Dir
  p d.read.encoding # => #<Encoding:UTF-8>
  d.close

  Dir.open(tmpdir, encoding: Encoding::UTF_8) do |d|
    p d.class         # => Dir
    p d.read.encoding # => #<Encoding:UTF-8>
  end
end
```

- **SEE** [m:Dir.new]

#%since 3.3
### def Dir.for_fd(fd)    -> Dir

整数のディレクトリファイルディスクリプタ fd が指すディレクトリを表す、新しい [c:Dir] オブジェクトを返します。

返される [c:Dir] オブジェクトには対応するパスがないため、
[m:Dir#path] は nil を返します。

このメソッドは POSIX 2008 で定義された fdopendir() を使用します。
POSIX 非対応のプラットフォームでは実装されておらず、
[c:NotImplementedError] が発生します。

- **param** `fd` -- ディレクトリを指すファイルディスクリプタを整数で指定します。

```ruby title="例"
require 'tmpdir'

Dir.mktmpdir do |tmpdir|
  d0 = Dir.new(tmpdir)
  d1 = Dir.for_fd(d0.fileno)

  p d1.class  # => Dir
  p d0.path   # => tmpdir のパス
  p d1.path   # => nil
  d0.close
end
```

- **SEE** [m:Dir#fileno], [m:Dir#path], [m:Dir.fchdir]
#%end

### def Dir.exist?(file_name)    -> bool

file_name で与えられたディレクトリが存在する場合に真を返します。
そうでない場合は、偽を返します。

- **param** `file_name` -- 存在を確認したいディレクトリ名。

```ruby title="例"
p Dir.exist?(".")    # => true
p File.directory?(".") # => true
```

- **SEE** [m:File.directory?]

#%until 3.2
### def Dir.exists?(file_name)    -> bool
{: since="1.9.1"}

このメソッドは Ruby 2.1 から deprecated です。[m:Dir.exist?] を使用してください。
#%end
### def Dir.home          -> String | nil
### def Dir.home(user)    -> String | nil

現在のユーザまたは指定されたユーザのホームディレクトリを返します。

Dir.home や Dir.home("root") は
File.expand_path("~") や File.expand_path("~root") とほぼ同じです。

```ruby title="例"
p Dir.home        # => "/home/vagrant"
p Dir.home("root")  # => "/root"
```

- **SEE** [m:File.expand_path]

### def Dir.empty?(path_name)    -> bool

path_name で与えられたディレクトリが空の場合に真を返します。
ディレクトリでない場合や空でない場合に偽を返します。

```ruby title="例"
p Dir.empty?('.')    # => false
p Dir.empty?(IO::NULL) # => false
require 'tmpdir'
p Dir.mktmpdir { |dir| Dir.empty?(dir) } # => true
```

- **param** `path_name` -- 確認したいディレクトリ名。

#%since 4.1
### def Dir.scan(path)                                                -> [[String, Symbol]]
### def Dir.scan(path, encoding: enc)                                 -> [[String, Symbol]]
### def Dir.scan(path) {|entry_name, entry_type| ... }                -> nil
### def Dir.scan(path, encoding: enc) {|entry_name, entry_type| ... } -> nil

ディレクトリ path に含まれるファイルエントリ名と、その種別の組を取得します。

"." と ".." は含みません。エントリの並び順はファイルシステムに依存します。

ブロックを与えなかった場合は、エントリ名とその種別からなる 2 要素の配列を
要素とする配列を返します。

ブロックを与えた場合は、各エントリのエントリ名とその種別を引数としてブロックを
評価し、`nil` を返します。

エントリの種別は `:file`・`:directory`・`:characterSpecial`・`:blockSpecial`・
`:fifo`・`:link`・`:socket`・`:unknown` のいずれかのシンボルです。ファイルシステムが
種別を判別できない場合は `:unknown` になりますが、可能であれば
`lstat` を使って実際の種別を判定してから割り当てます。

- **param** `path` -- ディレクトリのパスを文字列で指定します。

- **param** `encoding` -- ディレクトリのエンコーディングを文字列か
            [c:Encoding] オブジェクトで指定します。省略した場合はファイルシステムのエンコーディングと同じになります。

- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
p Dir.scan('/example') # => [["config.h", :file], ["lib", :directory], ["main.rb", :file]]

entries = []
Dir.scan('/example') {|entry_name, entry_type| entries << [entry_name, entry_type] } # => nil
p entries # => [["config.h", :file], ["lib", :directory], ["main.rb", :file]]
```

- **SEE** [m:Dir#scan]
- **SEE** [m:Dir.children]
- **SEE** [m:Dir.entries]

#%end

## Instance Methods

#%since 3.3
### def chdir    -> 0
### def chdir { ... }    -> object

カレントディレクトリを self が指すディレクトリに変更します。

ブロックを指定しない場合、カレントディレクトリの変更に成功すれば 0 を返します。

ブロックを指定した場合、カレントディレクトリの変更はブロックの実行中に限られます。
ブロックの実行結果を返します。

- **raise** `IOError` -- 既に自身が close している場合に発生します。
- **raise** `Errno::EXXX` -- 失敗した場合に発生します。

```ruby title="例"
Dir.chdir("/var/spool/mail")
d = Dir.new("/usr")
d.chdir do
  p Dir.pwd # => "/usr"
end
p Dir.pwd   # => "/var/spool/mail"
```

- **SEE** [m:Dir.chdir], [m:Dir.fchdir]
#%end

### def close    -> nil

ディレクトリストリームをクローズします。
クローズに成功すれば nil を返します。

```ruby title="例"
d = Dir.new(".")
p d.close  # => nil
```

### def each {|item| ... }    -> self
### def each                  -> Enumerator

ディレクトリの各エントリを表す文字列を引数として、ブロックを評価します。

ブロックが与えられなかった場合、各エントリを文字列として保持する
[c:Enumerator]
オブジェクトを返します。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
Dir.open('.').each{|f|
  p f
}
# => "."
#   ".."
#   "bar"
#   "foo"
```

- **SEE** [m:Dir#each_child]

### def path    -> String
### def to_path -> String

オープンしているディレクトリのパス名を文字列で返します。

```ruby title="例"
Dir.open("..") do |d|
  p d.path    # => ".."
  p d.to_path # => ".."
end
```

### def pos     -> Integer
### def tell    -> Integer

ディレクトリストリームの現在の位置を整数で返します。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
Dir.open("/tmp") {|d|
  d.each {|f|
    p d.pos
  }
}
```

### def pos=(pos)

ディレクトリストリームの読み込み位置を pos に移動させます。
pos は [m:Dir#tell] で与えられた値でなければなりません。

- **param** `pos` -- 変更したい位置を整数で与えます。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
Dir.open("testdir") do |d|
  p d.read                 # => "."
  i = d.tell               # => 12
  p d.read                 # => ".."
  d.pos = i
  p d.read                 # => ".."
end
```

- **SEE** [m:Dir#seek]

### def seek(pos)    -> self

ディレクトリストリームの読み込み位置を pos に移動させます。
pos は [m:Dir#tell] で与えられた値でなければなりません。

- **param** `pos` -- 変更したい位置を整数で与えます。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
Dir.open("testdir") do |d|
  p d.read                 # => "."
  i = d.tell               # => 12
  p d.read                 # => ".."
  p d.seek(i)              # => #<Dir:0x401b3c40>
  p d.read                 # => ".."
end
```

- **SEE** [m:Dir#pos=]

### def read    -> String | nil

ディレクトリストリームから次の要素を読み出して返します。最後の要素まで読み出していれば nil を返します。

- **raise** `Errno::EXXX` -- ディレクトリの読み出しに失敗した場合に発生します。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
require 'tmpdir'

Dir.mktmpdir do |tmpdir|
  File.open("#{tmpdir}/test1.txt", "w") { |f| f.puts("test1") }
  File.open("#{tmpdir}/test2.txt", "w") { |f| f.puts("test2") }
  Dir.open(tmpdir) do |d|
    p d.read   # => "."
    p d.read   # => ".."
    p d.read   # => "test1.txt"
    p d.read   # => "test2.txt"
    p d.read   # => nil
  end
end
```

### def rewind    -> self

ディレクトリストリームの読み込み位置を先頭に移動させます。

- **raise** `IOError` -- 既に自身が close している場合に発生します。

```ruby title="例"
Dir.open("testdir") do |d|
  p d.read   # => "."
  p d.rewind # => #<Dir:0x401b3fb0>
  p d.read   # => "."
end
```

### def inspect -> String

self の情報を人間に読みやすい文字列にして返します。

```ruby title="例"
p Dir.open("/") { |d| d.inspect } # => "#<Dir:/>"
```

### def fileno -> Integer

self に関連づけられたファイル記述子を表す整数を返します。

```ruby title="例"
p Dir.open("..") { |d| d.fileno } # => 8
```

本メソッドでは POSIX 2008 で定義されている dirfd() 関数を使用します。

- **raise** `NotImplementedError` -- Windows などの dirfd() 関数が存在しないプラットフォームで発生します。
- **raise** `IOError` -- 既に自身が close している場合に発生します。

- **SEE** [m:IO#fileno]

### def each_child {|item| ... }    -> self
### def each_child                  -> Enumerator

ディレクトリの "." と ".." をのぞく各エントリを表す文字列を引数として、ブロックを評価します。

ブロックが与えられなかった場合、各エントリを文字列として保持する
[c:Enumerator]
オブジェクトを返します。

- **raise** `IOError` -- 既に self が close している場合に発生します。

```ruby title="例"
Dir.open('.').each_child{|f|
  p f
}
# => "bar"
#   "foo"
```

- **SEE** [m:Dir#each]
- **SEE** [m:Dir.each_child]

### def children -> [String]

ディレクトリのファイルエントリ名のうち、
"." と ".." をのぞいた配列を返します。

- **raise** `IOError` -- 既に self が close している場合に発生します。

```ruby title="例"
Dir.open('.'){|d|
  p d.children # => ["bar", "foo"]
}
```

- **SEE** [m:Dir.children]

#%since 4.1
### def scan                                 -> [[String, Symbol]]
### def scan {|entry_name, entry_type| ... } -> nil

`self` のファイルエントリ名と、その種別の組を取得します。

"." と ".." は含みません。エントリの並び順はファイルシステムに依存します。

ブロックを与えなかった場合は、エントリ名とその種別からなる 2 要素の配列を
要素とする配列を返します。

ブロックを与えた場合は、各エントリのエントリ名とその種別を引数としてブロックを
評価し、`nil` を返します。

エントリの種別については [m:Dir.scan] を参照してください。

- **raise** `IOError` -- 既に `self` が close している場合に発生します。

```ruby title="例"
dir = Dir.new('/example')
p dir.scan # => [["config.h", :file], ["lib", :directory], ["main.rb", :file]]

entries = []
dir.scan {|entry_name, entry_type| entries << [entry_name, entry_type] } # => nil
p entries # => [["config.h", :file], ["lib", :directory], ["main.rb", :file]]
```

- **SEE** [m:Dir.scan]
- **SEE** [m:Dir#children]

#%end

