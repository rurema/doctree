---
library: uri
---
# module URI

URI を扱うためのモジュールです。

#%#== Class Variables

#%#--- @@schemes

#%#    モジュール関数 parse によって生成可能なクラスを値とするハッシュ。
#%#    キーはスキームを大文字だけで表した文字列。
#%#    URI::Genericを継承する場合にこのハッシュにエントリを追加すると
#%#    そのクラスが URI.parse によってサポートされます。

## Singleton Methods

### def URI.split(url)    -> [String | nil]

URI を要素に分割した文字列の配列を返します。

各要素の種類と順番は以下のとおりです。

  - scheme
  - userinfo
  - host
  - port
  - registry
  - path
  - opaque
  - query
  - fragment

- **param** `url` -- パースしたい URI を文字列として与えます。

- **raise** `URI::InvalidURIError` -- パースに失敗した場合に発生します。

```ruby title="例"
require 'uri'
p URI.split("http://www.ruby-lang.org/")
# => ["http", nil, "www.ruby-lang.org", nil, nil, "/", nil, nil, nil]
```

### def URI.parse(uri_str)    -> object

与えられた URI から該当する [c:URI::Generic] のサブクラスのインスタンスを生成して返します。scheme が指定されていない場合は、[c:URI::Generic] オブジェクトを返します。

- **param** `uri_str` -- パースしたい URI を文字列として与えます。

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

- **raise** `URI::InvalidURIError` -- パースに失敗した場合に発生します。

```ruby title="例"
require 'uri'
p uri = URI.parse("http://www.ruby-lang.org/")

# => #<URI::HTTP http://www.ruby-lang.org/>
p uri.scheme    # => "http"
p uri.host      # => "www.ruby-lang.org"
p uri.port      # => 80
p uri.path      # => "/"
```

### def URI.join(uri_str, *path)    -> object

文字列 uri_str と path ... を URI として連結して得られる
URI オブジェクトを返します。

[rfc:2396] の Section 5.2 の仕様に従って連結します。
以下と等価です

```text
require 'uri'
URI.parse(uri_str) + path + ...
```

- **param** `uri_str` -- URI 文字列

- **param** `path` -- 後ろに連結する文字列

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

- **raise** `URI::InvalidURIError` -- パースに失敗した場合に発生します。

- **raise** `URI::BadURIError` -- `uri_str` と `path` の先頭がどちらも相対 URI の場合に発生します。

```text title="例"
require 'uri'
p URI.join('http://www.ruby-lang.org/', '/ja/man-1.6/')
=> #<URI::HTTP http://www.ruby-lang.org/ja/man-1.6/>
```

### def URI.extract(str)                               -> [String]
### def URI.extract(str, schemes)                      -> [String]
### def URI.extract(str) {|uri_str| ... }              -> nil
### def URI.extract(str, schemes) {|uri_str| ... }     -> nil

文字列 str に対して正規表現によるマッチを試み、絶対URIにマッチした部分文字列からなる配列として返します。
抽出する URI がなければ空の配列を返します。

第2引数に文字列の配列 schemes が与えられた場合はそのスキームだけを検索します。

ブロックが与えられた場合は [m:String#scan] と同様で、マッチした部分がみつかるたびに uri_str にその部分を代入してブロックを評価します。
このときは nil を返します。

このメソッドは Ruby 2.2 から obsolete です。
警告を有効にして呼び出すと、警告が出力されます。
#%since 3.4
代わりに `URI::RFC2396_PARSER.extract(str)` のように、[m:URI::RFC2396_PARSER] の [m:URI::RFC2396_Parser#extract] を使ってください。
#%end

- **param** `str` -- 文字列を与えます。

- **param** `schemes` -- 検索の対象としたいスキームを、文字列の配列として与えます。

```text title="例"
require 'uri'
str = "
        http://www.ruby-lang.org/
        http://www.ruby-lang.org/man-1.6/
"
p URI.extract(str, ["http"])
=> ["http://www.ruby-lang.org/", "http://www.ruby-lang.org/man-1.6/"]
```

### def URI.regexp             -> Regexp
### def URI.regexp(schemes)    -> Regexp

URIにマッチする正規表現を返します。

schemes を与えた場合は、そのスキームの URI にのみマッチする正規表現を返します。

いずれの場合も返り値の正規表現は不定数の正規表現グループ
(括弧) を含みます。この括弧の数はバージョンによって変動する可能性があるので、それに依存したコードを書くべきではありません。

また、有効なURIではない文字列(たとえば"http://") にもマッチするため、有効なURIかどうかは必要に応じて別途検査してください。

このメソッドは Ruby 2.2 から obsolete です。
警告を有効にして呼び出すと、警告が出力されます。
#%since 3.4
代わりに `URI::RFC2396_PARSER.make_regexp` のように、[m:URI::RFC2396_PARSER] の [m:URI::RFC2396_Parser#make_regexp] を使ってください。
#%end

- **param** `schemes` -- マッチさせたいスキームを、文字列の配列として与えます。

```ruby title="例"
require 'uri'
p URI.regexp =~ "http://www.ruby-lang.org/"  # => 0
```

### def URI.decode_www_form(str, enc=Encoding::UTF_8, separator: '&', use__charset_: false, isindex: false) -> [[String, String]]

文字列から URL-encoded form data をデコードします。

application/x-www-form-urlencoded 形式のデータをデコードし、
[key, value] という形の配列の配列を返します。

enc で指定したエンコーディングの文字列がパーセントエンコードされたものとみなし、エンコーディングを付加します。

このメソッドは
<https://url.spec.whatwg.org/#concept-urlencoded-parser>
にもとづいて実装されています。
そのため既定では「&」区切りのみに対応していて、「;」区切りには対応していません(`separator` で区切りを変えられます)。

```ruby
require 'uri'
ary = URI.decode_www_form("a=1&a=2&b=3")
p ary                 # => [['a', '1'], ['a', '2'], ['b', '3']]
p ary.assoc('a').last # => '1'
p ary.assoc('b').last # => '3'
#%since 3.4
p Hash[ary]           # => {"a" => "2", "b" => "3"}
#%else
p Hash[ary]           # => {"a"=>"2", "b"=>"3"}
#%end
```

`separator` を指定すると、「&」以外の文字列でペアを区切れます。

```ruby
require 'uri'
p URI.decode_www_form('foo=0--bar=1--baz', separator: '--')
# => [["foo", "0"], ["bar", "1"], ["baz", ""]]
p URI.decode_www_form('a=1;b=2', separator: ';')
# => [["a", "1"], ["b", "2"]]
```

`isindex` に真を与えると、最初のペアに「=」がない場合に、その文字列を値、キーを空文字列としたペアとして扱います。

```ruby
require 'uri'
p URI.decode_www_form('hello&a=1')                  # => [["hello", ""], ["a", "1"]]
p URI.decode_www_form('hello&a=1', isindex: true)   # => [["", "hello"], ["a", "1"]]
```

`use__charset_` に真を与えると、キーが `_charset_` で値が有効なエンコーディング名であるペアがあった場合に、`enc` の代わりにそのエンコーディングを使います。

```ruby
require 'uri'
ary = URI.decode_www_form('_charset_=euc-jp&b=%A4%A2', use__charset_: true)
p ary.last.last.encoding.name # => "CP51932"
```

- **param** `str` -- デコード対象の文字列
- **param** `enc` -- エンコーディング
- **param** `separator` -- ペアの区切りとなる文字列。デフォルトは `'&'` です
- **param** `use__charset_` -- 真を与えると、`_charset_` というキーのペアの値を、エンコーディングとして使います。デフォルトは `false` です
- **param** `isindex` -- 真を与えると、最初のペアが「=」を含まない場合に、キーが空文字列で値がその文字列のペアにします。デフォルトは `false` です
- **raise** `ArgumentError` -- `str` が ASCII 文字以外を含む場合に発生します
- **SEE** [m:URI.decode_www_form_component], [m:URI.encode_www_form]

### def URI.decode_www_form_component(str, enc=Encoding::UTF_8) -> String

URL-encoded form data の文字列の各コンポーネントをデコードした文字列を返します。

通常は [m:URI.decode_www_form] を使うほうがよいでしょう。

"+" という文字は空白文字にデコードします。

enc で指定したエンコーディングの文字列がパーセントエンコードされたものとみなし、エンコーディングを付加します。

このメソッドは
<https://www.w3.org/TR/html5/sec-forms.html#urlencoded-form-data>
にもとづいて実装されています。

#%# コンポーネントとは "X=Y&U=V&P=Q" という URL エンコード文字列における
#%# X, Y, U, V, P, Q のこと

```ruby
require 'uri'
enc = URI.encode_www_form_component('Ruby リファレンスマニュアル')
# => "Ruby+%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB"
p URI.decode_www_form_component(enc)
# => "Ruby リファレンスマニュアル"
```

- **param** `str` -- デコード対象の文字列
- **param** `enc` -- エンコーディング
- **raise** `ArgumentError` -- str のフォーマットが不正である場合に発生します
- **SEE** [m:URI.encode_www_form_component], [m:URI.decode_www_form]

### def URI.encode_www_form(enum, enc=nil) -> String

enum から URL-encoded form data を生成します。

HTML5 で定義されている application/x-www-form-urlencoded 形式の文字列を生成します。

enum には通常 [key, value] という形の配列の配列を渡します。
以下の例を見てください。

```ruby
require 'uri'
p URI.encode_www_form([["a", "1"], ["b", "2"], ["c", "x yz"]])
# => "a=1&b=2&c=x+yz"
```

実際には、each のブロック呼び出しで [key, value] の形のデータを渡すものであれば何でも渡すことができます(例えば [c:Hash] など)。

```ruby
require 'uri'
p URI.encode_www_form({"a"=>"1", "b"=>"2", "c"=>"x yz"})
# => "a=1&b=2&c=x+yz"
```

このメソッドは引数のエンコーディングを変換しません。そのため送るデータのエンコーディングを変換したい場合はあらかじめ変換しておいてください(例えば ASCII incompatible なものを
UTF-8 に変換する場合など)。
各要素のエンコーディングがばらばらの場合もあらかじめエンコーディングを揃えてからこのメソッドを使うべきです。

このメソッドはファイルを入力にすることはできません。
ファイルを送りたい場合は multipart/form-data をつかうべきでこのメソッドを使うべきではありません。

このメソッドは内部的に
[m:URI.encode_www_form_component]
を使っています。

このメソッドは
<https://url.spec.whatwg.org/#concept-urlencoded-serializer>
にもとづいて実装されています。

- **param** `enum` -- エンコードするデータ列([key, value] という形のデータの列)
- **param** `enc` -- 指定された場合、パーセントエンコーディングする前に、このエンコーディングに変換
- **SEE** [m:URI.encode_www_form_component], [m:URI.decode_www_form]

### def URI.encode_www_form_component(str, enc=nil) -> String

文字列を URL-encoded form data の1コンポーネントとしてエンコードした文字列を返します。

通常は [m:URI.encode_www_form] を使うほうがよいでしょう。

このメソッドでは *, -, ., 0-9, A-Z, _, a-z, は変換せず、空白は + に変換し、その他は %XX に、変換します。

このメソッドは
<https://www.w3.org/TR/2013/CR-html5-20130806/forms.html#url-encoded-form-data>
にもとづいて実装されています。

```ruby
require 'uri'
p URI.encode_www_form_component('Ruby リファレンスマニュアル')
# => "Ruby+%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB"
```

- **param** `str` -- エンコードする文字列
- **param** `enc` -- 指定された場合、パーセントエンコーディングする前に、strをこのエンコーディングに変換
- **SEE** [m:URI.decode_www_form_component], [m:URI.encode_www_form]

### def URI.for(scheme, *arguments, default: URI::Generic) -> URI::Generic

scheme と arguments から新しい URI オブジェクトを生成して返します。

scheme を大文字にしたものが [m:URI.scheme_list] に登録されていれば、そのクラスのインスタンスを生成します。登録されていない場合は default で指定したクラスを使います。arguments はそのクラスの `new` にそのまま渡されます。

- **param** `scheme` -- 生成する URI の scheme を文字列で指定します。
- **param** `arguments` -- 構成要素を、生成に使うクラスの `new` に渡す引数と同じ形式で指定します。
- **param** `default` -- scheme に対応するクラスが登録されていない場合に使うクラスを指定します。省略した場合は `URI::Generic` です。

```ruby title="例"
require 'uri'
values = ["john.doe", "www.example.com", "123", nil, "/forum/questions/", nil, "tag=networking&order=newest", "top"]
p URI.for('https', *values)
# => #<URI::HTTPS https://john.doe@www.example.com:123/forum/questions/?tag=networking&order=newest#top>
p URI.for('foo', *values, default: URI::HTTP)
# => #<URI::HTTP foo://john.doe@www.example.com:123/forum/questions/?tag=networking&order=newest#top>
```

- **SEE** [m:URI.scheme_list], [c:URI::Generic]
#%since 3.1
- **SEE** [m:URI.register_scheme]

#%end

#%since 3.1
### def URI.register_scheme(scheme, klass) -> Class

klass を、scheme という文字列で表される URI のスキームに対応するクラスとして登録します。

以後、この scheme を使って [m:URI.parse] や [m:URI.for] を呼び出すと、klass のインスタンスが生成されるようになります。

#%since 4.0
`scheme` を大文字にした文字列は、`+`・`-`・`.` を含められることを除けば、Ruby の定数名として有効なものでなければなりません。
#%end
#%version 3.2...4.0
`scheme` を大文字にした文字列は、Ruby の定数名として有効なものでなければなりません。そのため、`+`・`-`・`.` を含むスキームは登録できません。
#%end
#%until 3.2
Ruby 3.1.3 以前では、`scheme` は大文字にされないので、`scheme` そのものが Ruby の定数名として有効なもの(大文字で始まる文字列)でなければなりません。Ruby 3.1.4 以降では、`scheme` を大文字にした文字列が定数名として有効であれば登録できます。どちらの場合も、`+`・`-`・`.` を含むスキームは登録できません。
#%end

- **param** `scheme` -- 登録するスキーム名を文字列で指定します。
- **param** `klass` -- scheme に対応させるクラスを指定します。
- **return** -- 引数 klass をそのまま返します。
- **raise** `NameError` -- `scheme` を大文字にした文字列が、定数名として使えない場合に発生します。
#%since 4.0
- **raise** `ArgumentError` -- `scheme` が ASCII 文字以外を含む場合に発生します。
#%end

```ruby title="例"
require 'uri'
p URI.register_scheme('MS_SEARCH', URI::Generic) # => URI::Generic
p URI.scheme_list['MS_SEARCH']                   # => URI::Generic
#%since 4.0

URI.register_scheme('COAP+TCP', URI::Generic)
p URI.scheme_list['COAP+TCP']                    # => URI::Generic
#%end
```

- **SEE** [m:URI.scheme_list]

#%end

### def URI.scheme_list -> {String => Class}
{: since="1.9.1"}

定義されているスキームとクラスの対応をハッシュで返します。

キーはスキーム名を表す大文字の文字列、値は対応する [c:URI::Generic] のサブクラスです。

```ruby title="例"
require 'uri'
p URI.scheme_list.keys.sort
#%since 3.2
# => ["FILE", "FTP", "HTTP", "HTTPS", "LDAP", "LDAPS", "MAILTO", "WS", "WSS"]
#%else
#%since 3.1
# => ["FILE", "FTP", "HTTP", "HTTPS", "LDAP", "LDAPS", "MAILTO", "WS"]
#%else
# => ["FILE", "FTP", "HTTP", "HTTPS", "LDAP", "LDAPS", "MAILTO"]
#%end
#%end
p URI.scheme_list["HTTP"]
# => URI::HTTP
```

#%since 3.1
- **SEE** [m:URI.register_scheme]

#%end

#%since 3.4
### def URI.parser=(parser = URI::RFC3986_PARSER)

`self` が使うデフォルトのパーサを設定します。

#%since 4.0
このメソッドを呼び出すと、[m:URI.parse] や [m:URI.split] などが使うパーサ([c:URI::RFC3986_Parser] または [c:URI::RFC2396_Parser] のインスタンス)が切り替わります。同時に [m:URI::PARSER]・[m:URI::Parser] や、パーサが提供する正規表現に対応する定数群も、指定したパーサのものに更新されます。
#%else
このメソッドを呼び出すと、[m:URI::Parser] や、パーサが提供する正規表現に対応する定数群が、指定したパーサ([c:URI::RFC3986_Parser] または [c:URI::RFC2396_Parser] のインスタンス)のものに更新されます。[m:URI.parse] が返すオブジェクトの [m:URI::Generic#parser] は、[c:URI::RFC3986_Parser] のインスタンスのままです。
#%end

- **param** `parser` -- 設定するパーサを、[c:URI::RFC3986_Parser] または [c:URI::RFC2396_Parser] のインスタンスで指定します。省略した場合は [m:URI::RFC3986_PARSER] を設定します。

```ruby title="例"
require 'uri'
URI.parser = URI::RFC2396_PARSER
#%since 4.0
p URI::PARSER.class      # => URI::RFC2396_Parser
#%else
p URI::Parser            # => URI::RFC2396_Parser
#%end
URI.parser = URI::RFC3986_PARSER
#%since 4.0
p URI::PARSER.class      # => URI::RFC3986_Parser
#%else
p URI::Parser            # => URI::RFC3986_Parser
#%end
```

#%end

#%since 3.2
### def URI.decode_uri_component(str, enc=Encoding::UTF_8) -> String

パーセントエンコードされた文字列 str をデコードした文字列を返します。

[m:URI.decode_www_form_component] と同様の変換を行いますが、"+" という文字はデコードせずそのまま残す点が異なります。

enc で指定したエンコーディングの文字列がパーセントエンコードされたものとみなし、返り値にそのエンコーディングを付加します。

- **param** `str` -- デコード対象の文字列です。
- **param** `enc` -- 変換先のエンコーディングです。
- **raise** `ArgumentError` -- str のパーセントエンコーディングの書式が不正である場合に発生します。

```ruby title="例"
require 'uri'
p URI.decode_uri_component('a+b%20c') # => "a+b c"
```

- **SEE** [m:URI.encode_uri_component], [m:URI.decode_www_form_component]

#%end

#%since 3.2
### def URI.encode_uri_component(str, enc=nil) -> String

文字列 str をパーセントエンコードした文字列を返します。

[m:URI.encode_www_form_component] と同様の変換を行いますが、空白文字 " " を "+" ではなく "%20" に変換する点が異なります。

- **param** `str` -- エンコードする文字列です。
- **param** `enc` -- 指定された場合、パーセントエンコーディングする前に、str をこのエンコーディングに変換します。

```ruby title="例"
require 'uri'
p URI.encode_uri_component('Ruby is fun+test') # => "Ruby%20is%20fun%2Btest"
```

- **SEE** [m:URI.decode_uri_component], [m:URI.encode_www_form_component]

#%end

## Constants

### const UNSAFE -> Regexp

URIとして指定できない文字にマッチする正規表現

```text
/[^\-_.!~*'()a-zA-Z\d;\/?:@&=+$,\[\]]/
```

です。

#%since 3.4
この定数は obsolete です。警告を有効にして参照すると、警告が出力されます。代わりに `URI::RFC2396_PARSER.regexp[:UNSAFE]` を使ってください。

#%end

### const DEFAULT_PARSER -> URI::RFC2396_Parser | URI::RFC3986_Parser

[c:URI::Generic] のコンストラクタの `parser` 引数などで、既定のパーサとして使われるオブジェクトです。

#%since 3.4
[m:URI::RFC3986_PARSER] と同じオブジェクト([c:URI::RFC3986_Parser] のインスタンス)です。
#%else
[c:URI::RFC2396_Parser] のインスタンスです。
#%end

```ruby title="例"
require 'uri'
#%since 3.4
p URI::DEFAULT_PARSER.class # => URI::RFC3986_Parser
#%else
p URI::DEFAULT_PARSER.class # => URI::RFC2396_Parser
#%end
```

### const RFC3986_PARSER -> URI::RFC3986_Parser
{: since="2.2.0"}

[rfc:3986] にもとづくパーサ([c:URI::RFC3986_Parser] のインスタンス)です。

#%since 3.4
### const RFC2396_PARSER -> URI::RFC2396_Parser

[RFC:2396] にもとづくパーサ([c:URI::RFC2396_Parser] のインスタンス)です。

#%end

#%since 4.0
### const PARSER -> URI::RFC2396_Parser | URI::RFC3986_Parser

[m:URI.parser=] で設定された、現在のパーサです。

[m:URI.parser=] を呼び出していない場合は [c:URI::RFC3986_Parser] のインスタンス([m:URI::RFC3986_PARSER] と同じオブジェクト)です。

```ruby title="例"
require 'uri'
p URI::PARSER.class # => URI::RFC3986_Parser
```

#%end

### const Parser -> Class

パーサのクラスです。

#%since 3.4
デフォルトでは [c:URI::RFC3986_Parser] です。[m:URI.parser=] を呼び出すと、設定したパーサのクラスに変わります。
#%else
[c:URI::RFC2396_Parser] です。
#%end

```ruby title="例"
require 'uri'
#%since 3.4
p URI::Parser # => URI::RFC3986_Parser
#%else
p URI::Parser # => URI::RFC2396_Parser
#%end
```
