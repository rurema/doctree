---
library: uri
---
# class URI::LDAP < URI::Generic

LDAP URI を表すクラスです。[RFC:2255] (Obsoleted by [RFC:4510], [RFC:4516])。

```text
ldap://<host>/<dn>[?<attrs>[?<scope>[?<filter>[?<extensions>]]]]
```

## Class Methods

### def URI::LDAP.build(ary)   -> URI::LDAP
### def URI::LDAP.build(hash)  -> URI::LDAP

引数で与えられた URI 構成要素から URI::LDAP オブジェクトを生成します。
引数の正当性を検査します。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は次の順です。
  ```text
        [:host, :port, :dn, :attributes, :scope, :filter, :extensions]
  ```
- **param** `hash` -- 構成要素を表すハッシュを与えます。ハッシュのキーは 
  ```text
              :host, :port, :dn, :attributes, :scope, :filter, :extensions 
  ```
            のいずれかです。

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

```ruby title="例"
require 'uri'
p URI::LDAP.build(["example.com", "1", "/a", "b", "c", "d", "e=f"]).to_s   
# => "ldap://example.com:1/a?b?c?d?e=f"
```

### def URI::LDAP.new(scheme, userinfo, host, port, registry, path, opaque, query, fragment, parser = URI::DEFAULT_PARSER, arg_check = false)   -> URI::LDAP

汎用的な構成要素から URI::LDAP オブジェクトを生成します。
build と異なり、デフォルトでは引数の正当性を検査しません。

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

- **param** `arg_check` -- 真が与えられた場合は、各引数が字句規則に適合しているか否かを検査します。適合しない場合は例外 URI::InvalidComponentError が起ります。

- **raise** `URI::InvalidURIError` -- `registry` または `fragment` に nil 以外を与えた場合に発生します。

- **raise** `URI::InvalidComponentError` -- `arg_check` が真で、各要素が適合しない場合に発生します。

## Instance Methods

### def dn    -> String

自身の Distinguished Name を文字列で返します。

### def dn=(s)

自身の Distinguished Name を文字列で設定します。

- **param** `s` -- 自身の Distinguished Name を文字列で指定します。

### def attributes    -> String | nil

自身の Attribute を文字列で返します。設定されていない場合は nil を返します。

### def attributes=(s)

自身の Attribute を文字列で設定します。

- **param** `s` -- 自身の Attribute を文字列で設定します。

### def scope    -> String | nil

自身の Scope を文字列で返します。設定されていない場合は nil を返します。

### def scope=(s)

自身の Scope を文字列で設定します。

- **param** `s` -- 自身の Scope を文字列で設定します。

### def filter    -> String | nil

自身の filter を文字列で返します。設定されていない場合は nil を返します。

### def filter=(s)

自身の filter を文字列で設定します。

- **param** `s` -- 自身の filter を文字列で設定します。

### def extensions    -> String | nil

自身の extensions を文字列で返します。設定されていない場合は nil を返します。

### def extensions=(s)

自身の extensions を文字列で設定します。

- **param** `s` -- 自身の extensions を文字列で設定します。

## Constants

### const COMPONENT -> [Symbol]

[c:URI::LDAP] で利用可能なコンポーネントの一覧です。

```ruby title="例"
require 'uri'
p URI::LDAP::COMPONENT
# => [:scheme, :host, :port, :dn, :attributes, :scope, :filter, :extensions]
```

### const DEFAULT_PORT -> Integer

デフォルトのポート (389) です。

### const SCOPE -> [String]

検索の起点に対する範囲として指定できる文字列の配列です。

```ruby title="例"
require 'uri'
p URI::LDAP::SCOPE # => ["one", "sub", "base"]
```

- **SEE** [m:URI::LDAP::SCOPE_BASE], [m:URI::LDAP::SCOPE_ONE], [m:URI::LDAP::SCOPE_SUB]

### const SCOPE_BASE -> String

範囲として、起点となる Base DN だけを指定する `"base"` です。

### const SCOPE_ONE -> String

範囲として、Base DN の 1 つ下のレベルを指定する `"one"` です。Base DN 自身と、それより下のエントリは含みません。

### const SCOPE_SUB -> String

範囲として、サブツリー(すべてのレベルのすべてのエントリ)を指定する `"sub"` です。
