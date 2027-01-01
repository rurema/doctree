---
type: library
category: FileFormat
---
[lib:yaml] のバックエンドライブラリです。libyaml ベースで作成されており、YAML バージョン 1.1 を扱う事ができます。

#%# 上記、libyaml が更新される事があれば、記述の変更をお願いします。

### 概要

[c:Psych] を用いると YAML のパースと出力ができます。
これらの機能は libyaml <https://pyyaml.org/wiki/LibYAML> を用いて実装されています。さらに Ruby の大半のオブジェクトと YAML フォーマットのデータの間を相互に変換できます。

#%since 4.1
Ruby 4.1 から、実験的な libfyaml バックエンドがあります。psych を `--enable-libfyaml` を指定してビルドした場合だけ使われ、指定しなければ従来どおり libyaml を使います。Windows では使えません。
#%end

### 基本的な使いかた

```ruby
require 'psych'
# YAML のテキストをパースする
p Psych.load("--- foo") # => "foo"

# YAML のデータを出力
p Psych.dump("foo")   # => "--- foo\n...\n"
p({ :a => 'b'}.to_yaml) # => "---\n:a: b\n"
```

基本的な使い方はこれだけです。簡単な用事は
[m:Psych.load]、[m:Psych.dump] で片付きます。

#### YAML のパース

[c:Psych] は YAML ドキュメントのパースができます。
ユーザの必要に応じ、高水準な API から低水準な API まで用意されています。
最も低水準なものは、イベントベースな API です。中程度の水準のものとして
YAML の AST(Abstract Syntax Tree)にアクセスする APIがあります。
高水準な API では、YAML のドキュメントを Ruby のオブジェクトに変換できます。

##### 低水準 パース API

低水準のパース API は利用者が入力となる YAML ドキュメントについてすでに良く知っていて、AST を構築したり Ruby のオブジェクトに変換するのが無駄である場合に使います。この API については
[c:Psych::Parser] を参照してください。イベントベースの API です。

##### 中水準 パース API

[c:Psych] には YAML ドキュメントの AST にアクセスする API があります。
この AST は [c:Psych::Parser] と [c:Psych::TreeBuilder] で構築します。
[m:Psych.parse_stream]、[c:Psych::Nodes]、[c:Psych::Nodes::Node]
などを経由して AST を解析したり操作したりできます。

##### 高水準 パース API

YAML ドキュメントをパースして Ruby のオブジェクトに変換できます。
詳しくは [m:Psych.load] を見てください。

#### YAML ドキュメントの出力

[c:Psych] は YAML ドキュメントを出力する機能があります。
高・中・低の三つの水準の API があります。
低水準 API はイベントベースの API で、中水準のものは AST を構築する API、高水準の API は Ruby のオブジェクトを直接 YAML ドキュメントに変換する API
です。これはパースの高・中・低水準 API と対応しています。

##### 低水準出力 API

低水準出力 API はイベントベースな仕組みです。
各イベントは [c:Psych::Emitter] オブジェクトに送られます。
このオブジェクトには、各イベントをどのように YAML ドキュメントに変換するかをセットしておきます。
この API は出力フォーマットがあらかじめわかっている場合や性能が重要な場合に利用します。

詳しくは [c:Psych::Emitter] を見てください。

#####  中水準出力 API

中水準 API では、利用者が AST を構築し YAML ドキュメントに変換します。
この AST は YAML ドキュメントをパースして得られるものと同じものです。
詳しくは
[c:Psych::Nodes]、[c:Psych::Nodes::Node]、[c:Psych::TreeBuilder]
を参照してください。

##### 高水準出力 API

高水準 API を使うと Ruby のデータ構造(オブジェクト)を YAML のドキュメントに変換できます。
詳しくは [m:Psych.dump] を参照してください。

# module Psych

[lib:yaml] のバックエンドのためのモジュールです。

## Constants

### const VERSION -> String

[c:Psych] のバージョン。

### const LIBYAML_VERSION -> String

libyaml のバージョン。

## Class Methods

### def Psych.libyaml_version -> [Integer, Integer, Integer]

libyaml のバージョンを返します。

`[major, minor, patch-level]` という 3 つの整数からなる配列を返します。

- **SEE** [m:Psych::LIBYAML_VERSION]

#%since 4.0
### def Psych.load(yaml, permitted_classes: [Symbol], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false, strict_integer: false, parse_symbols: true) -> object
#%end
#%version 3.2...4.0
### def Psych.load(yaml, permitted_classes: [Symbol], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false, strict_integer: false) -> object
#%end
#%version 3.1
### def Psych.load(yaml, permitted_classes: [Symbol], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false) -> object
#%end
#%until 3.1
### def Psych.load(yaml, filename: nil, fallback: false, symbolize_names: false, freeze: false) -> object
### def Psych.load(yaml, filename = nil, fallback: false, symbolize_names: false, freeze: false) -> object
#%end

YAML ドキュメントを Ruby のデータ構造(オブジェクト)に変換します。

入力に複数のドキュメントが含まれている場合は、先頭のものを変換して返します。

#%since 3.1
[m:Psych.safe_load] と同様に、デフォルトでは限られたクラスのオブジェクトにしか変換しません。[m:Psych.safe_load] との違いは、デフォルトで [c:Symbol] も許可されていることだけです。

`yaml` に許可されていないクラスが含まれていた場合は、[c:Psych::DisallowedClass] 例外が発生します。変換を許可するクラスは、キーワード引数 `permitted_classes` で指定します。`permitted_classes` を指定した場合、[c:Symbol] は `permitted_classes` に含めない限り許可されません。

```ruby title="permitted_classes: に Date を渡した例"
require 'psych'
require 'date'

yaml = "--- 2024-01-01"
begin
  Psych.load(yaml)
rescue Psych::DisallowedClass => e
  p e.message  # => "Tried to load unspecified class: Date"
end
p Psych.load(yaml, permitted_classes: [Date]) == Date.new(2024, 1, 1)  # => true
```

`yaml` がエイリアスを含んでいてキーワード引数 `aliases` が false の時、[c:Psych::BadAlias] 例外が発生します。

#%since 4.1
`yaml` が [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容の場合は、そのクラスを `permitted_classes` に含めていないと [c:Psych::DisallowedInstanceVariables] 例外が発生します。

#%end
クラスを制限せずに変換するには [m:Psych.unsafe_load] を使います。

#%end
`filename` はパース中に発生した例外のメッセージに用います。

- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
#%since 3.1
- **param** `permitted_classes` -- 読み込みを許可するクラスの配列。デフォルトは [c:Symbol] だけを含む配列です。
- **param** `permitted_symbols` -- 引数 `permitted_classes` に [c:Symbol] を含む場合に読み込みを許可する [c:Symbol] の配列。
                         省略した場合は全ての [c:Symbol] を許可します。
- **param** `aliases` -- エイリアスの読み込みを許可するかどうか。
#%end
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列。
#%since 3.1
- **param** `fallback` -- 引数 `yaml` に空のYAMLを指定した場合の戻り値を指定します。デフォルトは nil です。
#%else
- **param** `fallback` -- 引数 `yaml` に空のYAMLを指定した場合の戻り値を指定します。デフォルトは false です。
#%end
- **param** `symbolize_names` -- ハッシュ(YAMLの仕様では正確にはマッピング)のキーを [c:Symbol] に変換するかどうかを指定します。
                       true を指定した場合は変換します。デフォルトでは文字列に変換されます。
- **param** `freeze` -- true を指定すると再帰的に [m:Object#freeze] されたオブジェクトを返します。
              デフォルトは false です。
#%since 3.2
- **param** `strict_integer` -- true を指定すると、"1,000" のようなカンマを含む数値を [c:Integer] に変換せず、文字列として返します。デフォルトは false です。
#%end
#%since 4.0
- **param** `parse_symbols` -- false を指定すると、":foo" のような文字列を [c:Symbol] に変換せず、文字列として返します。デフォルトは true です。
#%end
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します
#%since 3.1
- **raise** `Psych::DisallowedClass` -- `yaml` に `permitted_classes` で許可されていないクラスが含まれていたときに発生します
- **raise** `Psych::BadAlias` -- `yaml` がエイリアスを含んでいて `aliases` が false のときに発生します
#%end
#%since 4.1
- **raise** `Psych::DisallowedInstanceVariables` -- `yaml` が `permitted_classes` に含まれない [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容のときに発生します
#%end
- **raise** `TypeError` -- `yaml` に nil を指定したときに発生します
#%since 3.1
- **SEE** [m:Psych.parse], [m:Psych.safe_load], [m:Psych.unsafe_load]
#%else
- **SEE** [m:Psych.parse], [m:Psych.safe_load]
#%end

```ruby title="例"
require 'psych'

p Psych.load("--- a")         # => 'a'
p Psych.load("---\n - a\n - b") # => ['a', 'b']

begin
  Psych.load("--- `", filename: "file.txt")
rescue Psych::SyntaxError => ex
  p ex.file    # => 'file.txt'
  p ex.message # => "(file.txt): found character that cannot start any token while scanning for the next token at line 1 column 5"
end
```

キーワード引数 `symbolize_names` に true を指定した場合はハッシュのキーを [c:Symbol] に変換して返します。

```ruby title="例"
require 'psych'

#%since 3.4
p Psych.load("---\n foo: bar")                       # => {"foo" => "bar"}
p Psych.load("---\n foo: bar", symbolize_names: true)  # => {foo: "bar"}
#%else
p Psych.load("---\n foo: bar")                       # => {"foo"=>"bar"}
p Psych.load("---\n foo: bar", symbolize_names: true)  # => {:foo=>"bar"}
#%end
```

#%since 4.0
### def Psych.safe_load(yaml, permitted_classes: [], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false, strict_integer: false, parse_symbols: true) -> object
#%end
#%version 3.2...4.0
### def Psych.safe_load(yaml, permitted_classes: [], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false, strict_integer: false) -> object
#%end
#%until 3.2
### def Psych.safe_load(yaml, permitted_classes: [], permitted_symbols: [], aliases: false, filename: nil, fallback: nil, symbolize_names: false, freeze: false) -> object
#%end
#%until 3.1
### def Psych.safe_load(yaml, legacy_permitted_classes=[], legacy_permitted_symbols=[], legacy_aliases=false, legacy_filename=nil) -> object
#%end

安全に YAML フォーマットの文書を読み込み Ruby のオブジェクトを生成して返します。

デフォルトでは以下のクラスのオブジェクトしか変換しません。

- [c:TrueClass]
- [c:FalseClass]
- [c:NilClass]
- [c:Numeric]
- [c:String]
- [c:Array]
- [c:Hash]

再帰的なデータ構造はデフォルトでは許可されていません。

任意のクラスを許可するにはキーワード引数 `permitted_classes` を指定すると、そのクラスが追加されます。例えば [c:Date] クラスを許可するには以下のように書いてください:

```ruby title="permitted_classes: に Date を渡した例"
require 'psych'
require 'date'

Psych.safe_load(yaml, permitted_classes: [Date])
```

すると上のクラス一覧に加えて [c:Date] クラスが読み込まれます。

エイリアスはキーワード引数 `aliases` を指定することで明示的に許可できます。

```ruby title="aliases: true の例"
require 'psych'

x = []
x << x
yaml = Psych.dump x
Psych.safe_load yaml                # ~> Psych::AliasesNotEnabled
p Psych.safe_load yaml, aliases: true # => エイリアスが読み込まれる
```

`yaml` に許可されていないクラスが含まれていた場合は、
[c:Psych::DisallowedClass] 例外が発生します。

`yaml` がエイリアスを含んでいてキーワード引数 `aliases` が false の時、
[c:Psych::BadAlias] 例外が発生します。

#%since 4.1
`yaml` が [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容の場合は、そのクラスを `permitted_classes` に含めていないと [c:Psych::DisallowedInstanceVariables] 例外が発生します。

`permitted_classes` で許可したクラスのオブジェクトには、`yaml` の内容に従って任意のインスタンス変数が設定されます。新しいインスタンス変数名ごとに作られる [c:Symbol] はガベージコレクトされないため、信頼できない入力では、メモリ使用量が際限なく増えるおそれがあります。

```ruby title="インスタンス変数を含む YAML の例"
require 'psych'

yaml = <<~YAML
  --- !ruby/string
  str: hello
  "@foo": 1
YAML
Psych.safe_load(yaml) # ~> Psych::DisallowedInstanceVariables: Tried to set instance variables on unspecified class: String

str = Psych.safe_load(yaml, permitted_classes: [String])
p str                              # => "hello"
p str.instance_variable_get(:@foo) # => 1
```

#%end
`filename` はパース中に発生した例外のメッセージに用います。

キーワード引数 `symbolize_names` に true を指定した場合はハッシュのキーを [c:Symbol] に変換して返します。

```ruby title="symbolize_names: true の例"
require 'psych'

#%since 3.4
p Psych.safe_load("---\n foo: bar")                       # => {"foo" => "bar"}
p Psych.safe_load("---\n foo: bar", symbolize_names: true)  # => {foo: "bar"}
#%else
p Psych.safe_load("---\n foo: bar")                       # => {"foo"=>"bar"}
p Psych.safe_load("---\n foo: bar", symbolize_names: true)  # => {:foo=>"bar"}
#%end
```

キーワード引数 `freeze` に true を指定した場合は再帰的に
[m:Object#freeze] したオブジェクトを返します。

```ruby title="freeze: true の例"
require "psych"

data = <<~EOS
aaa:
  bbb: [hoge]
EOS

yaml = Psych.load(data, freeze: true)
p yaml
#%since 3.4
# => {"aaa" => {"bbb" => ["hoge"]}}
#%else
# => {"aaa"=>{"bbb"=>["hoge"]}}
#%end
p yaml.frozen?                        # = true
p yaml["aaa"].frozen?                 # = true
p yaml["aaa"]["bbb"].frozen?          # = true
p yaml["aaa"]["bbb"].first.frozen?    # = true
```

#%until 3.1
また `legacy_permitted_classes` などのオプション引数は非推奨な引数となっています。
[m:$-w] が true の時にオプション引数を渡すと警告が出力されます。

```ruby title="オプション引数を使用した例"
require 'psych'
require 'date'

# warning: Passing permitted_classes with the 2nd argument of Psych.safe_load is deprecated. Use keyword argument like Psych.safe_load(yaml, permitted_classes: ...) instead.
Psych.safe_load("", [Date])
```

#%end
- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
#%until 3.1
- **param** `legacy_permitted_classes` -- キーワード引数 `permitted_classes` と同じ意味を持つ非推奨の引数です。
- **param** `legacy_permitted_symbols` -- キーワード引数 `permitted_symbols` と同じ意味を持つ非推奨の引数です。
- **param** `legacy_aliases` -- キーワード引数 `aliases` と同じ意味を持つ非推奨の引数です。
- **param** `legacy_filename` -- キーワード引数 `filename` と同じ意味を持つ非推奨の引数です。
#%end
- **param** `permitted_classes` -- 追加で読み込みを許可するクラスの配列。
- **param** `permitted_symbols` -- 引数 `permitted_classes` に [c:Symbol] を含む場合に読み込みを許可する [c:Symbol] の配列。
                         省略した場合は全ての [c:Symbol] を許可します。
- **param** `aliases` -- エイリアスの読み込みを許可するかどうか。
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列。
- **param** `fallback` -- 引数 `yaml` に空のYAMLを指定した場合の戻り値を指定します。デフォルトは nil です。
- **param** `symbolize_names` -- ハッシュ(YAMLの仕様では正確にはマッピング)のキーを [c:Symbol] に変換するかどうかを指定します。
                       true を指定した場合は変換します。デフォルトでは文字列に変換されます。
- **param** `freeze` -- true を指定すると再帰的に [m:Object#freeze] されたオブジェクトを返します。
              デフォルトは false です。
#%since 3.2
- **param** `strict_integer` -- true を指定すると、"1,000" のようなカンマを含む数値を [c:Integer] に変換せず、文字列として返します。デフォルトは false です。
#%end
#%since 4.0
- **param** `parse_symbols` -- false を指定すると、":foo" のような文字列を [c:Symbol] に変換せず、文字列として返します。デフォルトは true です。
#%end

### def Psych.parse(yaml, filename: nil) -> Psych::Nodes::Document
#%until 3.1
### def Psych.parse(yaml, filename = nil) -> Psych::Nodes::Document
#%end

YAML ドキュメントをパースし、YAML の AST を返します。

入力に複数のドキュメントが含まれている場合は、先頭のものを AST に変換して返します。

`filename` はパース中に発生した例外のメッセージに用います。

AST については [c:Psych::Nodes] を参照してください。

- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列。
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します
- **SEE** [m:Psych.load]

```ruby title="例"
require 'psych'

p Psych.parse("---\n - a\n - b") # => #<Psych::Nodes::Document:...>

begin
  Psych.parse("--- `", filename: "file.txt")
rescue Psych::SyntaxError => ex
  p ex.file    # => 'file.txt'
  p ex.message # => "(file.txt): found character that cannot start any token while scanning for the next token at line 1 column 5"
end
```

### def Psych.parse_file(filename, fallback: false) -> Psych::Nodes::Document

`filename` で指定したファイルをパースして YAML の AST を返します。

ファイルが空の場合は `fallback` で指定した値を返します。

- **param** `filename` -- パースするファイルの名前
- **param** `fallback` -- ファイルが空の場合の戻り値を指定します。デフォルトは false です。
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します

### def Psych.parser -> Psych::Parser

デフォルトで使われるパーサを返します。

#%since 3.1
### def Psych.parse_stream(yaml, filename: nil) -> Psych::Nodes::Stream
### def Psych.parse_stream(yaml, filename: nil){|node| ... } -> ()
#%else
### def Psych.parse_stream(yaml, filename = nil) -> Psych::Nodes::Stream
### def Psych.parse_stream(yaml, filename = nil){|node| ... } -> ()
#%end

YAML ドキュメントをパースします。
`yaml` が 複数の YAML ドキュメントを含む場合を取り扱うことができます。

ブロックなしの場合は YAML の AST (すべての YAML ドキュメントを保持した [c:Psych::Nodes::Stream] オブジェクト)を返します。

ブロック付きの場合は、パースした各 YAML ドキュメントの [c:Psych::Nodes::Document] オブジェクトが順にブロックに渡されます。
この場合の返り値には意味がありません。

`filename` はパース中に発生した例外のメッセージに用います。

#%until 3.1
`filename` はキーワード引数 `filename:` でも指定できます。位置引数で指定した場合は、`$VERBOSE` が真のときに非推奨である旨の警告が出ます。

#%end
- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列。
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します
- **SEE** [c:Psych::Nodes]

```ruby title="例"
require 'psych'

p Psych.parse_stream("---\n - a\n - b") # => #<Psych::Nodes::Stream:0x00>
```

```ruby title="例 ブロック付き"
require 'psych'

Psych.parse_stream("--- a\n--- b\n") do |doc|
  p doc.children.first.value
end
# => "a"
#    "b"
```

### def Psych.dump(o, options = {}) -> String
### def Psych.dump(o, io, options = {}) -> ()

Ruby のオブジェクト `o` を YAML ドキュメントに変換します。

`io` に [c:IO] オブジェクトを指定した場合は、変換されたドキュメントがその IO に書き込まれます。
指定しなかった場合は変換されたドキュメントが文字列としてメソッドの返り値となります。

`options` で出力に関する以下のオプションを指定できます。

#%include(psych/dump_options)

- **param** `o` -- 変換するオブジェクト
- **param** `io` -- 出力先
- **param** `options` -- 出力オプション

```ruby title="例"
require 'psych'
require 'stringio'

# Dump an array, get back a YAML string
p Psych.dump(['a', 'b'])  # => "---\n- a\n- b\n"

# Dump an array to an IO object
p Psych.dump(['a', 'b'], StringIO.new)  # => #<StringIO:0x000001009d0890>

# Dump an array with indentation set
p Psych.dump(['a', ['b']], :indentation => 3) # => "---\n- a\n-  - b\n"

# Dump an array to an IO with indentation set
Psych.dump(['a', ['b']], StringIO.new, :indentation => 3)
```

### def Psych.dump_stream(*objects) -> String

オブジェクト列を YAML ドキュメント列に変換します。

- **param** `objects` -- 変換対象のオブジェクト列

```ruby title="例"
require 'psych'

p Psych.dump_stream("foo\n  ", {}) # => "--- ! \"foo\\n  \"\n--- {}\n"
```

### def Psych.to_json(o) -> String

Ruby のオブジェクト `o` を JSON の文字列に変換します。

- **param** `o` -- 変換対象となるオブジェクト

#%since 3.1
### def Psych.load_stream(yaml, filename: nil, fallback: [], **kwargs) -> [object]
### def Psych.load_stream(yaml, filename: nil, fallback: [], **kwargs){|obj| ... } -> ()
#%else
### def Psych.load_stream(yaml, filename = nil, fallback: [], **kwargs) -> [object]
### def Psych.load_stream(yaml, filename = nil, fallback: [], **kwargs){|obj| ... } -> ()
#%end

複数の YAML ドキュメントを含むデータを
Ruby のオブジェクトに変換します。

ブロックなしの場合はオブジェクトの配列を返します。

```ruby title="例"
require 'psych'

p Psych.load_stream("--- foo\n...\n--- bar\n...") # => ['foo', 'bar']
```

ブロックありの場合は各オブジェクトを引数としてそのブロックを呼び出します。

```ruby title="例"
require 'psych'

list = []
Psych.load_stream("--- foo\n...\n--- bar\n...") do |ruby|
  list << ruby
end
p list # => ['foo', 'bar']
```

ブロックなしの場合に `yaml` がドキュメントを 1 つも含まないときは、`fallback` を返します。

```ruby title="fallback の例"
require 'psych'

p Psych.load_stream("", fallback: [:none]) # => [:none]
```

`filename` はパース中に発生した例外のメッセージに用います。

#%until 3.1
`filename` はキーワード引数 `filename:` でも指定できます。位置引数で指定した場合は、`$VERBOSE` が真のときに非推奨である旨の警告が出ます。

#%end
その他のキーワード引数 `kwargs` は、各ドキュメントを変換する [m:Psych::Nodes::Node#to_ruby] にそのまま渡します。

- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列。
- **param** `fallback` -- ブロックなしの場合に、`yaml` がドキュメントを 1 つも含まないときの返り値を指定します。デフォルトは `[]` です。
- **param** `kwargs` -- [m:Psych::Nodes::Node#to_ruby] に渡すキーワード引数(`symbolize_names` や `freeze` など)を指定します。
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します

### def Psych.load_file(filename, **kwargs) -> object

`filename` で指定したファイルを YAML ドキュメントとして
Ruby のオブジェクトに変換します。

#%since 3.1
[m:Psych.load] と同様に、デフォルトでは限られたクラスのオブジェクトにしか変換しません。`permitted_classes` などのオプションは [m:Psych.load] と同じものが指定できます。

ファイルが空の場合は `fallback` オプションで指定した値(デフォルトは nil)を返します。
#%else
ファイルが空の場合は `fallback` オプションで指定した値(デフォルトは false)を返します。
#%end

- **param** `filename` -- ファイル名
- **param** `kwargs` -- [m:Psych.load] に渡すキーワード引数(`symbolize_names` や `fallback` など)を指定します。
- **raise** `Psych::SyntaxError` -- YAMLドキュメントに文法エラーが発見されたときに発生します
#%since 4.1
- **raise** `Psych::DisallowedInstanceVariables` -- ファイルの内容が `permitted_classes` に含まれない [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容のときに発生します
#%end

#%# Deprecated methods, no documents in psych lib
#%# --- quick_emit
#%# --- detect_implicit
#%# --- add_ruby_type
#%# --- add_private_type
#%# --- tagurize
#%# --- read_type_class
#%# --- object_maker

#%# For internal use, :nodoc:
#%# --- add_domain_type(domain, type_tag, &block)
#%# --- add_builtin_type(type_tag, &block)
#%# --- remove_type(type_tag)
#%# --- add_tag(tag, klass)
#%# --- load_tags
#%# --- load_tags=(val)
#%# --- dump_tags
#%# --- dump_tags=(val)
#%# --- domain_types
#%# --- domain_types=(val)

### def Psych.safe_load_file(filename, **kwargs) -> object

`filename` で指定したファイルの内容を安全に YAML ドキュメントとして読み込み、Ruby のオブジェクトに変換します。

オプションは [m:Psych.safe_load] と同じものが指定できます。ファイルが空の場合は `fallback` オプションで指定した値(デフォルトは nil)を返します。

- **param** `filename` -- 読み込むファイルの名前
- **param** `kwargs` -- [m:Psych.safe_load] に渡すキーワード引数(`permitted_classes` や `fallback` など)を指定します。
- **raise** `Psych::SyntaxError` -- YAML ドキュメントに文法エラーが発見されたときに発生します
#%since 4.1
- **raise** `Psych::DisallowedInstanceVariables` -- ファイルの内容が `permitted_classes` に含まれない [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容のときに発生します
#%end
- **SEE** [m:Psych.safe_load], [m:Psych.load_file]

#%since 4.0
### def Psych.safe_load_stream(yaml, filename: nil, permitted_classes: [], aliases: false) -> [object]
### def Psych.safe_load_stream(yaml, filename: nil, permitted_classes: [], aliases: false){|obj| ... } -> nil

複数の YAML ドキュメントを含むデータを、[m:Psych.safe_load] と同様に安全に Ruby のオブジェクトに変換します。

ブロックなしの場合は変換したオブジェクトの配列を返します。

ブロックありの場合は変換した各オブジェクトを引数としてそのブロックを呼び出し、nil を返します。

`permitted_classes`、`aliases` の意味は [m:Psych.safe_load] と同じです。

- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列
- **param** `permitted_classes` -- 追加で読み込みを許可するクラスの配列
- **param** `aliases` -- エイリアスの読み込みを許可するかどうか
- **raise** `Psych::DisallowedClass` -- `yaml` に `permitted_classes` で許可されていないクラスが含まれていたときに発生します
- **raise** `Psych::BadAlias` -- `yaml` がエイリアスを含み、かつ `aliases` が false のときに発生します
#%since 4.1
- **raise** `Psych::DisallowedInstanceVariables` -- `yaml` が `permitted_classes` に含まれない [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容のときに発生します
#%end
- **SEE** [m:Psych.safe_load], [m:Psych.load_stream]

```ruby title="例"
require 'psych'

p Psych.safe_load_stream("--- foo\n...\n--- bar\n...") # => ['foo', 'bar']

list = []
Psych.safe_load_stream("--- foo\n...\n--- bar\n...") do |ruby|
  list << ruby
end
p list # => ['foo', 'bar']
```

#%end

#%since 3.1
### def Psych.safe_dump(o, options = {}) -> String
### def Psych.safe_dump(o, io, options = {}) -> ()

Ruby のオブジェクト `o` を安全に YAML ドキュメントに変換します。

[m:Psych.dump] と同様の変換を行いますが、デフォルトでは以下のクラスのオブジェクトしか変換しません。

- [c:TrueClass]
- [c:FalseClass]
- [c:NilClass]
- [c:Integer]
- [c:Float]
- [c:String]
- [c:Array]
- [c:Hash]

`options` のキー `permitted_classes` を指定すると、変換を許可するクラスを追加できます。

```ruby title="permitted_classes に Date を渡した例"
require 'psych'
require 'date'

Psych.safe_dump(Date.today, permitted_classes: [Date])
```

`o` が `permitted_classes` で許可されていないクラスのオブジェクトを含む場合は、
[c:Psych::DisallowedClass] 例外が発生します。

`io` に [c:IO] オブジェクトを指定した場合は、変換されたドキュメントがその IO に書き込まれます。
指定しなかった場合は変換されたドキュメントが文字列としてメソッドの返り値となります。

`options` でその他に指定できる項目は [m:Psych.dump] と同じです。

- **param** `o` -- 変換するオブジェクト
- **param** `io` -- 出力先
- **param** `options` -- 出力オプション(`permitted_classes` を含む)
- **raise** `Psych::DisallowedClass` -- `o` が `permitted_classes` で許可されていないクラスのオブジェクトを含むときに発生します
- **SEE** [m:Psych.dump], [m:Psych.safe_load]

#%end

#%since 3.1
#%since 4.0
### def Psych.unsafe_load(yaml, filename: nil, fallback: false, symbolize_names: false, freeze: false, strict_integer: false, parse_symbols: true) -> object
#%end
#%version 3.2...4.0
### def Psych.unsafe_load(yaml, filename: nil, fallback: false, symbolize_names: false, freeze: false, strict_integer: false) -> object
#%end
#%version 3.1
### def Psych.unsafe_load(yaml, filename: nil, fallback: false, symbolize_names: false, freeze: false) -> object
#%end

YAML ドキュメント `yaml` を Ruby のデータ構造(オブジェクト)に変換します。

[m:Psych.load] と異なりクラスの制限を行わず、任意の Ruby オブジェクトに変換します。
外部から与えられた信頼できない YAML ドキュメントの変換には使わないでください。信頼できないドキュメントには [m:Psych.safe_load] を使ってください。

入力に複数のドキュメントが含まれている場合は、先頭のものを変換して返します。

`yaml` が空の場合は `fallback` で指定した値(デフォルトは false)を返します。

`filename` はパース中に発生した例外のメッセージに用います。

キーワード引数 `symbolize_names` に true を指定した場合はハッシュのキーを [c:Symbol] に変換して返します。

キーワード引数 `freeze` に true を指定した場合は再帰的に [m:Object#freeze] したオブジェクトを返します。

- **param** `yaml` -- YAML ドキュメント(文字列 or [c:IO] オブジェクト)
- **param** `filename` -- [c:Psych::SyntaxError] 発生時にファイル名として表示する文字列
- **param** `fallback` -- 引数 `yaml` に空の YAML を指定した場合の戻り値。デフォルトは false です
- **param** `symbolize_names` -- ハッシュのキーを [c:Symbol] に変換するかどうか
- **param** `freeze` -- true を指定すると再帰的に [m:Object#freeze] されたオブジェクトを返します
#%since 3.2
- **param** `strict_integer` -- true を指定すると、"1,000" のようなカンマを含む数値を [c:Integer] に変換せず、文字列として返します。デフォルトは false です。
#%end
#%since 4.0
- **param** `parse_symbols` -- false を指定すると、":foo" のような文字列を [c:Symbol] に変換せず、文字列として返します。デフォルトは true です。
#%end
- **raise** `Psych::SyntaxError` -- YAML ドキュメントに文法エラーが発見されたときに発生します
- **raise** `TypeError` -- `yaml` に nil を指定したときに発生します
- **SEE** [m:Psych.load], [m:Psych.safe_load]

```ruby title="例"
require 'psych'

p Psych.unsafe_load("--- a")             # => 'a'
p Psych.unsafe_load("---\n - a\n - b")   # => ['a', 'b']
```

#%end

#%since 3.1
### def Psych.unsafe_load_file(filename, **kwargs) -> object

`filename` で指定したファイルの内容を [m:Psych.unsafe_load] を使って Ruby のオブジェクトに変換します。

信頼できないファイルの変換には使わないでください。信頼できないファイルには [m:Psych.safe_load_file] を使ってください。

ファイルが空の場合は `fallback` で指定した値(デフォルトは false)を返します。

- **param** `filename` -- 読み込むファイルの名前
- **param** `kwargs` -- [m:Psych.unsafe_load] に渡すキーワード引数(`symbolize_names` や `fallback` など)を指定します。
- **raise** `Psych::SyntaxError` -- YAML ドキュメントに文法エラーが発見されたときに発生します
- **SEE** [m:Psych.unsafe_load], [m:Psych.safe_load_file], [m:Psych.load_file]

#%end

# class Psych::Exception < RuntimeError

[c:Psych] 関連のエラーを表す例外です。

# class Psych::BadAlias < Psych::Exception

YAML の alias が不正である(本体が見つからない)というエラーを表す例外です。

#%since 3.2
# class Psych::AliasesNotEnabled < Psych::BadAlias

エイリアスの読み込みが許可されていないのに、YAML ドキュメントがエイリアスを含んでいるというエラーを表す例外です。

[m:Psych.safe_load] などで、キーワード引数 `aliases` が false のときに発生します。

# class Psych::AnchorNotDefined < Psych::BadAlias

エイリアスが参照しているアンカーが定義されていないというエラーを表す例外です。

#%end
# class Psych::DisallowedClass < Psych::Exception

許可されていないクラスのオブジェクトに変換しようとしたというエラーを表す例外です。

[m:Psych.safe_load] などで、YAML ドキュメントにキーワード引数 `permitted_classes` で許可されていないクラスが含まれていたときに発生します。

#%since 4.1
# class Psych::DisallowedInstanceVariables < Psych::Exception

許可されていないクラスのオブジェクトにインスタンス変数を設定しようとしたというエラーを表す例外です。

[m:Psych.safe_load] などで、YAML ドキュメントが、キーワード引数 `permitted_classes` に含まれない [c:String] や [c:Hash] のオブジェクトにインスタンス変数を設定する内容のときに発生します。

#%end
# class Psych::SyntaxError < Psych::Exception

YAML の文法エラーを表すクラスです。

## Instance Methods
### def file -> String|nil

エラーが生じたファイルの名前を返します。

[m:Psych.load_file] で指定したファイルの名前や
[m:Psych.load] などの引数 `filename` で指定した名前が返されます。
パース時にファイル名を指定しなかった場合は nil が返されます。
ただし、[m:Psych::Parser#parse] を直接呼び出してファイル名を省略した場合は `"<unknown>"` が返されます。

### def line -> Integer

エラーが生じた行番号を返します。

### def column -> Integer

エラーが生じた行内の位置を返します。

### def offset -> Integer

エラーが生じた位置の offset をバイト数で返します。

offset とは、
[m:Psych::SyntaxError#line], [m:Psych::SyntaxError#column]
で指示される位置からの相対位置です。
この位置から 0 バイトの位置でエラーが発生することが多いため、このメソッドはしばしば 0 を返します。

### def problem -> String

生じたエラーの中身を文字列で返します。

### def context -> String

エラーが生じたコンテキストを文字列で返します。

# class Psych::Set < Hash

YAML の unordered set を表すクラスです。

# class Psych::Omap < Hash

YAML の ordered mapping を表すクラスです。

