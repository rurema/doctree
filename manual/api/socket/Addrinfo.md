---
library: socket
since: "1.9.1"
---
# class Addrinfo

ソケットのアドレス情報を保持するクラスです。

ホスト/ポート番号/プロトコルなどを同定するために用いられます。
IPv4/IPv6/Unix domain socketなどのアドレス情報を保持できます。

struct addrinfo に対応します。

## Class methods
### def Addrinfo.new(sockaddr, family=Socket::PF_UNSPEC, socktype=0, protocol=0) -> Addrinfo

新たな Addrinfo オブジェクトを返します。

sockaddr は [man:connect(2)] などで使われるパラメータで、
struct sockaddr に対応します。family, socktype, protocol
は [man:socket(2)] のパラメータに対応します。

sockaddr には文字列もしくは配列を指定します。
配列の場合は [m:IPSocket#addr] や [m:UNIXSocket#addr] の値と互換でなければなりません。
文字列の場合は [m:Socket.sockaddr_in] や
[m:Socket.unpack_sockaddr_un] で得られるようなものでなければなりません。

実際には sockaddr には以下のようなものが使えます。
  - ["AF_INET", 46102, "localhost.localdomain", "127.0.0.1"]
  - ["AF_INET6", 42304, "ip6-localhost", "::1"]
  - ["AF_UNIX", "/tmp/sock"]
  - Socket.sockaddr_in("smtp", "2001:DB8::1")
  - Socket.sockaddr_in(80, "172.18.22.42")
  - Socket.sockaddr_in(80, "www.ruby-lang.org")
  - Socket.sockaddr_un("/tmp/sock")

配列で AF_INET/AF_INET6 を指定した場合、配列の4番目の要素が実際のIPアドレスとして使われます。配列の3番目の要素はホスト名ですが `Addrinfo#inspect`
での表示にしか用いられません。

family は [m:Socket::PF_INET] のようなプロコルファミリーを指定します。
文字列やシンボル名を指定できます(PF_ というプレフィクスは省略することもできます)。例えば :INET, :INET6, :UNIX, "PF_INET" などです。

socktype は [m:Socket::SOCK_STREAM] のようなソケットタイプを指定します。
文字列やシンボル名を指定できます(SOCK_ というプレフィクスは省略することもできます)。例えば :STREAM, :DGRAM, :RAW, "SOCK_STREAM" などです。

protocol は [m:Socket::IPPROTO_TCP] のようなプロトコルを指定します。
family や socktype と異なり、整数でなければなりません。
デフォルト値(0) は raw socket 以外では適切な値です。

- **param** `sockaddr` -- ソケットのアドレス(配列もしくは文字列)
- **param** `family` -- プロトコルファミリー(整数、文字列、シンボル)
- **param** `socktype` -- ソケットタイプ(整数、文字列、シンボル)
- **param** `protocol` -- プロトコル(整数)
- **raise** `SocketError` -- 不適なファミリーやソケットタイプなどを渡した場合に発生します

### def Addrinfo.ip(host) -> Addrinfo

IP アドレスに対する Addrinfo オブジェクトを返します。

port, socktype, protocol は 0 で初期化されます。
つまりこの返り値はソケットを生成するには不適です。

```ruby
require 'socket'

p Addrinfo.ip("localhost") # => #<Addrinfo: 127.0.0.1 (localhost)>
```

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **SEE** [m:Addrinfo.new]

### def Addrinfo.tcp(host, port) -> Addrinfo

TCP アドレスに対する Addrinfo オブジェクトを返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", "smtp")
# => #<Addrinfo: 127.0.0.1:25 TCP (localhost:smtp)>
```

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **param** `port` -- ポート番号(整数)もしくはサービス名(文字列)

### def Addrinfo.udp(host, port) -> Addrinfo

UDP アドレスに対する Addrinfo オブジェクトを返します。

```ruby
require 'socket'

p Addrinfo.udp("localhost", "daytime")
# => #<Addrinfo: 127.0.0.1:13 UDP (localhost:daytime)>
```

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **param** `port` -- ポート番号(整数)もしくはサービス名(文字列)

### def Addrinfo.unix(path, socktype=Socket::SOCK_STREAM) -> Addrinfo

Unix ソケットアドレスに対応する Addrinfo オブジェクトを返します。

socktype でソケットタイプを指定します。

```ruby
require 'socket'

p Addrinfo.unix("/tmp/sock")       # => #<Addrinfo: /tmp/sock SOCK_STREAM>
p Addrinfo.unix("/tmp/sock", :DGRAM) # => #<Addrinfo: /tmp/sock SOCK_DGRAM>
```

- **param** `path` -- Unix ソケットのアドレス文字列
- **param** `socktype` -- ソケットタイプ(整数、文字列、シンボル)

- **SEE** [m:Addrinfo.new]

### def Addrinfo.foreach(nodename, service, family=nil, socktype=nil, protocol=nil, flags=0, timeout: nil) -> Enumerator
### def Addrinfo.foreach(nodename, service, family=nil, socktype=nil, protocol=nil, flags=0, timeout: nil){|addrinfo| ... } -> [Addrinfo]

[m:Addrinfo.getaddrinfo] で得られる配列の各要素を繰り返します。

ブロックを省略した場合は [c:Enumerator] を返します。

- **param** `nodename` -- ノード名文字列(ホスト名もしくは IP アドレス)
- **param** `service` -- サービス名(文字列もしくはポート番号の整数)
- **param** `family` -- プロトコルファミリー(整数、文字列、シンボル、もしくは nil)
- **param** `socktype` -- ソケットタイプ(整数、文字列、シンボル、もしくは nil)
- **param** `protocol` -- プロトコル(整数、もしくは nil)
- **param** `flags` -- フラグ(整数)
#%since 4.0
#%since 4.1
- **param** `timeout` -- 名前解決のタイムアウトを秒数で指定します。`nil` の場合はタイムアウトしません。`nodename` が IP アドレスの場合など、名前解決のための問い合わせをしない場合は無視されます。
#%else
- **param** `timeout` -- 名前解決のタイムアウトを秒数で指定します。`nil` の場合はタイムアウトしません。`nodename` が IP アドレスの場合など、名前解決のための問い合わせをしない場合は無視されます。mswin と mingw ではタイムアウトしません。
#%end

- **raise** `IO::TimeoutError` -- 名前解決が `timeout` で指定した時間内に終わらなかった場合に発生します。
- **raise** `ArgumentError` -- `timeout` に負の数を指定した場合に発生します。
#%else
- **param** `timeout` -- 指定してもエラーにはなりませんが、無視されます。
#%end

### def Addrinfo.getaddrinfo(nodename, service, family=nil, socktype=nil, protocol=nil, flags=0, timeout: nil) -> [Addrinfo]

パラメータから複数の Addrinfo オブジェクトを生成し、その配列を返します。

nodename (ホスト名) と service (ポート番号) を Addrinfo に変換します。
変換先は一意ではないため、複数のオブジェクトを返します。

nodename と service のどちらか一方は nil を渡すことができます
(その部分は変換されません)。

family, socktype, protocol には希望する方式のヒントを与えます。
例えば、SOCK_STREAM なソケットが必要な場合には socktype に指定します。
nil を指定した場合には制限しないことを意味します。
IPv6 に制限したい場合には family に PF_INET6 を指定します。

flags には Socket::AI_??? という定数のビット OR を取ります。

アドレスの使い方がわかっている場合には socktype を明示すべきです。
socktype を省略して service を整数で指定した場合にエラーが生じるプラットフォームが存在します。512 のようなポート番号は
socktype なしでは曖昧な指定となるためです。

```ruby title="例"
require 'socket'

p Addrinfo.getaddrinfo("www.kame.net", 80, nil, :STREAM)
# => [#<Addrinfo: 203.178.141.194:80 TCP (www.kame.net:80)>,
#    #<Addrinfo: [2001:200:0:8002:203:47ff:fea5:3085]:80 TCP (www.kame.net:80)>]
```

- **param** `nodename` -- ノード名文字列(ホスト名もしくは IP アドレス)
- **param** `service` -- サービス名(文字列もしくはポート番号の整数)
- **param** `family` -- プロトコルファミリー(整数、文字列、シンボル、もしくは nil)
- **param** `socktype` -- ソケットタイプ(整数、文字列、シンボル、もしくは nil)
- **param** `protocol` -- プロトコル(整数、もしくは nil)
- **param** `flags` -- フラグ(整数)
#%since 4.0
#%since 4.1
- **param** `timeout` -- 名前解決のタイムアウトを秒数で指定します。`nil` の場合はタイムアウトしません。`nodename` が IP アドレスの場合など、名前解決のための問い合わせをしない場合は無視されます。
#%else
- **param** `timeout` -- 名前解決のタイムアウトを秒数で指定します。`nil` の場合はタイムアウトしません。`nodename` が IP アドレスの場合など、名前解決のための問い合わせをしない場合は無視されます。mswin と mingw ではタイムアウトしません。
#%end
#%else
- **param** `timeout` -- 指定してもエラーにはなりませんが、無視されます。
#%end

- **raise** `SocketError` -- [man:getaddrinfo(3)]がエラーを返したときに発生する例外です
#%since 4.0
- **raise** `IO::TimeoutError` -- 名前解決が `timeout` で指定した時間内に終わらなかった場合に発生します。
- **raise** `ArgumentError` -- `timeout` に負の数を指定した場合に発生します。
#%end
- **SEE** [m:Addrinfo.foreach], [m:Socket.getaddrinfo]

## Instance methods
### def afamily -> Integer

アドレスファミリーを整数で返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).afamily == Socket::AF_INET # => true
```

### def pfamily -> Integer

プロトコルファミリーを整数で返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).pfamily == Socket::PF_INET # => true
```

### def socktype -> Integer

ソケットタイプを整数で返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).socktype == Socket::SOCK_STREAM # => true
```

### def protocol -> Integer

ソケットプロトコルを整数で返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).protocol == Socket::IPPROTO_TCP # => true
```

### def canonname -> String|nil

カノニカル名を文字列で返します。

カノニカル名が存在しない場合には nil を返します。

カノニカル名は [m:Addrinfo.getaddrinfo] に [m:Socket::AI_CANONNAME]
を指定した場合にセットされます。

```ruby
require 'socket'

list = Addrinfo.getaddrinfo("www.ruby-lang.org", 80, :INET, :STREAM, nil, Socket::AI_CANONNAME)
p list[0] # => #<Addrinfo: 221.186.184.68:80 TCP carbon.ruby-lang.org (www.ruby-lang.org:80)>
p list[0].canonname # => "carbon.ruby-lang.org"
```

### def ipv4? -> bool

アドレスが IPv4 のものならば true を返します。

- **SEE** [m:Addrinfo#ip?], [m:Addrinfo#ipv6?]

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ipv4? # => true
p Addrinfo.tcp("::1", 80).ipv4?     # => false
p Addrinfo.unix("/tmp/sock").ipv4?  # => false
```

### def ipv6? -> bool

アドレスが IPv6 のものならば true を返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ipv6? # => false
p Addrinfo.tcp("::1", 80).ipv6?     # => true
p Addrinfo.unix("/tmp/sock").ipv6?  # => false
```

- **SEE** [m:Addrinfo#ipv4?], [m:Addrinfo#ip?]

### def unix? -> bool

アドレスが Unix domain socket のものならば true を返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).unix? # => false
p Addrinfo.tcp("::1", 80).unix?     # => false
p Addrinfo.unix("/tmp/sock").unix?  # => true
```

- **SEE** [m:Addrinfo#ip?]

### def ip? -> bool

アドレスが IP (v4/v6) のものならば true を返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ip? # => true
p Addrinfo.tcp("::1", 80).ip?     # => true
p Addrinfo.unix("/tmp/sock").ip?  # => false
```

- **SEE** [m:Addrinfo#ipv4?], [m:Addrinfo#ipv6?], [m:Addrinfo#unix?]

### def ip_unpack -> [String, Integer]

IP アドレスとポート番号を 2 要素の配列で返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ip_unpack  # => ["127.0.0.1", 80]
p Addrinfo.tcp("::1", 80).ip_unpack        # => ["::1", 80]
```

- **SEE** [m:Addrinfo#ip_address], [m:Addrinfo#ip_port]

### def ip_address -> String

IP アドレスを文字列で返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ip_address  # => "127.0.0.1"
p Addrinfo.tcp("::1", 80).ip_address        # => "::1"
```

- **SEE** [m:Addrinfo#ip_port], [m:Addrinfo#ip_unpack]

### def ip_port -> Integer

ポート番号を整数で返します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).ip_port  # => 80
p Addrinfo.tcp("::1", 80).ip_port        # => 80
```

- **SEE** [m:Addrinfo#ip_address], [m:Addrinfo#ip_unpack]

### def ipv4_private? -> bool

IPv4 のプライベートアドレス(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
であれば真を返します。

### def ipv4_loopback? -> bool

IPv4 のループバックアドレス(127.0.0.0/8) であれば真を返します。

- **SEE** [m:Addrinfo#ipv6_loopback?]

### def ipv4_multicast? -> bool

IPv4 のマルチキャストアドレス(224.0.0.0/4)であれば真を返します。

### def ipv6_unspecified? -> bool

IPv6 の不特定アドレス(unspecified address)(::)であれば真を返します。

### def ipv6_multicast? -> bool

IPv6 のマルチキャストアドレス(ff00::/8)であれば真を返します。

### def ipv6_linklocal? -> bool

IPv6 のリンクローカルアドレス(fe80::/10, [rfc:4291])であれば真を返します。

### def ipv6_sitelocal? -> bool

IPv6 のサイトローカルアドレス(fec0::/10, [rfc:3513])であれば真を返します。

### def ipv6_unique_local? -> bool

IPv6 のユニークローカルアドレス(fc00::/7, [rfc:4193])であれば真を返します。

### def ipv6_v4mapped? -> bool

IPv6 の v4にマップされたアドレス(::ffff:0:0/80)であれば真を返します。

### def ipv6_v4compat? -> bool

IPv6 の v4互換アドレス(::/80)であれば真を返します。

### def ipv6_loopback? -> bool

IPv6 のループバックアドレス(::1)であれば真を返します。

- **SEE** [m:Addrinfo#ipv4_loopback?]

### def ipv6_mc_nodelocal? -> bool

IPv6 のマルチキャスト(ノードローカルスコープ)アドレスであれば真を返します。

### def ipv6_mc_linklocal? -> bool

IPv6 のマルチキャスト(リンクローカルスコープ)アドレスであれば真を返します。

### def ipv6_mc_sitelocal? -> bool

IPv6 のマルチキャスト(サイトローカルスコープ)アドレスであれば真を返します。

### def ipv6_mc_orglocal? -> bool

IPv6 のマルチキャスト(組織(organization)ローカルスコープ)
アドレスであれば真を返します。

### def ipv6_mc_global? -> bool

IPv6 のマルチキャスト(グローバルスコープ)
アドレスであれば真を返します。

### def ipv6_to_ipv4 -> Addrinfo|nil

IPv6 の v4 マップド/互換アドレスを v4 のアドレスに変換します。

それ以外のアドレスの場合 nil を返します。

```ruby
require 'socket'

p Addrinfo.ip("::192.0.2.3").ipv6_to_ipv4    # => #<Addrinfo: 192.0.2.3>
p Addrinfo.ip("::ffff:192.0.2.3").ipv6_to_ipv4 # => #<Addrinfo: 192.0.2.3>
p Addrinfo.ip("::1").ipv6_to_ipv4            # => nil
p Addrinfo.ip("192.0.2.3").ipv6_to_ipv4      # => nil
p Addrinfo.unix("/tmp/sock").ipv6_to_ipv4    # => nil
```

### def unix_path -> String

Unix domain socket の path を文字列で返します。

```ruby
require 'socket'

p Addrinfo.unix("/tmp/sock").unix_path     # => "/tmp/sock"
```

- **raise** `SocketError` -- アドレスが Unix domain socket のものでない場合に発生します

### def to_sockaddr -> String
### def to_s -> String

struct sockaddr をパックした形式の文字列に変換します。
#%since 4.1

`to_s` は非推奨で、`Warning[:deprecated]` が真のとき警告が出ます。`to_sockaddr` を使ってください。
#%end

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).to_sockaddr
# => "\x02\x00\x00P\x7F\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x00"
```

### def getnameinfo(flags=0) -> [String, String]

ノード名とサービスを文字列の配列で返します。

flags には Socket::NI_??? という名前の定数のビット OR を渡します。

```ruby
require 'socket'

p Addrinfo.tcp("127.0.0.1", 80).getnameinfo
# => ["localhost", "www"]
p Addrinfo.tcp("127.0.0.1", 80).getnameinfo(Socket::NI_NUMERICSERV)
# => ["localhost", "80"]
```

- **param** `flags` -- フラグ
- **raise** `SocketError` -- [man:getnameinfo(3)] がエラーを起こした場合に生じる例外

- **SEE** [m:Socket.getnameinfo]

### def family_addrinfo(host, port) -> Addrinfo
### def family_addrinfo(path) -> Addrinfo

引数から自身に「似た」Addrinfo オブジェクトを生成します。

「似た」の意味はプロトコルファミリ、ソケットタイプ、プロトコルが同じことを意味します。

```ruby
require 'socket'

p Addrinfo.tcp("0.0.0.0", 4649).family_addrinfo("www.ruby-lang.org", 80)
# => #<Addrinfo: 221.186.184.68:80 TCP (www.ruby-lang.org:80)>
  
p Addrinfo.unix("/tmp/sock").family_addrinfo("/tmp/sock2")
# => #<Addrinfo: /tmp/sock2 SOCK_STREAM>
```

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **param** `port` -- ポート番号(整数)もしくはサービス名(文字列)
- **param** `path` -- Unix domain socket のパス

### def connect_from(host, port, timeout: nil) -> Socket
### def connect_from(path, timeout: nil) -> Socket
### def connect_from(addrinfo, timeout: nil) -> Socket
### def connect_from(host, port, timeout: nil){|sock| ... } -> object
### def connect_from(path, timeout: nil){|sock| ... } -> object
### def connect_from(addrinfo, timeout: nil){|sock| ... } -> object

引数で指定されたアドレスから自身のアドレスへソケットを接続します。

接続元のアドレスは [m:Addrinfo#family_addrinfo] により生成されたものが用いられます。

ブロックが渡されたときにはそのブロックに接続済み [c:Socket]
オブジェクトが渡されます。ブロックの返り値がメソッドの返り値となります。
ブロックを省略した場合は、接続済み[c:Socket]
オブジェクトが返されます。

引数で指定したアドレスはソケット接続のローカル側のアドレスになります。

```ruby
require 'socket'

Addrinfo.tcp("www.ruby-lang.org", 80).connect_from("0.0.0.0", 4649) {|s|
  s.print "GET / HTTP/1.0\r\nHost: www.ruby-lang.org\r\n\r\n"
  puts s.read
}

# Addrinfo オブジェクトで接続元を指定することもできます
Addrinfo.tcp("www.ruby-lang.org", 80).connect_from(Addrinfo.tcp("0.0.0.0", 4649)) {|s|
  s.print "GET / HTTP/1.0\r\nHost: www.ruby-lang.org\r\n\r\n"
  puts s.read
}
```

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **param** `port` -- ポート番号(整数)もしくはサービス名(文字列)
- **param** `path` -- 接続元の Unix domain socket のパス。self が Unix domain socket のアドレスの場合は、`host` と `port` の代わりに指定します
- **param** `addrinfo` -- 接続元のアドレス情報([c:Addrinfo] オブジェクト)。self とプロトコルファミリ・ソケットタイプが一致している必要があります
- **param** `timeout` -- 接続確立のタイムアウト秒数
- **raise** `ArgumentError` -- addrinfo のプロトコルファミリ・ソケットタイプが self と一致しない場合に発生します
- **raise** `Errno::ETIMEDOUT` -- timeout で指定した時間内に接続が確立しなかった場合に発生します

### def connect(timeout: nil) -> Socket
### def connect(timeout: nil){|sock| ... } -> object

自身のアドレスへソケットを接続します。

ブロックが渡されたときにはそのブロックに接続済み [c:Socket]
オブジェクトが渡されます。ブロックの返り値がメソッドの返り値となります。
ブロックを省略した場合は、接続済み [c:Socket]
オブジェクトが返されます。

- **param** `timeout` -- 接続確立のタイムアウト秒数
- **raise** `Errno::ETIMEDOUT` -- timeout で指定した時間内に接続が確立しなかった場合に発生します

### def connect_to(host, port, timeout: nil) -> Socket
### def connect_to(path, timeout: nil) -> Socket
### def connect_to(addrinfo, timeout: nil) -> Socket
### def connect_to(host, port, timeout: nil){|sock| ... } -> object
### def connect_to(path, timeout: nil){|sock| ... } -> object
### def connect_to(addrinfo, timeout: nil){|sock| ... } -> object

自身のアドレスから指定したホストへソケット接続します。

接続先のアドレスは [m:Addrinfo#family_addrinfo] により生成されたものが用いられます。

ブロックが渡されたときにはそのブロックに接続済み [c:Socket]
オブジェクトが渡されます。ブロックの返り値がメソッドの返り値となります。
ブロックを省略した場合は、接続済み [c:Socket]
オブジェクトが返されます。

- **param** `host` -- ホスト(IP アドレスもしくはホスト名)
- **param** `port` -- ポート番号(整数)もしくはサービス名(文字列)
- **param** `path` -- 接続先の Unix domain socket のパス。self が Unix domain socket のアドレスの場合は、`host` と `port` の代わりに指定します
- **param** `addrinfo` -- 接続先のアドレス情報([c:Addrinfo] オブジェクト)。self とプロトコルファミリ・ソケットタイプが一致している必要があります
- **param** `timeout` -- 接続確立のタイムアウト秒数
- **raise** `ArgumentError` -- addrinfo のプロトコルファミリ・ソケットタイプが self と一致しない場合に発生します
- **raise** `Errno::ETIMEDOUT` -- timeout で指定した時間内に接続が確立しなかった場合に発生します

### def bind -> Socket
### def bind{|sock| ... } -> object

自身のアドレスにバインドされたソケットを作成します。

ブロックが渡されたときにはそのブロックに生成された [c:Socket]
オブジェクトが渡されます。ブロックの返り値がメソッドの返り値となります。
ブロックを省略した場合は、生成された [c:Socket]
オブジェクトが返されます。

```ruby
require 'socket'

Addrinfo.udp("0.0.0.0", 9981).bind {|s|
  s.local_address.connect {|s| s.send "hello", 0 }
  p s.recv(10) # => "hello"
}
```

### def listen(backlog=5) -> Socket
### def listen(backlog=5){|sock| ... } -> object

自身のアドレスにバインドされたソケットを作成し、
[man:listen(2)] を実行します。

ブロックが渡されたときにはそのブロックに生成された [c:Socket]
オブジェクトが渡されます。ブロックの返り値がメソッドの返り値となります。
ブロックを省略した場合は、生成された [c:Socket]
オブジェクトが返されます。

- **param** `backlog` -- バックログの最大数

### def inspect_sockaddr -> String

アドレスやポート番号などの情報を人間に読める形の文字列で返します。

```ruby
require 'socket'

p Addrinfo.tcp("localhost", 80).inspect_sockaddr   # => "127.0.0.1:80"
p Addrinfo.tcp("ip6-localhost", 80).inspect_sockaddr # => "[::1]:80"
p Addrinfo.unix("/tmp/sock").inspect_sockaddr      # => "/tmp/sock"
```
