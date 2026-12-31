---
library: prism
---
# class Prism::Source < Object

解析対象のソースコード全体と各行の開始オフセットの表を保持し、バイトオフセットから行番号・桁位置への変換などを提供するクラスです。
[m:Prism::ParseResult#source] で得られます。

#%since 3.4
実際に得られるインスタンスは、ASCII のみのソース向けに最適化されたサブクラス `Prism::ASCIISource` の場合があります。クラスの判定をする場合は `instance_of?` ではなく `is_a?(Prism::Source)` を使ってください。

#%end

```ruby title="例"
require "prism"

source = Prism.parse("foo = 1\nbar = 2\nbaz = foo + bar\n").source
p source.source[0, 7] # => "foo = 1"
p source.line(9)      # => 2 (バイトオフセット 9 は 2 行目)
p source.column(9)    # => 1
p source.offsets      # => [0, 8, 16, 32]
```

## Instance Methods

### def source -> String

ソースコード全体を文字列で返します。

### def slice(byte_offset, length) -> String

byte_offset から length バイト分のソースコードを返します。

- **param** `byte_offset` -- 開始バイトオフセット
- **param** `length` -- バイト数

### def line(byte_offset) -> Integer

byte_offset の位置がある行の行番号を返します。行番号は 1 から始まります。

- **param** `byte_offset` -- バイトオフセット

### def line_start(byte_offset) -> Integer

byte_offset の位置がある行の、行頭のバイトオフセットを返します。

- **param** `byte_offset` -- バイトオフセット

### def column(byte_offset) -> Integer

byte_offset の位置の、行頭からのバイト単位の桁位置(0 origin)を返します。

- **param** `byte_offset` -- バイトオフセット

### def character_offset(byte_offset) -> Integer

byte_offset に対応する、ソースコード先頭からの文字単位のオフセットを返します。

- **param** `byte_offset` -- バイトオフセット

### def character_column(byte_offset) -> Integer

byte_offset の位置の、行頭からの文字単位の桁位置(0 origin)を返します。

- **param** `byte_offset` -- バイトオフセット

### def offsets -> Array

各行の開始バイトオフセットの配列を返します。末尾にはソースコード全体のバイト数が入ります。

### def start_line -> Integer

先頭行の行番号を返します。通常は 1 です。

#%since 3.4
### def encoding -> Encoding

ソースコードのエンコーディングを返します。

### def lines -> Array

ソースコードを行ごと(改行を含む)に分割した配列を返します。

### def line_end(byte_offset) -> Integer

byte_offset の位置がある行の終端のバイトオフセット(次の行の行頭と同じ位置)を返します。

- **param** `byte_offset` -- バイトオフセット

#%since 4.1
### def byte_offset(line, column) -> Integer

行番号と桁位置からバイトオフセットを求めます。

- **param** `line` -- 行番号(1 origin)
- **param** `column` -- 行頭からのバイト単位の桁位置(0 origin)

```ruby title="例"
require "prism"

source = Prism.parse("foo = 1\nbar = 2\n").source
p source.byte_offset(2, 1) # => 9
p source.line(9)           # => 2
```

#%end
### def code_units_offset(byte_offset, encoding) -> Integer

byte_offset に対応する、指定エンコーディングのコード単位でのオフセットを返します。UTF-16 のコード単位で位置をやりとりする
LSP(Language Server Protocol)などとの連携向けです。

- **param** `byte_offset` -- バイトオフセット
- **param** `encoding` -- コード単位の基準となるエンコーディング

### def code_units_column(byte_offset, encoding) -> Integer

byte_offset の位置の、行頭からの指定エンコーディングのコード単位での桁位置を返します。

- **param** `byte_offset` -- バイトオフセット
- **param** `encoding` -- コード単位の基準となるエンコーディング

#%end

#%since 3.4
### def code_units_cache(encoding) -> Prism::CodeUnitsCache

指定したエンコーディングでのコード単位のオフセットを高速に計算するためのキャッシュを生成します。

[c:Prism::Location] の `cached_start_code_units_offset` などのメソッドに、多数の位置に対して繰り返し使うためのキャッシュとして渡します。

- **param** `encoding` -- コード単位の基準となるエンコーディングを指定します。

```ruby title="例"
require "prism"

result = Prism.parse("x = \"あい\" + 1\n")
cache = result.source.code_units_cache(Encoding::UTF_16LE)
p cache.class # => Prism::CodeUnitsCache
p cache[9]    # => 7
```

- **SEE** [m:Prism::Location#cached_start_code_units_offset], [m:Prism::Result#code_units_cache]

#%end

#%since 4.0
### def deep_freeze -> ()

`self` とソースコード文字列を frozen にします。

```ruby title="例"
require "prism"

source = Prism.parse("1 + 2").source
source.deep_freeze
p source.frozen?        # => true
p source.source.frozen? # => true
```

- **SEE** [m:Prism::Token#deep_freeze]

#%end

#%since 4.1
### def find_line(byte_offset) -> Integer

byte_offset の位置がある行の、[m:Prism::Source#offsets] 配列上でのインデックス(0 起点)を二分探索で求めます。

実際の行番号(1 起点)ではなく、内部で保持している配列上のインデックスを返す点に注意してください。実際の行番号を得たい場合は [m:Prism::Source#line] を使ってください。[m:Prism::Source#line]・[m:Prism::Source#line_start]・[m:Prism::Source#line_end] が内部でこのメソッドを使用します。

- **param** `byte_offset` -- バイトオフセットを指定します。

```ruby title="例"
require "prism"

source = Prism.parse("foo = 1\nbar = 2\n").source
p source.find_line(9) # => 1
p source.line(9)      # => 2
```

- **SEE** [m:Prism::Source#line]

#%end

#%since 4.0
### def replace_offsets(offsets) -> ()

内部で保持している、各行の開始バイトオフセットの配列を `offsets` に置き換えます。

- **param** `offsets` -- 新しい開始バイトオフセットの配列を指定します。

```ruby title="例"
require "prism"

source = Prism.parse("1 + 2").source
source.replace_offsets([0, 6])
p source.offsets
# => [0, 6]
```

- **SEE** [m:Prism::Source#offsets]

### def replace_start_line(start_line) -> ()

開始行の行番号を `start_line` に置き換えます。

- **param** `start_line` -- 新しい開始行の行番号を指定します。

```ruby title="例"
require "prism"

source = Prism.parse("1 + 2").source
source.replace_start_line(10)
p source.start_line
# => 10
```

- **SEE** [m:Prism::Source#start_line]

#%end

#%since 4.1
### def comments -> Array

解析中に見つかったコメント([c:Prism::Comment] のサブクラスのインスタンス)の配列を返します。

[m:Prism::Result#comments] はこの値を返します。`attach_comments: true` を指定して解析した場合は、開始位置の順に並びます。

```ruby title="例"
require "prism"

source = Prism.parse("a = 1 # trailing\n# alone\n").source
p source.comments.map(&:slice)
# => ["# trailing", "# alone"]
```

- **SEE** [m:Prism::Result#comments]

### def comment_attachments -> Array

各ノードに関連付けられたコメントを、ノードの `node_id` の順にまとめた配列を返します。

`attach_comments: true` を指定して解析した場合だけ値が入り、指定しなかった場合は空配列です。特定のノードのコメントを得るには [m:Prism::Node#comments] や [m:Prism::Source#comments_for] を使ってください。

### def comment_ranges -> Array

[m:Prism::Source#comment_attachments] の中での、各ノードのコメントの範囲を表す整数の配列を返します。

`node_id` 番目の要素がそのノードのコメントの開始位置、`node_id + 1` 番目の要素が終了位置(その位置は含まない)を表します。それ以外の要素は nil です。`attach_comments: true` を指定して解析した場合だけ値が入り、指定しなかった場合は空配列です。

### def comments_for(node_id) -> Array

`node_id` で指定したノードに関連付けられたコメントの配列を、開始位置の順に返します。

`attach_comments: true` を指定して解析しなかった場合や、コメントが関連付けられていないノードの場合は空配列です。

- **param** `node_id` -- ノードの [m:Prism::Node#node_id] を指定します。

```ruby title="例"
require "prism"

result = Prism.parse("a = 1 # trailing\n", attach_comments: true)
node = result.value.statements.body[0]
p result.source.comments_for(node.node_id).map(&:slice)
# => ["# trailing"]
```

- **SEE** [m:Prism::Node#comments]

### def checksum -> Integer | nil

ソースコードの内容が変わったかどうかを素早く判定するために使える、ソースコードのチェックサムを返します。

[m:Prism::Source.for] に `checksum` を指定せずに作成した場合は nil です。

```ruby title="例"
require "prism"

a = Prism.parse("1 + 2").source
b = Prism.parse("1 + 2").source
c = Prism.parse("1 + 3").source
p a.checksum == b.checksum # => true
p a.checksum == c.checksum # => false
```

### def replace_checksum(checksum) -> ()

チェックサムを `checksum` に置き換えます。

- **param** `checksum` -- 新しいチェックサムを指定します。

```ruby title="例"
require "prism"

source = Prism.parse("1 + 2").source
source.replace_checksum(42)
p source.checksum
# => 42
```

- **SEE** [m:Prism::Source#checksum]

#%end

#%version 3.3
### def start_line=(start_line)

[m:Prism::Source#start_line] を書き換えるセッターです。

- **param** `start_line` -- 新しい開始行の行番号を指定します。

```ruby title="例"
require "prism"

source = Prism.parse("1 + 2").source
source.start_line = 10
p source.start_line
# => 10
```

#%end

## Singleton Methods

#%since 3.4
#%since 4.1
### def Prism::Source.for(source, start_line, offsets, comments = [], comment_attachments = [], comment_ranges = [], checksum = nil) -> Prism::Source
#%else
### def Prism::Source.for(source, start_line = 1, offsets = []) -> Prism::Source
#%end

指定したソースコード文字列から `Prism::Source` のインスタンスを作成します。

`new` の代わりにこのメソッドを使うことが推奨されます。ソースコードにマルチバイト文字が含まれない場合は、より高速に動作する特化版のサブクラス `Prism::ASCIISource` のインスタンスを返します。

#%since 4.1
`start_line` と `offsets` は省略できません。
#%else
`start_line` を省略すると 1 に、`offsets` を省略すると空の配列になります。
各行の開始バイトオフセットは自動では計算されないので、`offsets` を省略すると [m:Prism::Source#line] や [m:Prism::Source#column] は正しい結果を返しません。
#%end

- **param** `source` -- ソースコードの文字列を指定します。
- **param** `start_line` -- ソースコードが開始する行番号を指定します。通常は 1 ですが、このソースコードがより大きなソースコードの一部である場合や、`eval` の場合はそれ以外の値になることがあります。
- **param** `offsets` -- ソースコード中の各行の開始バイトオフセットの配列を指定します。先頭の要素は必ず 0 です。
#%since 4.1
- **param** `comments` -- 解析中に見つかったコメントの配列を指定します。省略した場合は空配列です。
- **param** `comment_attachments` -- ノードごとにまとめた、関連付け済みのコメントの配列を指定します。省略した場合は空配列です。
- **param** `comment_ranges` -- [m:Prism::Source#comment_ranges] に対応する配列を指定します。省略した場合は空配列です。
- **param** `checksum` -- ソースコードのチェックサムを指定します。省略した場合は nil です。
#%end

```ruby title="例"
require "prism"

source = Prism::Source.for("foo = 1\nbar = 2\n", 1, [0, 8, 16])
p source.class   # => Prism::ASCIISource
p source.line(9) # => 2
```

- **SEE** [m:Prism::ParseResult#source]

#%end

