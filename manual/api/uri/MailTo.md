---
library: uri
---
# class URI::MailTo < URI::Generic

mailto URI を表すクラスです。[RFC:2368]。

## Class Methods

### def URI::MailTo.build(ary)     -> URI::MailTo
### def URI::MailTo.build(hash)    -> URI::MailTo

引数で与えられた URI 構成要素から URI::MailTo オブジェクトを生成します。
引数の正当性をチェックします。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は次の順です。
  ```text
        [to, headers]
  ```
           headers は、以下のような文字列か配列で与えます。
  ```text
        "subject=subscribe&cc=addr"
        [["subject", "subscribe"], ["cc", "addr"]]
  ```

- **param** `hash` -- 構成要素をハッシュで与えます。ハッシュのキーは :to, :headers です。ハッシュの値は ary と同様です。

- **raise** `URI::InvalidComponentError` -- 不正な引数に対して発生します。

### def URI::MailTo.new(scheme, userinfo, host, port, registry, path, opaque, query, fragment, parser = URI::DEFAULT_PARSER, arg_check = false)    -> URI::MailTo

汎用的な構成要素から URI::MailTo オブジェクトを生成します。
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

- **raise** `URI::InvalidURIError` -- `registry` に nil 以外を与えた場合に発生します。

- **raise** `URI::InvalidComponentError` -- `opaque` が mailto URI の形式でない場合に発生します。また、`arg_check` が真で、各要素が適合しない場合に発生します。

## Instance Methods

### def to         -> String

自身の e-mail アドレスを文字列で返します。

```ruby title="例"
require 'uri'
p URI("mailto:nospam@example.com").to     # => "nospam@example.com"
```

### def to=(s)

自身の e-mail アドレスを文字列で設定します。

- **param** `s` -- 自身の e-mail アドレスを文字列で指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

```ruby title="例"
require 'uri'
m = URI("mailto:nospam@example.com")
m.to = "nospaaaam@example.com"
p m                                        # => #<URI::MailTo mailto:nospaaaam@example.com>
```

### def headers        -> [[String]]

自身のヘッダーを文字列の配列の配列として返します。

```ruby title="例"
require 'uri'
m = URI("mailto:ruby-list@ruby-lang.org?subject=subscribe&cc=myaddr")
p m.headers # => [["subject", "subscribe"], ["cc", "myaddr"]]
```

### def headers=(s)

自身のヘッダーを文字列で設定します。

- **param** `s` -- ヘッダーを表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

```ruby title="例"
require 'uri'
m = URI("mailto:nospam@example.com")
m.headers = "subject=hello%20hello"
p m.to_s # => "mailto:nospam@example.com?subject=hello%20hello"
```

### def to_mailtext      -> String
### def to_rfc822text    -> String

URI オブジェクトからメールテキスト文字列を生成します。

```text title="例"
require 'uri'
p mailto = URI("mailto:ruby-list@ruby-lang.org?subject=subscribe&cc=myaddr")
print mailto.to_mailtext

=> #<URI::MailTo mailto:ruby-list@ruby-lang.org?subject=subscribe&cc=myaddr>
   To: ruby-list@ruby-lang.org
   Subject: subscribe
   Cc: myaddr
```

## Constants

### const COMPONENT -> [Symbol]

[c:URI::MailTo] で利用可能なコンポーネントの一覧です。

```ruby title="例"
require 'uri'
p URI::MailTo::COMPONENT # => [:scheme, :to, :headers]
```

### const DEFAULT_PORT -> nil

[c:URI::MailTo] のデフォルトポート(nil)です。
