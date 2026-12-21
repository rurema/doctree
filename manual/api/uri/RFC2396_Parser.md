---
library: uri
---
# class URI::RFC2396_Parser < Object

[RFC:2396] にもとづいて文字列を URI に分解・解析するパーサのクラスです。

URI の各構成要素にマッチするパターン(文字列)と正規表現を [c:Hash] として持ちます。

## Class Methods

### def URI::RFC2396_Parser.new(opts = {}) -> URI::RFC2396_Parser
{: since="2.2.0"}

パーサを生成します。

URI の各構成要素のパターン名をキー、パターンを表す文字列を値とするハッシュで、パーサが使うパターンを差し替えられます。このパターンから、URI の解析に使う正規表現の集合が作られます。

指定できるキーは次のとおりです。省略したキーには、それぞれ括弧内のパターンが使われます。

  - `:ESCAPED` (`URI::RFC2396_REGEXP::PATTERN::ESCAPED`)
  - `:UNRESERVED` (`URI::RFC2396_REGEXP::PATTERN::UNRESERVED`)
  - `:DOMLABEL` (`URI::RFC2396_REGEXP::PATTERN::DOMLABEL`)
  - `:TOPLABEL` (`URI::RFC2396_REGEXP::PATTERN::TOPLABEL`)
  - `:HOSTNAME` (`URI::RFC2396_REGEXP::PATTERN::HOSTNAME`)

- **param** `opts` -- パターンを差し替えるためのハッシュを与えます。

```ruby title="例"
require 'uri'
p1 = URI::RFC2396_Parser.new(:ESCAPED => "(?:%[a-fA-F0-9]{2}|%u[a-fA-F0-9]{4})")
u = p1.parse("http://example.jp/%uABCD")
p u # => #<URI::HTTP http://example.jp/%uABCD>
begin
  URI.parse(u.to_s)
rescue URI::InvalidURIError
  puts "InvalidURIError"
end
# => InvalidURIError

s = "http://example.com/ABCD"
u1 = p1.parse(s)
u2 = URI.parse(s)
p u1 == u2     # => true
p u1.eql?(u2)  # => false
```

## Instance Methods

### def pattern -> Hash
{: since="2.2.0"}

URI の各構成要素のパターン名をキー、パターンを表す文字列を値とするハッシュを返します。

返されるハッシュは凍結されています。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.pattern[:PORT]     # => "\\d*"
p parser.pattern.frozen?    # => true
```

### def regexp -> Hash
{: since="2.2.0"}

URI の各構成要素のパターン名をキー、それにマッチする正規表現を値とするハッシュを返します。

返されるハッシュは凍結されています。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.regexp[:ABS_URI].class  # => Regexp
p parser.regexp.frozen?          # => true
```

### def split(uri) -> [String | nil]
{: since="2.2.0"}

`uri` を `regexp[:ABS_URI]` または `regexp[:REL_URI]` で分割した文字列の配列を返します。

各要素の種類と順番は [m:URI.split] と同じで、scheme, userinfo, host, port, registry, path, opaque, query, fragment の順です。`uri` が空文字列の場合は、path だけが空文字列の配列を返します。

- **param** `uri` -- 分割したい URI を文字列として与えます。

- **raise** `URI::InvalidURIError` -- 分割に失敗した場合に発生します。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.split("http://user@example.com:8080/path/to?q=1#frag")
# => ["http", "user", "example.com", "8080", nil, "/path/to", nil, "q=1", "frag"]
p parser.split("mailto:foo@example.com")
# => ["mailto", nil, nil, nil, nil, nil, "foo@example.com", nil, nil]
```

### def parse(uri) -> URI::Generic
{: since="2.2.0"}

`uri` を解析して、該当する [c:URI::Generic] のサブクラスのインスタンスを生成して返します。

scheme に対応するクラスがない場合は、[c:URI::Generic] のインスタンスを返します。

- **param** `uri` -- 解析したい URI を文字列として与えます。

- **raise** `URI::InvalidURIError` -- 解析に失敗した場合に発生します。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.parse("ldap://ldap.example.com/dc=example?user=john")
# => #<URI::LDAP ldap://ldap.example.com/dc=example?user=john>
```

### def join(*uris) -> URI::Generic
{: since="2.2.0"}

複数の URI を解析し、最初の URI に残りを順に [m:URI::Generic#merge] した結果を返します。

- **param** `uris` -- 文字列または [c:URI::Generic] のインスタンスを与えます。最初の要素が文字列の場合は解析してから使われます。

- **raise** `ArgumentError` -- 最初の要素が文字列でも [c:URI::Generic] のインスタンスでもない場合に発生します。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.join("http://example.com/a/b/c", "../d").to_s
# => "http://example.com/a/d"
p parser.join("http://example.com/a/", "b", "c").to_s
# => "http://example.com/a/c"
```

### def extract(str) -> [String]
### def extract(str, schemes) -> [String]
### def extract(str) {|uri_str| ... } -> nil
### def extract(str, schemes) {|uri_str| ... } -> nil
{: since="2.2.0"}

文字列 `str` から URI らしい部分文字列を取り出します。

ブロックを与えない場合は、取り出した文字列の配列を返します。ブロックを与えた場合は、取り出した文字列を順にブロックに渡し、nil を返します。

- **param** `str` -- 検索対象の文字列を与えます。
- **param** `schemes` -- 取り出す URI の scheme を文字列の配列で与えます。省略した場合は、すべての scheme が対象になります。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
str = "text http://foo.example.org/bla and mailto:test@example.com"
p parser.extract(str)
# => ["http://foo.example.org/bla", "mailto:test@example.com"]
p parser.extract(str, ["http"])
# => ["http://foo.example.org/bla"]
parser.extract(str) {|uri_str| p uri_str }
# => "http://foo.example.org/bla"
# => "mailto:test@example.com"
```

- **SEE** [m:URI::RFC2396_Parser#make_regexp]

### def make_regexp -> Regexp
### def make_regexp(schemes) -> Regexp
{: since="2.2.0"}

URI らしい部分文字列にマッチする正規表現を返します。

`schemes` を省略した場合は `regexp[:ABS_URI_REF]` を返します。

- **param** `schemes` -- マッチさせる URI の scheme を文字列の配列で与えます。与えた場合は、それらの scheme の URI にだけマッチする正規表現を新しく作って返します。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.make_regexp == parser.regexp[:ABS_URI_REF]  # => true
p parser.make_regexp(["http", "ftp"]).match?("see ftp://a.example/x")  # => true
```

### def escape(str) -> String
### def escape(str, unsafe) -> String
{: since="2.2.0"}

`str` の中の URI に使えない文字を、パーセントエンコードした文字列を返します。

返される文字列のエンコーディングは US-ASCII です。

- **param** `str` -- エンコード対象の文字列を与えます。
- **param** `unsafe` -- エンコードする文字にマッチする正規表現を与えます。省略した場合は `regexp[:UNSAFE]` が使われます。文字列を与えた場合は、その文字列に含まれる文字のどれかにマッチする正規表現として扱われます。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.escape("http://example.com/ほげ ふが")
# => "http://example.com/%E3%81%BB%E3%81%92%20%E3%81%B5%E3%81%8C"
p parser.escape("a/b c", "/ ")
# => "a%2Fb%20c"
```

- **SEE** [m:URI::RFC2396_Parser#unescape]

### def unescape(str) -> String
### def unescape(str, escaped) -> String
{: since="2.2.0"}

`str` の中のパーセントエンコードされた部分を元の文字に戻した文字列を返します。

返される文字列のエンコーディングは、`str` のエンコーディングです。ただし `str` が US-ASCII の場合は UTF-8 になります。

- **param** `str` -- デコード対象の文字列を与えます。
- **param** `escaped` -- デコードする部分にマッチする正規表現を与えます。省略した場合は `regexp[:ESCAPED]` が使われます。

```ruby title="例"
require 'uri'
parser = URI::RFC2396_Parser.new
p parser.unescape("http%3A%2F%2Fexample.com%2F%E3%81%BB%E3%81%92")
# => "http://example.com/ほげ"
p parser.unescape("a%20b%20c", /%20/)
# => "a b c"
```

- **SEE** [m:URI::RFC2396_Parser#escape]
