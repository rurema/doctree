---
library: uri
---
# class URI::RFC3986_Parser < Object

[rfc:3986] にもとづいて文字列を URI に分解・解析するパーサのクラスです。

[m:URI.split]・[m:URI.parse]・[m:URI.join] が既定で使うパーサのクラスです。

## Instance Methods

### def regexp -> Hash
{: since="2.2.0"}

URI の各構成要素の名前をキー、それにマッチする正規表現を値とするハッシュを返します。

返されるハッシュは凍結されています。

```ruby title="例"
require 'uri'
parser = URI::RFC3986_PARSER
p parser.regexp[:HOST].match?("example.com")  # => true
p parser.regexp.frozen?                       # => true
```

### def split(uri) -> [String | nil]
{: since="2.2.0"}

`uri` を要素に分割した文字列の配列を返します。

各要素の種類と順番は [m:URI.split] と同じで、scheme, userinfo, host, port, registry, path, opaque, query, fragment の順です。`uri` が空文字列の場合は、path だけが空文字列の配列を返します。

- **param** `uri` -- 分割したい URI を文字列として与えます。

- **raise** `URI::InvalidURIError` -- 分割に失敗した場合に発生します。ASCII 文字以外を含む文字列を与えた場合も発生します。

```ruby title="例"
require 'uri'
parser = URI::RFC3986_PARSER
p parser.split("http://user@example.com:8080/path/to?q=1#frag")
# => ["http", "user", "example.com", "8080", nil, "/path/to", nil, "q=1", "frag"]
p parser.split("mailto:foo@example.com?subject=hi")
# => ["mailto", nil, nil, nil, nil, nil, "foo@example.com?subject=hi", nil, nil]
```

### def parse(uri) -> URI::Generic
{: since="2.2.0"}

`uri` を解析して、該当する [c:URI::Generic] のサブクラスのインスタンスを生成して返します。

scheme に対応するクラスがない場合は、[c:URI::Generic] のインスタンスを返します。

- **param** `uri` -- 解析したい URI を文字列として与えます。

- **raise** `URI::InvalidURIError` -- 解析に失敗した場合に発生します。

```ruby title="例"
require 'uri'
p URI::RFC3986_PARSER.parse("http://www.ruby-lang.org/")
# => #<URI::HTTP http://www.ruby-lang.org/>
```

### def join(*uris) -> URI::Generic
{: since="2.2.0"}

複数の URI を解析し、最初の URI に残りを順に [m:URI::Generic#merge] した結果を返します。

- **param** `uris` -- 文字列または [c:URI::Generic] のインスタンスを与えます。最初の要素が文字列の場合は解析してから使われます。

```ruby title="例"
require 'uri'
parser = URI::RFC3986_PARSER
p parser.join("http://example.com/a/b/c", "../d").to_s
# => "http://example.com/a/d"
p parser.join("http://example.com/a/", "b", "c").to_s
# => "http://example.com/a/c"
```

#%since 3.4
### def extract(str) -> [String]
### def extract(str, schemes) -> [String]
### def extract(str) {|uri_str| ... } -> nil
### def extract(str, schemes) {|uri_str| ... } -> nil

[c:URI::RFC2396_Parser] との互換性のためのメソッドです。

[m:URI::RFC2396_Parser#extract] を呼び出して、その結果を返します。

- **param** `str` -- 検索対象の文字列を与えます。
- **param** `schemes` -- 取り出す URI の scheme を文字列の配列で与えます。

```ruby title="例"
require 'uri'
p URI::RFC3986_PARSER.extract("a http://foo.example.org/bla b mailto:x@example.com")
# => ["http://foo.example.org/bla", "mailto:x@example.com"]
```

- **SEE** [m:URI::RFC2396_Parser#extract]

### def make_regexp -> Regexp
### def make_regexp(schemes) -> Regexp

[c:URI::RFC2396_Parser] との互換性のためのメソッドです。

[m:URI::RFC2396_Parser#make_regexp] を呼び出して、その結果を返します。

- **param** `schemes` -- マッチさせる URI の scheme を文字列の配列で与えます。

- **SEE** [m:URI::RFC2396_Parser#make_regexp]

### def escape(str) -> String
### def escape(str, unsafe) -> String

[c:URI::RFC2396_Parser] との互換性のためのメソッドです。

[m:URI::RFC2396_Parser#escape] を呼び出して、その結果を返します。

- **param** `str` -- エンコード対象の文字列を与えます。
- **param** `unsafe` -- エンコードする文字にマッチする正規表現を与えます。

```ruby title="例"
require 'uri'
p URI::RFC3986_PARSER.escape("a b") # => "a%20b"
```

- **SEE** [m:URI::RFC2396_Parser#escape]

### def unescape(str) -> String
### def unescape(str, escaped) -> String

[c:URI::RFC2396_Parser] との互換性のためのメソッドです。

[m:URI::RFC2396_Parser#unescape] を呼び出して、その結果を返します。

- **param** `str` -- デコード対象の文字列を与えます。
- **param** `escaped` -- デコードする部分にマッチする正規表現を与えます。

```ruby title="例"
require 'uri'
p URI::RFC3986_PARSER.unescape("a%20b") # => "a b"
```

- **SEE** [m:URI::RFC2396_Parser#unescape]

#%end
