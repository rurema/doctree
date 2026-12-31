---
library: json
since: "4.1"
---
# class JSON::ResumableParser < Object

JSON のドキュメントを少しずつ与えながら解析するためのクラスです。

ソケットから読み込む場合のように、ドキュメントが分割されて届くときに使います。
[m:JSON::ResumableParser#<<] で文字列を追加し、[m:JSON::ResumableParser#parse] が true を返したら [m:JSON::ResumableParser#value] で結果を取り出します。
ドキュメントの途中で文字列が終わった場合は `parse` が false を返し、続きを追加してから再び `parse` を呼ぶと解析が再開されます。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << '{"user": "george", "role": "ad'
p parser.parse         # => false
p parser.partial_value # => {"user" => "george", "role" => nil}
p parser.rest          # => "\"ad"

parser << 'min"} [1, 2, 3]'
p parser.parse # => true
p parser.value # => {"user" => "george", "role" => "admin"}
p parser.parse # => true
p parser.value # => [1, 2, 3]
p parser.parse # => false
```

複数のドキュメントは区切りなしで続けても解析できますが、空白か改行で区切ることを強く推奨します。
区切りがないと、数値はどこまでがひとつの値なのかがあいまいになるためです。
数値は、後ろに何か文字が続くまで解析し終えたとはみなされません。

```ruby title="例 数値は後ろに何か続くまで完結しない"
require "json"

parser = JSON::ResumableParser.new
parser << "123"
p parser.parse # => false
parser << " "
p parser.parse # => true
p parser.value # => 123
```

完結していないドキュメントは全体がバッファに保持され、大きさに上限はありません。
信頼できない入力を読み込む場合は、与えるデータの量や、ドキュメントが完結するまで待つ時間を呼び出し側で制限する必要があります。
大きさの制限には [m:JSON::ResumableParser#parsed_bytes] が使えます。

```ruby title="例 ドキュメントが完結するまでの時間を制限する"
require "json"

DOCUMENT_TIMEOUT = 5 # 秒
reader, writer = IO.pipe
writer << %([1]\n{"a": 2}\n)
writer.close

parser = JSON::ResumableParser.new
deadline = Process.clock_gettime(Process::CLOCK_MONOTONIC) + DOCUMENT_TIMEOUT
loop do
  case chunk = reader.read_nonblock(4096, exception: false)
  when :wait_readable
    timeout = deadline - Process.clock_gettime(Process::CLOCK_MONOTONIC)
    if timeout <= 0 || !reader.wait_readable(timeout)
      raise "document took too long"
    end
  when nil
    break # EOF
  else
    parser << chunk
    while parser.parse
      p parser.value
      deadline = Process.clock_gettime(Process::CLOCK_MONOTONIC) + DOCUMENT_TIMEOUT
    end
  end
end
# => [1]
#    {"a" => 2}
```

解析器は `dup` や `clone` で複製できません。

## Singleton Methods

### def JSON::ResumableParser.new(**options) -> JSON::ResumableParser

解析器を生成します。

`options` には、[m:JSON?.parse] のオプションのうち次のものをキーワード引数で指定できます。

`max_nesting`, `allow_nan`, `allow_trailing_comma`, `allow_comments`, `allow_control_characters`, `allow_invalid_escape`, `allow_duplicate_key`, `symbolize_names`, `freeze`, `on_load`, `decimal_class`

`object_class`, `array_class`, `create_additions` などは指定できません。

- **param** `options` -- 解析のオプションを指定します。

- **raise** `ArgumentError` -- 指定できないキーワードを指定した場合に発生します。

- **raise** `TypeError` -- `on_load` に [c:Proc] に変換できないオブジェクトを指定した場合に発生します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new(symbolize_names: true)
parser << '{"name": "Ruby"}'
p parser.parse # => true
p parser.value # => {name: "Ruby"}

JSON::ResumableParser.new(object_class: Hash) # ~> ArgumentError: unknown keyword: object_class
```

## Public Instance Methods

### def <<(string) -> self

解析器のバッファに `string` を追加します。

追加するだけで、解析は行いません。
UTF-8 とバイナリ(ASCII-8BIT)の文字列は UTF-8 のバイト列としてそのまま追加するため、マルチバイト文字の途中で分割されていても構いません。
それ以外のエンコーディングの文字列は UTF-8 に変換してから追加します。

- **param** `string` -- 追加する文字列を指定します。

```ruby title="例 マルチバイト文字の途中で分割されていてもよい"
require "json"

parser = JSON::ResumableParser.new
parser << "\"\xC3".b
p parser.parse # => false
parser << "\xA9\"".b
p parser.parse # => true
p parser.value # => "é"
```

### def parse -> bool

バッファから JSON のドキュメントを 1 つ解析し、解析し終えたかどうかを返します。

解析し終えた値は [m:JSON::ResumableParser#value] で取り出します。
値を取り出さないまま次の `parse` を呼ぶと、その値は破棄されます。

ドキュメントが途中で終わっている場合は false を返します。
JSON として不正な内容があった場合は例外が発生します。
この例外の [m:JSON::ParserError#line] と [m:JSON::ParserError#column] は位置を表さず、0 を返します。
例外が発生した後に同じ解析器を使い続けるには、[m:JSON::ResumableParser#clear] を呼びます。

`on_load` に指定した手続きの中から、同じ解析器の `parse` や `<<`、`value` などを呼び出すことはできません。

- **raise** `JSON::ParserError` -- JSON として不正な内容があった場合に発生します。

- **raise** `JSON::NestingError` -- 配列やハッシュのネストが `max_nesting` より深い場合に発生します。この例外の `line` と `column` は nil を返します。

- **raise** `ArgumentError` -- `on_load` の手続きの中から同じ解析器を使った場合に発生します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << "[1] [2, nope]"
p parser.parse # => true
p parser.value # => [1]

begin
  parser.parse
rescue JSON::ParserError => e
  p e.message # => "unexpected token 'nope]'"
  p e.line    # => 0
  p e.column  # => 0
end

parser.clear
parser << "[3]"
p parser.parse # => true
p parser.value # => [3]
```

### def value -> object

解析し終えた値を返し、解析器から取り除きます。

- **raise** `ArgumentError` -- 取り出せる値がない場合に発生します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << "[1]"
p parser.parse # => true
p parser.value # => [1]
parser.value   # ~> ArgumentError: no ready value
```

### def value? -> bool

[m:JSON::ResumableParser#value] で取り出せる値があれば true を返します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << "[1]"
p parser.value? # => false
p parser.parse  # => true
p parser.value? # => true
p parser.value  # => [1]
p parser.value? # => false
```

### def partial_value -> object | nil

ここまでに解析できた内容から組み立てた値を返します。

閉じられていない配列やハッシュは、閉じられたものとみなして組み立てます。
値がまだ現れていないハッシュのキーには nil が対応します。
解析し終えてまだ取り出していない値がある場合は、その値を返します。
返す値がない場合は nil を返します。
解析の状態は変わりません。

すでに解析し終えた内側の配列やハッシュは、後で [m:JSON::ResumableParser#value] が返すものと同じオブジェクトです。
`on_load` を指定している場合は、組み立てる配列やハッシュに対しても呼び出されます。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << "[1, [2, 3,"
p parser.parse         # => false
p parser.partial_value # => [1, [2, 3]]

parser.clear
parser << '{"a":'
p parser.parse         # => false
p parser.partial_value # => {"a" => nil}

parser.clear
parser << '"abc'
p parser.parse         # => false
p parser.partial_value # => nil
```

### def partial_value? -> bool

組み立てている途中のドキュメントがあれば true を返します。

[m:JSON::ResumableParser#partial_value] と違って、途中の値を Ruby のオブジェクトとして組み立てないため軽量です。
解析し終えてまだ取り出していない値は、組み立て中ではないため false になります。
配列やハッシュの最初の要素やキーを解析する前の状態でも false になります。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << '{"a":1,'
p parser.parse          # => false
p parser.partial_value? # => true

parser << '"b":2}'
p parser.parse          # => true
p parser.value?         # => true
p parser.partial_value? # => false
```

### def clear -> self

バッファと解析の状態をすべて初期化します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << "[1, 2,"
p parser.parse         # => false
parser.clear
p parser.partial_value # => nil
p parser.empty?        # => true
```

### def rest -> String

バッファのうち、まだ解析していない部分を返します。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << '{"message": "unterminated message'
p parser.parse # => false
p parser.rest  # => "\"unterminated message"
```

### def eos? -> bool

バッファの内容をすべて読み終えていれば true を返します。

true であっても、ドキュメントが完結しているとは限りません。
入力全体を処理し終えたかどうかは [m:JSON::ResumableParser#empty?] で調べます。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
parser << '{"a":'
p parser.eos?   # => false
p parser.parse  # => false
p parser.eos?   # => true
p parser.empty? # => false
```

### def parsed_bytes -> Integer

現在のドキュメントのうち、解析器が読み込んだバイト数を返します。

この値は [m:JSON::ResumableParser#parse] を呼んだときに更新されます。
完結していないドキュメントの場合は、まだ解析していない部分も含みます。
ドキュメントを解析し終えた場合は、次に `parse` を呼ぶまでそのドキュメントのバイト数を返します。

信頼できない入力を読み込むときに、ドキュメントの大きさを制限するのに使います。
解析し終えたドキュメントの大きさも確かめる場合は、`parse` が true を返すたびに調べます。

```ruby title="例"
require "json"

parser = JSON::ResumableParser.new
['["aaaa",', ' "bbbb",', ' "cccc",'].each do |chunk|
  parser << chunk
  while parser.parse
    p parser.value
  end
  p parser.parsed_bytes
  raise "document too large" if parser.parsed_bytes > 20 # ~> RuntimeError: document too large
end
# => 8
#    16
#    24
```

### def empty? -> bool

未解析のデータ、組み立て中のドキュメント、取り出していない値のいずれもなければ true を返します。

入力を最後まで読み込んだ後に呼び出して、途中で切れたドキュメントがないかを調べるのに使います。

```ruby title="例 途中で切れた入力を検出する"
require "json"
require "stringio"

io = StringIO.new(%([1]\n{"a": 2}\n[3))
parser = JSON::ResumableParser.new
while chunk = io.read(4)
  parser << chunk
  while parser.parse
    p parser.value
  end
end
p parser.empty?
# => [1]
#    {"a" => 2}
#    false
```
