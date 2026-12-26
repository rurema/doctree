---
library: uri
---
# class URI::File < URI::Generic

file URI を表すクラスです。

file URI は [RFC:8089] で定義されています。

このクラスでは userinfo と port は無視されます。そのため [m:URI::Generic#userinfo=]・[m:URI::Generic#user=]・[m:URI::Generic#password=] で設定しようとすると [c:URI::InvalidURIError] が発生し、[m:URI::Generic#port=] で設定しても port は変化しません。

```ruby title="例"
require 'uri'
u = URI.parse("file://user@example.com:8080/etc/hosts")
p u        # => #<URI::File file://example.com/etc/hosts>
p u.port   # => nil
begin
  u.user = "alice"
rescue URI::InvalidURIError
  puts "InvalidURIError"
end
# => InvalidURIError
```

## Class Methods

### def URI::File.build(ary)     -> URI::File
### def URI::File.build(hash)    -> URI::File
{: since="2.6.0"}

引数で与えられた URI 構成要素から URI::File オブジェクトを生成します。
引数の正当性を検査します。

受け付ける構成要素は host と path です。

path には [c:File] などから得た文字列をそのまま渡さず、パーセントエンコードしてから渡してください。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は次の順です。
  ```text
        [host, path]
  ```
- **param** `hash` -- 構成要素を表すハッシュを与えます。ハッシュのキーは :host, :path のいずれかです。

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

```ruby title="例"
require 'uri'
p URI::File.build(['host.example.com', '/path/file.zip']).to_s
# => "file://host.example.com/path/file.zip"
p URI::File.build({:host => 'host.example.com', :path => '/ruby/src'}).to_s
# => "file://host.example.com/ruby/src"
p URI::File.build({:path => '/path/my%20file.txt'}).to_s
# => "file:///path/my%20file.txt"
```

## Constants

### const COMPONENT -> [Symbol]
{: since="2.6.0"}

[c:URI::File] で利用可能なコンポーネントの一覧です。

```ruby title="例"
require 'uri'
p URI::File::COMPONENT # => [:scheme, :host, :path]
```

### const DEFAULT_PORT -> nil
{: since="2.6.0"}

[c:URI::File] のデフォルトポート(nil)です。
