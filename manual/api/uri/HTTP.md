---
library: uri
---
# class URI::HTTP < URI::Generic

HTTP URI を表すクラスです。

## Class Methods

### def URI::HTTP.build(ary)     -> URI::HTTP
### def URI::HTTP.build(hash)    -> URI::HTTP

引数で与えられた URI 構成要素から URI::HTTP オブジェクトを生成します。
引数の正当性を検査します。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は次の順です。
  ```text
        [userinfo, host, port, path, query, fragment]
  ```
- **param** `hash` -- 構成要素を表すハッシュを与えます。ハッシュのキーは  :scheme, :userinfo, :host, :port, :path, :query, :fragment のいずれかです。

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

```ruby title="例"
require 'uri'
newuri = URI::HTTP.build({:host => 'www.example.com', :path => '/foo/bar'})  
newuri = URI::HTTP.build([nil, "www.example.com", nil, "/path", "query", 'fragment'])
```

### def URI::HTTP.new(scheme, userinfo, host, port, registry, path, opaque, query, fragment, parser = URI::DEFAULT_PARSER, arg_check = false)     -> URI::HTTP

汎用的な構成要素から URI::HTTP オブジェクトを生成します。build
と異なり、デフォルトでは引数の正当性を検査しません。

- **param** `scheme` -- 構成要素を表す文字列を与えます。

- **param** `userinfo` -- 構成要素を表す文字列を与えます。

- **param** `host` -- 構成要素を表す文字列を与えます。

- **param** `port` -- 構成要素を表す文字列を与えます。

- **param** `registry` -- nil を与えます。

- **param** `path` -- 構成要素を表す文字列を与えます。

- **param** `opaque` -- 構成要素を表す文字列を与えます。

- **param** `query` -- 構成要素を表す文字列を与えます。

- **param** `fragment` -- 構成要素を表す文字列を与えます。

- **param** `parser` -- 内部で使用する URI パーサを与えます。

- **param** `arg_check` -- 真が与えられた場合は、各引数が字句規則に適合しているか否かを検査します。適合しな い場合は例外 URI::InvalidComponentError が起ります。

- **raise** `URI::InvalidURIError` -- registry に nil 以外を与えた時に発生します。デフォルトでは引数の正当性は、これ以外 検査しません。

- **raise** `URI::InvalidComponentError` -- `arg_check` が真で、各要素が適合しない場合に発生します。

## Instance Methods

### def request_uri     -> String

自身の「path + '?' + query」を文字列で返します。
query が nil である場合は、自身の path を返します。

path が空である場合には、path は「'/'」であるとします。

```ruby title="例"
require 'uri'
u = URI("http://example.com/search?q=xxx")
p u.request_uri                                  # => "/search?q=xxx"
```

#%since 3.1
### def authority -> String

[RFC:3986] の Section 3.2 で定義されている authority を文字列で返します。

port が [m:URI::Generic.default_port] と同じ場合は host だけを返します。そうでない場合は "host:port" という形式の文字列を返します。

```ruby title="例"
require 'uri'
p URI::HTTP.build(host: 'www.example.com', path: '/foo/bar').authority
# => "www.example.com"
p URI::HTTP.build(host: 'www.example.com', port: 8000, path: '/foo/bar').authority
# => "www.example.com:8000"
p URI::HTTP.build(host: 'www.example.com', port: 80, path: '/foo/bar').authority
# => "www.example.com"
```

- **SEE** [m:URI::HTTP#origin], [m:URI::Generic.default_port]

#%end

#%since 3.1
### def origin -> String

[RFC:6454] で定義されている origin を文字列で返します。

"scheme://authority" という形式の文字列になります。

```ruby title="例"
require 'uri'
p URI::HTTP.build(host: 'www.example.com', path: '/foo/bar').origin
# => "http://www.example.com"
p URI::HTTP.build(host: 'www.example.com', port: 8000, path: '/foo/bar').origin
# => "http://www.example.com:8000"
p URI::HTTPS.build(host: 'www.example.com', path: '/foo/bar').origin
# => "https://www.example.com"
```

- **SEE** [m:URI::HTTP#authority]

#%end

## Constants

### const COMPONENT -> [Symbol]

[c:URI::HTTP] で利用可能なコンポーネントの一覧です。

```ruby title="例"
require 'uri'
p URI::HTTP::COMPONENT # => [:scheme, :userinfo, :host, :port, :path, :query, :fragment]
```

### const DEFAULT_PORT -> Integer

デフォルトのポート (80) です。

# class URI::HTTPS < URI::HTTP

HTTPS URI を表すクラスです。

## Constants

### const DEFAULT_PORT -> Integer

デフォルトのポート (443) です。
