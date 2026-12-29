---
library: csv
since: "3.3"
---
# class CSV::InvalidEncodingError < CSV::MalformedCSVError

#%since 4.1
不正なバイト列や変換できない文字を含む CSV をパースしようとしたときに発生する例外です。
#%else
不正なバイト列を含む CSV をパースしようとしたときに発生する例外です。
#%end

入力のエンコーディングとして正しくないバイト列が見つかった場合に発生します。
#%since 4.1
[c:IO] から読み込んだデータを内部エンコーディングへ変換できない場合にも発生します。
#%end
[c:CSV::MalformedCSVError] のサブクラスなので、[c:CSV::MalformedCSVError] を `rescue` しているコードでも捕捉できます。

```ruby title="例"
require "csv"

begin
  CSV.parse("a,b\n\xFF,1\n")
rescue CSV::MalformedCSVError => e
  p e.class    # => CSV::InvalidEncodingError
  p e.message  # => "Invalid byte sequence in UTF-8 in line 2."
end
```

## Class Methods

#%since 4.1
### def CSV::InvalidEncodingError.new(encoding, line_number, message: nil) -> CSV::InvalidEncodingError
#%else
### def CSV::InvalidEncodingError.new(encoding, line_number) -> CSV::InvalidEncodingError
#%end

例外オブジェクトを生成して返します。

#%since 4.1
例外のメッセージは、`message` を省略すると `"Invalid byte sequence in #{encoding} in line #{line_number}."`、指定すると `"#{message} in line #{line_number}."` になります。
#%else
例外のメッセージは `"Invalid byte sequence in #{encoding} in line #{line_number}."` になります。
#%end
`encoding` は [m:CSV::InvalidEncodingError#encoding] の戻り値に、`line_number` は [m:CSV::MalformedCSVError#line_number] の戻り値になります。

- **param** `encoding` -- 入力のエンコーディングを表す [c:Encoding] オブジェクトを指定します。
- **param** `line_number` -- 不正なバイト列が見つかった行の行番号を指定します。
#%since 4.1
- **param** `message` -- メッセージのうち行番号より前の部分を文字列で指定します。
#%end

```ruby title="例"
require "csv"

e = CSV::InvalidEncodingError.new(Encoding::UTF_8, 2)
p e.message     # => "Invalid byte sequence in UTF-8 in line 2."
p e.encoding    # => #<Encoding:UTF-8>
p e.line_number # => 2
#%since 4.1

e = CSV::InvalidEncodingError.new(Encoding::UTF_8, 3, message: "boo")
p e.message     # => "boo in line 3."
#%end
```

## Instance Methods

### def encoding -> Encoding

パースしようとした入力のエンコーディングを返します。
#%since 4.1

[c:IO] から読み込んだデータを内部エンコーディングへ変換できなかった場合は、変換先の内部エンコーディングを返します。
#%end

```ruby title="例"
require "csv"

begin
  CSV.parse("a,b\n\x81,1\n".force_encoding("Shift_JIS"))
rescue CSV::InvalidEncodingError => e
  p e.encoding # => #<Encoding:Shift_JIS>
  p e.lineno   # => 2
end
```

#%since 4.1

```ruby title="例: 内部エンコーディングへ変換できない場合"
require "csv"

File.write("test.csv", "a,b\nあ,1\n")
begin
  CSV.read("test.csv", encoding: "UTF-8:ISO-8859-1")
rescue CSV::InvalidEncodingError => e
  p e.message  # => "Undefined conversion of U+3042 from UTF-8 to ISO-8859-1 in line 2."
  p e.encoding # => #<Encoding:ISO-8859-1>
end
```

#%end
