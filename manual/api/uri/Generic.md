---
library: uri
include:
  - URI
---
# class URI::Generic

すべての URI クラスの基底クラスです。

hash と eql? が再定義されているため、[c:Hash] のキーとして利用できます。

## Class Methods

### def URI::Generic.default_port    -> Integer | nil

スキームに対応するデフォルトのポート番号を整数で返します。

```ruby
require 'uri'
p URI::Generic.default_port   # => nil
p URI::FTP.default_port       # => 21
p URI::HTTP.default_port      # => 80
p URI::HTTPS.default_port     # => 443
p URI::LDAP.default_port      # => 389
p URI::LDAPS.default_port     # => 636
p URI::MailTo.default_port    # => nil
```

### def URI::Generic.component     -> [Symbol]

URI の構成要素を表すシンボルの配列を返します。

```ruby
require 'uri'
p URI::Generic.component
p URI::MailTo.component
  
# => [:scheme, :userinfo, :host, :port, :registry, :path, :opaque, :query, :fragment]
# => [:scheme, :to, :headers]
```

### def URI::Generic.use_registry    -> bool

構成要素 registry を受け付けるなら true を返します。
URI::Generic クラスでは false です。

### def URI::Generic.build2(ary)     -> URI::Generic
### def URI::Generic.build2(hash)    -> URI::Generic

URI::Generic.build と同じですが、例外 URI::InvalidComponentError
が発生した場合に、引数の各要素をエスケープして再度 build を試みます。

- **param** `ary` -- 構成要素を表す文字列の配列を与えます。要素は以下の順です。
  ```text
        [scheme, userinfo, host, port, registry, path, opaque, query, fragment]
  ```

- **param** `hash` --  構成要素を表すハッシュを与えます。ハッシュのキーはシンボルは以下のいずれかです。 ハッシュの値は文字列で与えます。
  ```text
        :scheme, :userinfo, :host, :port, :registry, :path, :opaque, :query, :fragment 
  ```

### def URI::Generic.build(ary)     -> URI::Generic
### def URI::Generic.build(hash)    -> URI::Generic

引数で与えられた URI 構成要素から URI::Generic オブジェクトを生成します。

- **param** `ary` -- 構成要素を表す配列を与えます。要素は以下の順です。
  ```text
        [scheme, userinfo, host, port, registry, path, opaque, query, fragment]
  ```

- **param** `hash` --  構成要素を表すハッシュを与えます。ハッシュのキーはシンボルは以下のいずれかです。
             ハッシュの値は文字列で与えます。
  ```text
        :scheme ,:userinfo, :host, :port, :registry, :path, :opaque, :query, :fragment 
  ```

- **raise** `URI::InvalidComponentError` -- 各要素が適合しない場合に発生します。

### def URI::Generic.new(scheme, userinfo, host, port, registry, path, opaque, query, fragment, parser = URI::DEFAULT_PARSER, arg_check = false)    -> URI::Generic

各引数を成分とする URI::Generic オブジェクトを生成して返します。

- **param** `scheme` -- 構成要素 scheme を表す文字列を与えます。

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

- **raise** `URI::InvalidComponentError` -- `arg_check` が真で、各要素が適合しない場合に発生します。

## Instance Methods

### def default_port     -> Integer | nil

self.class.default_port を返します。

- **SEE** [m:URI::Generic.default_port]

### def component     -> [Symbol]

self.class.component を返します。

- **SEE** [m:URI::Generic.component]

### def scheme    -> String | nil

自身の scheme を文字列で返します。設定されていない場合は nil を返します。

### def scheme=(s)

自身の scheme を設定します。

- **param** `s` -- 自身の scheme を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

### def userinfo    -> String | nil

自身の userinfo を "username:password" という形式の文字列で返します。
設定されていない場合は nil を返します。

### def userinfo=(s)

自身の userinfo を設定します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、`s` に password を含めなかった場合、設定済みの password は破棄されます。

#%end
- **param** `s` -- 自身の userinfo を "username" か "username:password" という形式の文字列、あるいは
         [username, password] という形式の文字列の配列で指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と userinfo を同時に設定した場合に発生します。

```ruby title="例"
require 'uri'
u = URI('http://example.com/')
u.userinfo = 'hoge-san:jfae82kj'
p u.to_s                             # => "http://hoge-san:jfae82kj@example.com/"
  
u.userinfo = 'oreore'
#%since 4.0
p u.to_s                             # => "http://oreore@example.com/"
#%else
p u.to_s                             # => "http://oreore:jfae82kj@example.com/"
#%end

u.userinfo = ['you', 'akakfd']
p u.to_s                             # => "http://you:akakfd@example.com/"
```

### def user    -> String | nil

自身の userinfo を文字列で返します。

userinfo が「username:password」の形式である場合は、username 部を返します。
設定されていない場合は nil を返します。

### def user=(s)

自身の user を設定します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、設定済みの password は破棄されます。

#%end
- **param** `s` -- 自身の user を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と user を同時に設定した場合に発生します。

### def password    -> String | nil

自身の password を文字列で返します。設定されていない場合は nil を返します。

### def password=(s)

自身の password を設定します。

自身に user が設定されていない場合には例外が発生します。

- **param** `s` -- 自身の password を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と password を同時に設定した場合に発生します。また、user が設定されていないのに password を設定した場合に発生します。

### def host    -> String | nil

自身の host を文字列で返します。設定されていない場合は nil を返します。

- **SEE** [m:URI::Generic#hostname]

### def host=(s)

自身の host を設定します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、設定済みの userinfo は破棄されます。

#%end
- **param** `s` -- 自身の host を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と host を同時に設定した場合に発生します。

- **SEE** [m:URI::Generic#hostname=]

### def port     -> Integer | nil

自身の port を整数で返します。設定されていない場合は nil を返します。

### def port=(s)

自身の port を設定します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、設定済みの userinfo は破棄されます。

#%end
- **param** `s` -- 自身の port を表す文字列か整数を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と port を同時に設定した場合に発生します。

### def hostname -> String | nil

自身の hostname を文字列で返します。また、[m:URI::Generic#host] が設定されていない場合は nil を返します。

このメソッドは [m:URI::Generic#host] に IPv6 アドレスが設定されていた場合はブラケットを削除した文字列を返しますがそれ以外は同じ文字列を返します。

```ruby
require 'uri'
u = URI("http://[::1]/bar")
p u.hostname      # => "::1"
p u.host          # => "[::1]"
```

### def hostname=(s)

自身の hostname を設定します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、[m:URI::Generic#host=] と同様に、設定済みの userinfo は破棄されます。

#%end
このメソッドは引数に IPv6 アドレスを設定した場合は
[m:URI::Generic#host] にブラケットを追加した文字列を設定しますがそれ以外は同じ処理を行います。

```ruby
require 'uri'
u = URI("http://foo/bar")
p u.to_s                  # => "http://foo/bar"
u.hostname = "::1"
p u.to_s                  # => "http://[::1]/bar"
```

- **param** `s` -- 自身の hostname を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と host を同時に設定した場合に発生します。

### def registry    -> nil

常に nil を返します。

### def registry=(s)

registry は設定できません。呼び出すと常に例外 [c:URI::InvalidURIError] が発生します。

- **param** `s` -- 自身の registry を表す文字列を指定します。

- **raise** `URI::InvalidURIError` -- 常に発生します。

### def path     -> String | nil

自身の path を文字列で返します。設定されていない場合は nil を返します。

```ruby
require 'uri'
p URI('http://example.com/hoge').path       # => "/hoge"
p URI('http://example.com').path            # => ""
p URI('mailto:nospam@localhost').path       # => nil
p URI('ftp://example.com/foo').path    # => 'foo'
p URI('ftp://example.com/%2Ffoo').path # => '/foo'
```

### def path=(s)

自身の path を設定します。

- **param** `s` -- 自身の path を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` -- opaque と path を同時に設定した場合に発生します。

### def query     -> String | nil

自身の query を文字列で返します。設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
p URI('http://example.com/?hoge').query   # => "hoge"
```

### def query=(s)

自身の query を設定します。

- **param** `s` -- 自身の query を表す文字列を指定します。

- **raise** `URI::InvalidURIError` -- opaque と query を同時に設定した場合に発生します。また、`s` に `%zz` のように `%` の直後の 2 文字がどちらも 16 進数字でない並びが含まれる場合に発生します。

### def opaque     -> String | nil

自身の opaque を文字列で返します。設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
p URI('http://example.com/').opaque       # => nil
p URI('mailto:nospam@localhost').opaque   # => "nospam@localhost"
p URI('urn:ietf:rfc:1149').opaque         # => "ietf:rfc:1149"
```

### def opaque=(s)

自身の opaque を設定します。

- **param** `s` -- 自身の opaque を表す文字列を指定します。

- **raise** `URI::InvalidComponentError` -- 不正な引数 s に対して発生します。

- **raise** `URI::InvalidURIError` --  opaque とヒエラルキーパートを同時に設定した場合に発生します。

### def fragment     -> String | nil

自身の fragment を文字列で返します。設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
u = URI('http://example.com/#frgmt')
p u.fragment                                # => "frgmt"
```

### def fragment=(s)

自身の fragment を設定します。

- **param** `s` -- 自身の fragment を表す文字列を指定します。

### def hierarchical?    -> bool

自身に path が設定されているなら true を返します。そうでない場合は false を返します。

### def absolute     -> bool
### def absolute?    -> bool

自身に scheme が設定されているなら true を返します。そうでない場合は false を返します。

```ruby title="例"
require 'uri'
p URI('http://example.com/').absolute?    # => true
p URI('./').absolute?                     # => false
```

### def relative?    -> bool

自身に scheme が設定されていないなら true を返します。そうでない場合は false を返します。

```ruby title="例"
require 'uri'
p URI('http://example.com/').relative?    # => false
p URI('./').relative?                     # => true
```

### def merge!(rel)    -> self | nil

与えられたパス rel を自身へ連結します。
連結しても自身が変化しなかった場合は nil を返します。

#%since 3.2
Ruby 3.2.10、3.3.10、3.4.7 以降では、自身が変化した場合、設定済みの userinfo は破棄されます。[m:URI::Generic#merge] が返すオブジェクトでは破棄されません。

#%end
[rfc:2396] の Section 5.2 の仕様に従います。
rel が文字列の場合は URI.parse(rel) によって、URI に変換してから連結します。

- **param** `rel` -- 連結したいパスを文字列か URI オブジェクトで与えます。

- **raise** `URI::BadURIError` -- 自身と `rel` がどちらも相対 URI の場合に発生します。

```ruby title="例"
require 'uri'
u = URI('http://example.com/')
u.merge!('/foo/bar.html')
p u.to_s                                   # => "http://example.com/foo/bar.html"
```

### def merge(rel)     -> URI::Generic
### def +(rel)         -> URI::Generic

自身と与えられたパス rel を連結した新しい URI オブジェクトを生成して返します。

[RFC:3986] の Section 5.2 の仕様に従います。
rel が文字列の場合は URI.parse(rel) によって、URI に変換してから連結します。

- **param** `rel` -- 連結したいパスを文字列か URI オブジェクトで与えます。

- **raise** `URI::BadURIError` -- 自身と `rel` がどちらも相対 URI の場合に発生します。

```ruby title="例"
require 'uri'
p URI('http://example.com/') + '/foo/bar.html'
# => #<URI::HTTP http://example.com/foo/bar.html>
p URI('http://a/b/c/d;p?q').merge('?y')             # => #<URI::HTTP http://a/b/c/d;p?y>
p URI('http://a/b/c/d;p?q').merge('/./g')           # => #<URI::HTTP http://a/g>
p URI('http://a/b/c/d;p?q').merge('/../g')          # => #<URI::HTTP http://a/g>
p URI('http://a/b/c/d;p?q').merge('../../../g')     # => #<URI::HTTP http://a/g>
p URI('http://a/b/c/d;p?q').merge('../../../../g')  # => #<URI::HTTP http://a/g>
```

### def route_from(src)    -> URI::Generic
### def -(src)             -> URI::Generic

与えられた URI を表す src からの相対パスを返します。

- **param** `src` -- 自身の相対パスを算出するための、ルートとなる Absolute URI を与えます。

- **raise** `URI::BadURIError` -- 自身または `src` が相対 URI の場合に発生します。

```ruby title="例"
require 'uri'
p URI('http://example.com/foo/bar.html') - 'http://example.com/'
# => #<URI::Generic foo/bar.html>
```

### def route_to(dst)     -> URI::Generic

自身から dst への相対パスを返します。

- **param** `dst` -- URI を文字列かURIオブジェクトで与えます。

- **raise** `URI::BadURIError` -- 自身または `dst` が相対 URI の場合に発生します。

```ruby title="例"
require 'uri'
p URI('http://example.com/').route_to('http://example.com/foo/bar.html')
  
# => #<URI::Generic foo/bar.html>
```

### def normalize     -> URI::Generic
### def normalize!    -> String | nil

URI オブジェクトを正規化して返します。ホスト名を小文字にし、パスと構成要素がなければ '/' をセットします。

```ruby title="例"
require 'uri'
u = URI('http://Example.Com')
p u.to_s                            # => "http://Example.Com"
p u.normalize.to_s                  # => "http://example.com/"
```

### def to_s      -> String
#%since 3.3
### def to_str -> String
#%end

自身が表す URI を文字列として返します。

```ruby title="例"
require 'uri'
p URI('http://example.com/').to_s # => "http://example.com/"
```

### def ==(uri)    -> bool

引数に指定した URI オブジェクトとの一致判定を行います。URI は正規化して比較されます。

- **param** `uri` -- 比較したい URI を URI オブジェクトで指定します。

```ruby title="例"
require 'uri'
u1 = URI('http://example.com/?hoge')
u2 = URI('http://Example.Com/?hoge')
p u1 == u2                                  # => true
```

### def select(*components)    -> [String]

指定された components に対応する構成要素を文字列の配列として返します。

- **param** `components` -- 構成要素名をシンボルで指定します。

- **raise** `ArgumentError` -- 自身の構成要素でない名前を `components` に指定した場合に発生します。

```ruby title="例"
require 'uri'
  
uri = URI('http://myuser:mypass@my.example.com/test.rbx')
p uri.select(:userinfo, :host, :path)
# => ["myuser:mypass", "my.example.com", "/test.rbx"]
```

### def coerce(oth) -> [URI, URI]

引数 oth をパースして [パース後の oth, self] の配列を返します。

- **param** `oth` -- URI を表す文字列を指定します。

```ruby title="例"
require 'uri'

uri = URI("http://my.example.com")
p uri.coerce("http://foo.com")
# => [#<URI::HTTP http://foo.com>, #<URI::HTTP http://my.example.com>]
```

### def parser -> URI::Parser

selfのパーサを返します。未定義であった場合は URI::DEFAULT_PARSER を返します。

### def find_proxy(env = ENV) -> URI | nil

プロキシ URI を返します。

プロキシ URI は http_proxy, ftp_proxy, no_proxy などの環境変数から取得します。適切なプロキシが見つからない場合は nil を返します。

環境変数は大文字にしたもの(HTTP_PROXY, FTP_PROXY, NO_PROXYなど)も調べられる事に注意してください。

ただし、CGI環境下では http_proxy と HTTP_PROXY は特別扱いされます。
HTTP_PROXY はヘッダ Proxy: に設定されうるためです。そのため、
HTTP_PROXY(環境変数が大文字小文字を区別しない場合は http_proxy も) は使われません。代わりに CGI_HTTP_PROXY が使われます。

- **param** `env` -- 環境変数 [c:ENV] の代わりに参照するオブジェクトを指定します。

- **raise** `URI::BadURIError` -- selfが相対URIであった場合に発生します。

- **SEE** [c:ENV]

#%since 4.0
### def authority -> [String, String, String, Integer] | nil

`self` の authority 情報を [user, password, host, port] という 4 要素の配列で返します。

user・password・host・port のいずれか一つでも設定されていれば配列を返します。設定されていない要素は nil になります。user・password・host・port のいずれも設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
u = URI('foo://myuser:mypass@www.example.com:8080/bar')
p u.authority # => ["myuser", "mypass", "www.example.com", 8080]

p URI::Generic.build(scheme: 'foo').authority # => nil
```

- **SEE** [m:URI::Generic#userinfo], [m:URI::Generic#host], [m:URI::Generic#port]

#%end

#%since 3.2
### def decoded_user -> String | nil

`self` の user を URI デコードした文字列で返します。設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
u = URI('http://my%20user:my%20pass@www.example.com/')
p u.user         # => "my%20user"
p u.decoded_user # => "my user"
```

- **SEE** [m:URI::Generic#user], [m:URI.decode_uri_component]

#%end

#%since 3.2
### def decoded_password -> String | nil

`self` の password を URI デコードした文字列で返します。設定されていない場合は nil を返します。

```ruby title="例"
require 'uri'
u = URI('http://my%20user:my%20pass@www.example.com/')
p u.password         # => "my%20pass"
p u.decoded_password # => "my pass"
```

- **SEE** [m:URI::Generic#password], [m:URI.decode_uri_component]

#%end

## Constants

### const COMPONENT -> [Symbol]

[c:URI::Generic] で利用可能なコンポーネントの一覧です。

### const DEFAULT_PORT -> nil

[c:URI::Generic] のデフォルトポート(nil)です。

#%# --- USE_REGISTRY -> false
#%#
#%# 2.2.0からnodoc
