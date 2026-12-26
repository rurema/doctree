---
library: uri
---
#%since 3.1
# class URI::WS < URI::Generic

WebSocket の ws URI を表すクラスです。

ws URI の構文は [RFC:6455] の Section 3 で定義されています。

なお、Ruby の URI ライブラリでは、ws URI にユーザー名とパスワードを含めることができます。これは RFC では認められていませんが、MS04-004 のセキュリティ更新より前の Internet Explorer 5 と 6 でサポートされていました。

## Class Methods

### def URI::WS.build(ary)     -> URI::WS
### def URI::WS.build(hash)    -> URI::WS

引数で与えられた URI 構成要素から URI::WS オブジェクトを生成します。
引数の正当性を検査します。

受け付ける構成要素は userinfo, host, port, path, query です。

userinfo を渡すと、[RFC:1738] に照らして不正な ws URI が生成されます。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は次の順です。
  ```text
        [userinfo, host, port, path, query]
  ```
- **param** `hash` -- 構成要素を表すハッシュを与えます。ハッシュのキーは :scheme, :userinfo, :host, :port, :path, :query のいずれかです。

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

```ruby title="例"
require 'uri'
p URI::WS.build(host: 'www.example.com', path: '/foo/bar')
# => #<URI::WS ws://www.example.com/foo/bar>
p URI::WS.build([nil, "www.example.com", nil, "/path", "query"])
# => #<URI::WS ws://www.example.com/path?query>
```

## Instance Methods

### def request_uri     -> String

自身の「path + '?' + query」を文字列で返します。
query が nil である場合は、自身の path を返します。

path が空である場合には、path は「'/'」であるとします。

```ruby title="例"
require 'uri'
uri = URI::WS.build(path: '/foo/bar', query: 'test=true')
p uri.request_uri # => "/foo/bar?test=true"
p URI.parse("ws://example.com").request_uri # => "/"
```

## Constants

### const COMPONENT -> [Symbol]

[c:URI::WS] で利用可能なコンポーネントの一覧です。

```ruby title="例"
require 'uri'
p URI::WS::COMPONENT # => [:scheme, :userinfo, :host, :port, :path, :query]
```

### const DEFAULT_PORT -> Integer

デフォルトのポート (80) です。

#%end

#%since 3.2
# class URI::WSS < URI::WS

WebSocket の wss URI を表すクラスです。

wss URI のデフォルトのポートは 443 で、スキームが `ws:` ではなく `wss:` になる点を除いて、[c:URI::WS] と同じです。

```ruby title="例"
require 'uri'
p URI.parse("wss://example.com/chat?a=1") # => #<URI::WSS wss://example.com/chat?a=1>
p URI.parse("wss://example.com/chat?a=1").port # => 443
```

## Constants

### const DEFAULT_PORT -> Integer

デフォルトのポート (443) です。

#%end
