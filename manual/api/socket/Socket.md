---
library: socket
---
# class Socket < BasicSocket

汎用ソケットクラス。

システムコールレベルから高水準の機能までを提供します。

ソケットオブジェクトを生成する汎用的な方法として
[m:Socket.new] がありますが、以下のようなより便利なメソッドがあります。
  - TCP のクライアントソケット [m:Socket.tcp] [m:TCPSocket.open]
  - TCP のサーバソケット [m:Socket.tcp_server_loop],
    [m:Socket.tcp_server_sockets], [m:TCPServer.open]
  - UNIX socket のクライアントソケット [m:Socket.unix] [m:UNIXSocket.open]
  - UNIX socket のサーバソケット [m:Socket.unix_server_loop],
    [m:Socket.unix_server_socket], [m:UNIXServer.open]
また、クライアントソケットは [m:Addrinfo#connect] で、サーバソケットを [m:Addrinfo#bind] や [m:Addrinfo#listen] で作ることもできます。

## Class Methods

### def Socket.open(domain, type, protocol=0) -> Socket
### def Socket.new(domain, type, protocol=0) -> Socket

新しいソケットを生成します。domain、type、
protocol はインクルードファイルにある定数で指定します。ほとんどの定数は Socket::AF_INET のように
Socket クラスの定数として定義されています。domain
とtype に関しては、"AF_INET",
"SOCK_STREAM" のように文字列でも指定できますが、文字列ですべての機能を指定できる保証はありません。

例えば、IPv4 の TCP ソケットは以下のように生成されます。

```ruby
require 'socket'

s = Socket.new(Socket::AF_INET, Socket::SOCK_STREAM, 0)
```

なお、[man:socket(2)] の domain 引数において AF_ と PF_ のどちらの定数を使用するかについては混乱がありますが、
Stevens の「UNIX ネットワークプログラミング第2版 Vol.1」4.2節に述べられているように、現実的にはどちらでも問題なく、また、既存のコーディング習慣として AF_ が用いられることが多いため、ここでは AF_ を使用しています。

- **param** `domain` -- 例えば、<sys/socket.h> のようなインクルードファイルに定義されている定数を指定します。
- **param** `type` --   例えば、<sys/socket.h> のようなインクルードファイルに定義されている定数を指定します。
- **param** `protocol` -- プロトコルに使用する数値を指定します。

### def Socket.getaddrinfo(nodename, servname, family=nil, socktype=nil, protocol=nil, flags=nil) -> Array

[RFC:2553]で定義された
getaddrinfo() の機能を提供するクラスメソッド。この関数は
gethostbyname() や getservbyname() の代わりとして用意されており、
IP のバージョンに依存しないプログラムを書くための標準的な API です。

- **param** `nodename` -- ホスト名を指定します。 必須引数です。 ([ref:lib:socket#host_format]を参照)

- **param** `servname` -- サービス名を指定します。 必須引数です。 ([ref:lib:socket#service_format]を参照)

- **param** `family` -- アドレスファミリー。[m:Socket::Constants::AF_INET] など、AF_ で始まる定数を指定します。

- **param** `socktype` -- ソケットタイプ。 [m:Socket::Constants::SOCK_STREAM] など、 SOCK_ で始まる定数を指定します。

- **param** `protocol` -- プロトコル。[m:Socket::Constants::IPPROTO_IP] など、IPPROTO_ で始まる定数を指定します。

- **param** `flags` -- [man:getaddrinfo(3)] の第3引数に指定する addrinfo 構造体の ai_flags メンバに相当する整数。 Socket::AI_PASSIVEなど。

- **return** -- 7つの要素からなるアドレス情報に関する配列を返します。
- **raise** `SocketError` -- [man:getaddrinfo(3)]がエラーを返したときに発生する例外です

- **SEE** [m:Addrinfo.getaddrinfo]

### アドレス情報について

アドレス情報とは7つの要素からなる次の形の配列です。

  - 第0要素 - アドレスファミリー (String)
  - 第1要素 - ポート番号 (Integer)
  - 第2要素 - ホスト名 (String)
  - 第3要素 - アドレス (String)
  - 第4要素 - アドレスファミリーに対応する Integer
  - 第5要素 - ソケットタイプに対応する Integer
  - 第6要素 - プロトコルに対応する Integer

### 必須引数について

必須引数の意味は以下の通りです。

  - nodename - ホスト名
    ([ref:lib:socket#host_format]を参照)
  - servname - サービス名
    ([ref:lib:socket#service_format]を参照)

### 省略可能な引数について

残りの引数は省略可能です。

  - family - アドレスファミリー。
    [m:Socket::Constants::AF_INET] など、AF_ で始まる定数を指定します。
  - socktype - ソケットタイプ。
    [m:Socket::Constants::SOCK_STREAM] など、SOCK_ で始まる定数を指定
    します。
  - protocol - プロトコル。
    [m:Socket::Constants::IPPROTO_IP] など、IPPROTO_ で始まる定数を指
    定します。
  - flags - [man:getaddrinfo(3)] の第3引数に指定する addrinfo 構造体の
    ai_flags メンバに相当する整数。
    Socket::AI_PASSIVE、
    Socket::AI_CANONNAME、
    Socket::AI_NUMERICHOST
    が用意されている場合があります。

### 定数の意味について

引数に指定できる定数の意味については
[man:getaddrinfo(3)] を参照して下さい。

### 使用例

例:

#%# Linuxではservnameにポート番号(0や21や"0"や"21"など)は
#%# getaddrinfo: Servname not supported for ai_socktype (SocketError)に
#%# なって使えないようです。

```ruby
require 'socket'

p Socket.getaddrinfo(Socket.gethostname, "ftp")
# => [["AF_INET", 21, "helium.ruby-lang.org", "210.251.121.214", 2, 1, 6]]
  
pp Socket.getaddrinfo(Socket.gethostname, nil)
# => [["AF_INET", 0, "helium.ruby-lang.org", "210.251.121.214", 2, 1, 6],
#    ["AF_INET", 0, "helium.ruby-lang.org", "210.251.121.214", 2, 2, 17],
#    ["AF_INET", 0, "helium.ruby-lang.org", "210.251.121.214", 2, 3, 0]]
```

### def Socket.getnameinfo(sa, flags = 0) -> Array

[RFC:2553] で定義された getnameinfo() の機能を提供するクラスメソッド。 gethostbyaddr() や getservbyport() の代わりとして用意されています。IPのバージョンに依存しないプログラムを書くための標準的なAPIです。

- **param** `sa` -- 文字列か配列を与えます。

- **param** `flags` -- 省略可能な第2引数 flags には [man:getnameinfo(3)] の第7番目の引数に指定する flags に相当する [c:Integer] を与えます。

- **return** -- 配列を返し、その要素はアドレスとポートを表す文字列です。

- **raise** `SocketError` -- [man:getnameinfo(3)] がエラーを起こした場合に生じる例外

- **SEE** [m:Addrinfo#getnameinfo]

### 引数 sa について

引数 sa には文字列か配列を与えます。文字列の場合は sockaddr 構造体のパック文字列を与えます。具体的には [m:BasicSocket#getsockname]
の値が利用できます。配列を与える場合には、要素が3つの場合と4つの場合があります。

  - 要素が3つの場合:
       [アドレスファミリー, サービス, ホスト]
  - 要素が4つの場合:
       [アドレスファミリー, サービス, 任意, アドレスを表す文字列]

アドレスファミリーには Socket::AF_INET 等の定数の他に文字列で "AF_INET" もしくは "AF_INET6" もしくは nil が指定できます。ただしIPv6が使えないようにコンパイルされている場合は
"AF_INET6" は無効な指定となります。アドレスファミリーに
nil を指定することは Socket::AF_UNSPEC を指定することと等価です。

サービス、ホストの指定に関しては [ref:lib:socket#service_format]、
[ref:lib:socket#host_format]を参照してください。

要素が3つの場合でも、ホストにはアドレスを指定できますが、要素が4つの場合には、最後の要素を名前解決しないことが保証されます。
#%# 4つの
#%# 場合の3番目の引数ってなんだか変なインタフェースですね。4番目の引数
#%# が nil の場合は要素3つと同じ扱いになるんですね。どういうわけでこう
#%# なってるのかがよくわかりません。ホスト指定は常に3番目の要素にして
#%# [アドレスファミリー, サービス, ホスト, フラグ] として4番目の要素で
#%# 名前解決うんぬんを指定するんじゃダメだったんでしょうかね？-あらい
#%#2002-01-01

### 引数flagsについて

省略可能な第2引数 flags には [man:getnameinfo(3)]
の第7番目の引数に指定する flags に相当する [c:Integer] を与えます。

引数flagsを構成するための定数として
Socket::NI_MAXHOST、
Socket::NI_MAXSERV、
Socket::NI_NOFQDN、
Socket::NI_NUMERICHOST、
Socket::NI_NAMEREQD、
Socket::NI_NUMERICSERV、
Socket::NI_DGRAM
が用意されている場合があります。

これらの定数の意味については [man:getnameinfo(3)]を参照して下さい。

### 使用例

```ruby
require 'socket'

p Socket.getnameinfo(Socket.sockaddr_in('21','127.0.0.1'))
# => ["localhost", "ftp"]
  
p Socket.getnameinfo([nil, 21,'127.0.0.1'])
# => ["localhost", "ftp"]
```

#%until 4.1
### def Socket.gethostbyaddr(host, type = Socket::AF_INET) -> Array

このメソッドは deprecated です。[m:Addrinfo#getnameinfo] を使用してください。

sockaddr 構造体をパックした文字列からホスト情報を返します。
ホスト情報の構造は [m:Socket.gethostbyname] と同じです。
type には、アドレスタイプ(デフォルトは
Socket::AF_INET)を指定します。

- **param** `host` -- ホストを文字列で指定します。

- **param** `type` -- アドレスタイプ(デフォルトはSocket::AF_INET)を指定します。

- **raise** `SocketError` -- [man:gethostbyaddr(3)] の呼び出しにエラーがあった場合に発生します。

### def Socket.gethostbyname(host) -> Array

このメソッドは deprecated です。[m:Addrinfo.getaddrinfo] を使用してください。

ホスト名または IP アドレス(指定方法に関しては
[ref:lib:socket#host_format]を参照)
からホストの情報を返します。

- **param** `host` -- 文字列でホストを指定します。

- **return** -- ホスト情報を含んだ4要素の配列を返します。

### 返り値のホスト情報について

ホスト情報は以下の 4 要素の配列で表現されています。

  - ホスト名
  - ホストの別名の配列
  - ホストのアドレスタイプ (整数定数)
  - ホストのアドレス

第四要素のホストのアドレスは、各アドレスタイプに対応する
C のアドレス構造体を pack した文字列として表現されています。
例えばアドレスタイプが AF_INET (定数 2) ならば
Socket.unpack_sockaddr_in で unpack できます。

### 使用例

```irb
irb(main):009:0> require 'socket'

irb(main):009:0> Socket.gethostbyname("210.251.121.214")
["helium.ruby-lang.org", ["helium"], 2, "\322\373y\326"]
  
irb(main):009:0> Socket.unpack_sockaddr_in(Socket.gethostbyname("210.251.121.214")[3])[1]
"210.251.121.214"
```

#%end

### def Socket.gethostname -> String

システムの標準のホスト名を取得します。

ホストの別名やアドレスなど他の情報を得るには
[m:Socket.getaddrinfo] を使ってください。
ただし、これは不可能な場合もあります。

```ruby title="例"
require 'socket'

p Socket.gethostname   # => "helium.ruby-lang.org"
```

### def Socket.getservbyname(service, proto = "tcp") -> Integer

service, protoに対応するポート番号を返します。protoの省略値は"tcp"です。

- **param** `service` -- サービス名を文字列で指定します。例えば、"ftp", "telnet" が相当します。
- **param** `proto` --  プロトコル名を文字列で指定します。省略値は"tcp" です。

- **return** -- ポート番号を整数で返します。

### def Socket.sockaddr_in(port, host) -> String
### def Socket.pack_sockaddr_in(port, host) -> String

指定したアドレスを[ref:lib:socket#pack_string]
で返します。port は、ポート番号を表す [c:Integer] あるいは、ポート番号、サービス名を表す文字列です。

- **param** `port` --  ポート番号を表す [c:Integer] あるいは、ポート番号、サービス名を表す文字列を指定します。

- **param** `host` -- ホストを文字列で指定します。

- **return** -- 指定したアドレスを返します。

```text title="例"
require 'socket'
p Socket.sockaddr_in("echo", "localhost")
=> "\002\000\000\a\177\000\000\001\000\000\000\000\000\000\000\000"
p Socket.sockaddr_in("echo", "::1")
=> "\n\000\000\a\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\001\000\000\000\000"
```

### def Socket.sockaddr_un(path) -> String
### def Socket.pack_sockaddr_un(path) -> String

指定したアドレスを[ref:lib:socket#pack_string]
で返します。

- **param** `path` -- パスを文字列で指定します。

```text title="例"
require 'socket'
p Socket.sockaddr_un("/tmp/.X11-unix/X0")
=> "\001\000/tmp/.X11-unix/X0\000...."
```

### def Socket.pair(domain, type, protocol=0) -> Array
### def Socket.socketpair(domain, type, protocol=0) -> Array

相互に結合されたソケットのペアを含む2要素の配列を返します。
引数の指定は [m:Socket.open] と同じです。

- **param** `domain` -- [m:Socket.open] を参照してください。

- **param** `type` --   [m:Socket.open] を参照してください。

- **param** `protocol` -- [m:Socket.open] を参照してください。

- **SEE** [m:Socket.open]

### def Socket.unpack_sockaddr_in(sockaddr) -> Array

[ref:lib:socket#pack_string]を
unpack したアドレスを返します。返される値は [port, ipaddr]
の配列です。

- **param** `sockaddr` -- [ref:lib:socket#pack_string]を指定します。

```text title="例"
require 'socket'
p Socket.unpack_sockaddr_in(Socket.sockaddr_in("echo", "localhost"))
=> [7, "127.0.0.1"]
p Socket.unpack_sockaddr_in(Socket.sockaddr_in("echo", "::1"))
=> [7, "::1"]
```

### def Socket.unpack_sockaddr_un(sockaddr) -> String

[ref:lib:socket#pack_string]を
unpack したソケットパス名を返します。

- **param** `sockaddr` -- [ref:lib:socket#pack_string]を指定します。

```text title="例"
require 'socket'
p Socket.unpack_sockaddr_un(Socket.sockaddr_un("/tmp/.X11-unix/X0"))
=> "/tmp/.X11-unix/X0"
```

### def Socket.getservbyport(port, protocol_name="tcp") -> String

ポート番号に対応するサービスの正式名を返します。
#%#rdoc の Obtains the port number for _port_. って変?

- **param** `port` -- ポート番号
- **param** `protocol_name` -- "tcp" や "udp" などのプロトコル名
- **return** -- サービスの正式名

```ruby
require 'socket'

p Socket.getservbyport(80)       # => "www"
p Socket.getservbyport(514, "tcp") # => "shell"
p Socket.getservbyport(514, "udp") # => "syslog"
```

### def Socket.accept_loop(*sockets) {|sock, client_addrinfo| ...} -> ()

sockets でサーバソケットを受け取り、接続を待ち受け、クライアントとの接続が確立するたびにブロックにその接続ソケットを渡し呼び出します。

ブロックの引数はクライアントと接続したソケットオブジェクトと
[c:Addrinfo] オブジェクトです。

[m:Socket.tcp_server_loop] と同様、ブロックは逐次的に呼び出されます。つまりブロックか終了するまで次の接続は accept されません。
並列に通信したい場合はスレッドのような並列実行機構を使う必要があります。

- **param** `sockets` -- 待ち受けたいサーバソケット。複数の引数で指定することも、配列で指定することもできます

- **SEE** [m:Socket.tcp_server_loop], [m:Socket.unix_server_loop]

### def Socket.ip_address_list -> [Addrinfo]

ローカルの IP アドレスを配列で返します。

#%version 4.0...
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil, open_timeout: nil, fast_fallback: true) -> Socket
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil, open_timeout: nil, fast_fallback: true) {|socket| ... } -> object
#%end
#%version 3.4
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil, fast_fallback: true) -> Socket
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil, fast_fallback: true) {|socket| ... } -> object
#%end
#%until 3.4
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil) -> Socket
### def Socket.tcp(host, port, local_host=nil, local_port=nil, connect_timeout: nil, resolv_timeout: nil) {|socket| ... } -> object
#%end
TCP/IP で host:port に接続するソケットオブジェクトを作成します。

local_host や local_port を指定した場合、ソケットをそこにバインドします。

ブロックを渡すと、生成したソケットをそのブロックに渡し呼び出します。
ブロック終了時にソケットオブジェクトを閉じます。

#%since 4.1
Windows では、Ruby 4.1 から、接続が拒否されたときや相手に到達できないときに、Winsock がそれを報告した時点で対応する [c:Errno::EXXX] の例外(たとえば `Errno::ECONNREFUSED`)が発生します。Ruby 4.0 までは、`connect_timeout` が経過してから `Errno::ETIMEDOUT` が発生したり、errno に対応しない [c:SystemCallError] が発生したりしていました。[bug:18661]
#%end

- **param** `host` -- 接続先のホスト名
- **param** `port` -- 接続先のポート番号
- **param** `local_host` -- 接続元のホスト名
- **param** `local_port` -- 接続元のポート番号
- **param** `connect_timeout` -- 接続確立のタイムアウトを秒数で指定します。
- **param** `resolv_timeout` -- 名前解決のタイムアウトを秒数で指定します。
#%version 4.0...
- **param** `open_timeout` -- 名前解決から接続確立までのタイムアウトを秒数で指定します。
#%end
#%version 3.4...
- **param** `fast_fallback` -- Happy Eyeballs Version 2 ([RFC 8305](https://datatracker.ietf.org/doc/html/rfc8305)) を有効にします。
#%end
- **return** -- ブロック付きで呼ばれた場合はブロックが返した値です。
        ブロックなしで呼ばれた場合はソケットオブジェクトを返します。

```ruby
require 'socket'

Socket.tcp("www.ruby-lang.org", 80) {|sock|
  sock.print "GET / HTTP/1.0\r\nHost: www.ruby-lang.org\r\n\r\n"
  sock.close_write
  puts sock.read
}
```

### def Socket.tcp_server_loop(port){|sock,addr| ...} -> ()
### def Socket.tcp_server_loop(host, port){|sock,addr| ...} -> ()

TCP/IP で host:port で待ち受けるサーバ側のソケットを作成し、新しい接続を受け入れるごとにブロックを呼び出します。

ブロックには新しい接続を表すソケットオブジェクトと、クライアントアドレスを表す [c:Addrinfo] オブジェクトが渡されます。

ブロックの実行が終わってもソケットは close されません。
アプリケーション側が明示的に close する必要があります。

このメソッドはブロックを逐次的に呼び出します。
つまりブロックからリターンするまで次のコネクションを受け入れません。
そのため、同時に複数のクライアントと通信したい場合はスレッドのような並列機構を使う必要があります。

サーバのソケットアドレスを決めるために
[m:Addrinfo.getaddrinfo] が用いられることに注意してください。
[m:Addrinfo.getaddrinfo] は複数のアドレスを返す(IPv4 と IPv6 など)
場合があり、その場合その全てが用いられます。つまり IPv4 と IPv6 の両方を待ち受けます。getaddrinfo が 0 個のアドレスを返す場合はエラーになります。1つ以上を返した場合にそれが用いられます。

```ruby
# 逐次的な echo サーバ
# 一度に一つのクライアントした取り扱えない
require 'socket'

Socket.tcp_server_loop(16807) {|sock, client_addrinfo|
  begin
    IO.copy_stream(sock, sock)
  ensure
    sock.close
  end
}
  
# スレッドを使った echo サーバ
# 同時に複数のクライアントを取り扱える
# 以下の例だと接続制限がない(つまり接続過剰になりえる)ことに注意
require 'socket'

Socket.tcp_server_loop(16807) {|sock, client_addrinfo|
  Thread.new {
    begin
      IO.copy_stream(sock, sock)
    ensure
      sock.close
    end
  }
}
```

内部的には [m:Socket.tcp_server_sockets] で生成したソケットを [m:Socket.accept_loop] で処理しています。

- **param** `host` -- 割り当てるホスト名
- **param** `port` -- 割り当てるポート番号
- **SEE** [m:Socket.tcp_server_sockets], [m:Socket.accept_loop]

### def Socket.tcp_server_sockets(port) -> [Socket]
### def Socket.tcp_server_sockets(host, port) -> [Socket]
### def Socket.tcp_server_sockets(port){|sockets| ...}  -> object
### def Socket.tcp_server_sockets(host, port){|sockets| ...}  -> object

TCP/IP で host:port で待ち受けるサーバ側のソケットを作成します。

ブロックなしの場合は、ソケットオブジェクトの配列を返します。

ブロック付きの場合は、ソケットオブジェクトをそのブロックに渡して呼び出します。ブロック終了時にそれらのソケットを閉じます。
返り値はブロックの評価値となります。

port が 0 の場合は、実際のポート番号は動的に選ばれます。
ただし返り値のソケットはすべて同じ番号を持ちます。

```ruby
require 'socket'

# tcp_server_sockets returns は2つのソケットを返す
sockets = Socket.tcp_server_sockets(1296)
p sockets # => [#<Socket:fd 3>, #<Socket:fd 4>]
  
# それぞれは IPv4 と IPv6 のソケット
sockets.each {|s| p s.local_address }
# => #<Addrinfo: [::]:1296 TCP>
#   #<Addrinfo: 0.0.0.0:1296 TCP>
  
# ポート番号を動的に選んでも IPv6 と IPv4 で同じポート番号を持つ
sockets = Socket.tcp_server_sockets(0)
sockets.each {|s| p s.local_address }
# => #<Addrinfo: [::]:53114 TCP>
#   #<Addrinfo: 0.0.0.0:53114 TCP>
  
# ブロックにソケットの配列が渡される
Socket.tcp_server_sockets(0) {|sockets|
  p sockets # => [#<Socket:fd 3>, #<Socket:fd 4>]
}
```

- **param** `host` -- 割り当てるホスト名
- **param** `port` -- 割り当てるポート番号
- **SEE** [m:Socket.tcp_server_loop]

### def Socket.udp_server_loop(port) {|msg, msg_src| ... } -> ()
### def Socket.udp_server_loop(host, port) {|msg, msg_src| ... } -> ()

UDP のサーバを起動して、メッセージが来るごとにブロックを呼び出します。

ブロックに渡される引数は msg と msg_src の 2 つで、
msg は受け取ったメッセージ文字列で、 msg_src は
通信相手の [c:Socket::UDPSource] オブジェクトです。

- **param** `host` -- 割り当てるホスト名
- **param** `port` -- 割り当てるポート番号
- **SEE** [m:Socket.udp_server_sockets], [m:Socket.udp_server_loop_on]

### def Socket.udp_server_loop_on(sockets) {|msg, msg_src| ... } -> ()

sockets (UDP のソケット)に対し、通信を待ち受けます。

[m:Socket.udp_server_sockets] の返り値がこれの引数に適切です。

ソケットからメッセージを受け取るたびにブロックを呼び出します。
ブロックに渡される引数は msg と msg_src の 2 つで、
msg は受け取ったメッセージ文字列で、 msg_src は
通信相手の [c:Socket::UDPSource] オブジェクトです。

無限ループ構造になっています。

- **param** `sockets` -- 通信を待ち受けるソケットの配列
- **SEE** [m:Socket.udp_server_recv], [m:Socket.udp_server_loop]

### def Socket.udp_server_recv(sockets){|msg, msg_src| ... } -> ()

socketsで与えられた各 UDP ソケットからデータを読み取ります。

各ソケットからメッセージを読み取るごとにブロックを呼び出します。
ブロックに渡される引数は msg と msg_src の 2 つで、
msg は受け取ったメッセージ文字列で、 msg_src は
通信相手の [c:Socket::UDPSource] オブジェクトです。

[m:Socket.udp_server_loop] はこのメソッドの用いて以下のようにして実装できます。

```text
require 'socket'

udp_server_sockets(host, port) {|sockets|
  loop {
    readable, _, _ = IO.select(sockets)
    udp_server_recv(readable) {|msg, msg_src| ... }
  }
}
```

- **param** `sockets` -- 読み込むソケットの配列

### def Socket.udp_server_sockets(port) -> [Sockets]
### def Socket.udp_server_sockets(host, port) -> [Sockets]
### def Socket.udp_server_sockets(port) {|sockets| ... } -> object
### def Socket.udp_server_sockets(host, port) {|sockets| ... } -> object

UDP で host:port を待ち受けるサーバ側のソケットを作成します。

ブロックなしの場合は、ソケットオブジェクトの配列を返します。

ブロック付きの場合は、ソケットオブジェクトをそのブロックに渡して呼び出します。ブロック終了時にそれらのソケットを閉じます。

port が 0 の場合は、実際のポート番号は動的に選ばれます。
ただし返り値のソケットはすべて同じ番号を持ちます。

```ruby
# UDP/IP echo server
require 'socket'

Socket.udp_server_sockets(0) {|sockets|
  p sockets.first.local_address.ip_port     # => 32963
  Socket.udp_server_loop_on(sockets) {|msg, msg_src|
    msg_src.reply msg
  }
}
```

- **param** `host` -- 割り当てるホスト名
- **param** `port` -- 割り当てるポート番号

### def Socket.unix(path) -> Socket
### def Socket.unix(path){|sock| ... } -> object

Unix クライアントソケットを生成します。

ブロックが省略されたときは、生成されたソケットが返されます。

ブロックが渡されたときは、生成されたソケットを引数としてブロックを呼び出します。メソッドの返り値はブロックの評価値となります。また、ブロックの終了後にソケットを [m:IO#close] します。

```ruby
require 'socket'

# /tmp/sock と通信する
Socket.unix("/tmp/sock") {|sock|
  t = Thread.new { IO.copy_stream(sock, STDOUT) }
  IO.copy_stream(STDIN, sock)
  t.join
}
```

- **param** `path` -- 接続対象のパス(文字列)

### def Socket.unix_server_loop(path) {|socket, client_addrinfo| ... } -> ()

Unix サーバソケットを生成し、新しい接続を受け入れるごとにブロックを呼び出します。

ブロックには新しい接続を表すソケットオブジェクトと、クライアントアドレスを表す [c:Addrinfo] オブジェクトが渡されます。

ブロックの実行が終わってもソケットは close されません。
アプリケーション側が明示的に close する必要があります。

path という名前のファイルが既に存在するときは、そのファイルのオーナである場合は先にそのファイルを削除してしまいます。
これは path が悪意あるユーザによって変更されない場合に限りは安全です。
つまり、 /tmp/malicious-users-directory/socket という名前のパスは使うべきではありません。
/tmp にスティッキービットが立っている場合、/tmp/socket や
/tmp/your-private-directory/socket というパス名は安全と考えて良いでしょう。

- **param** `path` -- 接続を待ち受けるパス(文字列)

### def Socket.unix_server_socket(path) -> Socket
### def Socket.unix_server_socket(path){|sock| ... } -> object

Unix サーバソケットを生成します。

ブロックが省略されたときは、生成されたソケットが返されます。

ブロックが渡されたときは、生成されたソケットを引数としてブロックを呼び出します。メソッドの返り値はブロックの評価値となります。また、ブロックの終了後にソケットを [m:IO#close] します。

```ruby
require 'socket'

socket = Socket.unix_server_socket("/tmp/s")
p socket                  # => #<Socket:fd 3>
p socket.local_address    # => #<Addrinfo: /tmp/s SOCK_STREAM>
  
Socket.unix_server_socket("/tmp/sock") {|s|
  p s                     # => #<Socket:fd 3>
  p s.local_address       # => # #<Addrinfo: /tmp/sock SOCK_STREAM>
}
```

- **param** `path` -- 接続を待ち受けるパス(文字列)

### def Socket.getifaddrs -> [Socket::Ifaddr]

インターフェイスのアドレスを [c:Socket::Ifaddr] の配列で返します。

本メソッドはマルチキャスト通信が可能なインターフェイスを見つけるために使う事ができます。

```ruby
require 'socket'

pp Socket.getifaddrs.reject {|ifaddr|
  !ifaddr.addr.ip? || (ifaddr.flags & Socket::IFF_MULTICAST == 0)
}.map {|ifaddr| [ifaddr.name, ifaddr.ifindex, ifaddr.addr] }
# => [["eth0", 2, #<Addrinfo: 221.186.184.67>],
#    ["eth0", 2, #<Addrinfo: fe80::216:3eff:fe95:88bb%eth0>]]
```

```ruby title="例(GNU/Linux)"
require 'socket'

pp Socket.getifaddrs
# => [#<Socket::Ifaddr lo UP,LOOPBACK,RUNNING,0x10000 PACKET[protocol=0 lo hatype=772 HOST hwaddr=00:00:00:00:00:00]>,
#    #<Socket::Ifaddr eth0 UP,BROADCAST,RUNNING,MULTICAST,0x10000 PACKET[protocol=0 eth0 hatype=1 HOST hwaddr=00:16:3e:95:88:bb] broadcast=PACKET[protocol=0 eth0 hatype=1 HOST hwaddr=ff:ff:ff:ff:ff:ff]>,
#    #<Socket::Ifaddr sit0 NOARP PACKET[protocol=0 sit0 hatype=776 HOST hwaddr=00:00:00:00]>,
#    #<Socket::Ifaddr lo UP,LOOPBACK,RUNNING,0x10000 127.0.0.1 netmask=255.0.0.0>,
#    #<Socket::Ifaddr eth0 UP,BROADCAST,RUNNING,MULTICAST,0x10000 221.186.184.67 netmask=255.255.255.240 broadcast=221.186.184.79>,
#    #<Socket::Ifaddr lo UP,LOOPBACK,RUNNING,0x10000 ::1 netmask=ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff>,
#    #<Socket::Ifaddr eth0 UP,BROADCAST,RUNNING,MULTICAST,0x10000 fe80::216:3eff:fe95:88bb%eth0 netmask=ffff:ffff:ffff:ffff::>]
```

```ruby title="例(FreeBSD)"
require 'socket'

pp Socket.getifaddrs
# => [#<Socket::Ifaddr usbus0 UP,0x10000 LINK[usbus0]>,
#    #<Socket::Ifaddr re0 UP,BROADCAST,RUNNING,MULTICAST,0x800 LINK[re0 3a:d0:40:9a:fe:e8]>,
#    #<Socket::Ifaddr re0 UP,BROADCAST,RUNNING,MULTICAST,0x800 10.250.10.18 netmask=255.255.255.? (7 bytes for 16 bytes sockaddr_in) broadcast=10.250.10.255>,
#    #<Socket::Ifaddr re0 UP,BROADCAST,RUNNING,MULTICAST,0x800 fe80:2::38d0:40ff:fe9a:fee8 netmask=ffff:ffff:ffff:ffff::>,
#    #<Socket::Ifaddr re0 UP,BROADCAST,RUNNING,MULTICAST,0x800 2001:2e8:408:10::12 netmask=UNSPEC>,
#    #<Socket::Ifaddr plip0 POINTOPOINT,MULTICAST,0x800 LINK[plip0]>,
#    #<Socket::Ifaddr lo0 UP,LOOPBACK,RUNNING,MULTICAST LINK[lo0]>,
#    #<Socket::Ifaddr lo0 UP,LOOPBACK,RUNNING,MULTICAST ::1 netmask=ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff>,
#    #<Socket::Ifaddr lo0 UP,LOOPBACK,RUNNING,MULTICAST fe80:4::1 netmask=ffff:ffff:ffff:ffff::>,
#    #<Socket::Ifaddr lo0 UP,LOOPBACK,RUNNING,MULTICAST 127.0.0.1 netmask=255.?.?.? (5 bytes for 16 bytes sockaddr_in)>]
```

#%since 3.4
### def Socket.tcp_fast_fallback -> bool
### def Socket.tcp_fast_fallback=(enable)

Happy Eyeballs Version 2([rfc:8305])を [m:TCPSocket.new] と [m:Socket.tcp] で既定で有効にするかどうかを取得・設定します。

#%since 4.1
`true` にすると、[m:TCPSocket.new] と [m:Socket.tcp] の両方で Happy Eyeballs Version 2 が有効になります。`false` にすると Ruby 3.3 以前の動作に戻ります。
#%else
`true` にすると、[m:TCPSocket.new] と [m:Socket.tcp] の両方で Happy Eyeballs Version 2 が有効になります(Windows では [m:TCPSocket.new] はこのアルゴリズムに対応していません)。`false` にすると Ruby 3.3 以前の動作に戻ります。
#%end

明示的に設定しなければ既定値は `true` です。

#%since 4.0
ただし、環境変数 `RUBY_TCP_NO_FAST_FALLBACK=1` が設定されている場合、既定値は `false` になります。

#%end
メソッド呼び出しごとに制御したい場合は、各メソッドのキーワード引数 `fast_fallback` を使ってください。

- **param** `enable` -- `true` なら Happy Eyeballs Version 2 を有効に、`false` なら無効にします。

```ruby
require 'socket'

p Socket.tcp_fast_fallback   # => true

Socket.tcp_fast_fallback = false
p Socket.tcp_fast_fallback   # => false
```

- **SEE** [m:Socket.tcp]
- **SEE** [m:TCPSocket.new]

#%end

## Instance Methods

### def accept -> Array

新しい接続を受け付けて、新しい接続に対するソケットとアドレスのペアを返します。[man:accept(2)] を参照。

たとえば IPv4 の TCP サーバソケットを生成し、accept でクライアントからの接続を受け付けるには以下のようにします。

```ruby title="例"
require 'socket'

serv = Socket.new(Socket::AF_INET, Socket::SOCK_STREAM, 0)
sockaddr = Socket.sockaddr_in(8080, "0.0.0.0")
serv.bind(sockaddr)
serv.listen(5)
sock = serv.accept
```

### def accept_nonblock(exception: true) -> Array | :wait_readable

ソケットをノンブロッキングモードに設定した後、
[man:accept(2)] を呼び出します。

引数、返り値は [m:Socket#accept] と同じです。

[man:accept(2)] がエラーになった場合、
EAGAIN, EINTR を含め例外 [c:Errno::EXXX] が発生します。

- **param** `exception` -- false を指定すると、[c:IO::WaitReadable] を extend した例外を発生させる代わりに `:wait_readable` を返します。

### def bind(my_sockaddr) -> 0

ソケットを my_sockaddr に結合します。[man:bind(2)]
と同じ働きをします。

- **param** `my_sockaddr` -- [ref:lib:socket#pack_string]もしくは[c:Addrinfo]オブジェクトを指定します。
- **return** -- 0 を返します。

### def connect(server_sockaddr) -> 0

[man:connect(2)] でソケットを接続します。

server_sockaddr は、
[ref:lib:socket#pack_string]
もしくは [c:Addrinfo] オブジェクトです。

0 を返します。

- **param** `server_sockaddr` -- 接続先アドレス
- **raise** `Errno::EXXX` -- [man:connect(2)] がエラーを報告した場合に発生します。詳しくは
       man を参照してください。

たとえば IPv4 の TCP ソケットを生成し、connect で www.ruby-lang.org:80 に接続するには以下のようにします。

```ruby title="例"
require 'socket'

s = Socket.new(Socket::AF_INET, Socket::SOCK_STREAM, 0)
sockaddr = Socket.sockaddr_in(80, "www.ruby-lang.org")
s.connect(sockaddr)
s.write "GET / HTTP/1.0\r\n\r\n"
print s.read
```

### def connect_nonblock(server_sockaddr, exception: true) -> 0 | :wait_writable

ソケットをノンブロッキングモードに設定した後、
[man:connect(2)] を呼び出します。

引数、返り値は [m:Socket#connect] と同じです。

connect が EINPROGRESS エラーを報告した場合、その例外(Errno::EINPROGRESS)
には [c:IO::WaitWritable] が [m:Object#extend] されます。
これを connect_nonblock をリトライするために使うことができます。

```ruby
# Pull down Google's web page
require 'socket'
include Socket::Constants
socket = Socket.new(AF_INET, SOCK_STREAM, 0)
sockaddr = Socket.sockaddr_in(80, 'www.google.com')
begin # emulate blocking connect
  socket.connect_nonblock(sockaddr)
rescue IO::WaitWritable
  IO.select(nil, [socket]) # wait 3-way handshake completion
  begin
    socket.connect_nonblock(sockaddr) # check connection failure
  rescue Errno::EISCONN
  end
end
socket.write("GET / HTTP/1.0\r\n\r\n")
results = socket.read
```

- **param** `server_sockaddr` -- 接続先アドレス
- **param** `exception` -- false を指定すると、[c:IO::WaitWritable] を extend した例外を発生させる代わりに `:wait_writable` を返します。また、既に接続している場合は [c:Errno::EISCONN] を発生させる代わりに 0 を返します。
- **raise** `Errno::EXXX` -- [man:connect(2)] がエラーを報告した場合に発生します。詳しくは
       man を参照してください。

### def listen(backlog) -> 0

[man:listen(2)] と同じ働きをします。

0 を返します。

- **param** `backlog` -- 接続を保留できる最大数

- **return** -- 0 を返します。

### def recvfrom(maxlen, flags=0) -> [String, Addrinfo]

ソケットからデータを受け取ります。

[m:BasicSocket#recv] と同様ですが、返り値としてデータ文字列と相手ソケットのアドレスのペアが返されます。

flags には Socket::MSG_* という定数の bitwise OR を渡します。
詳しくは [man:recvfrom(2)] を参照してください。

- **param** `maxlen` -- ソケットから受けとるデータの最大値
- **param** `flags` -- フラグ
- **raise** `Errno::EXXX` -- [man:recvfrom(2)] がエラーを報告した場合に発生します。詳しくは
       Errno と man を見てください。
例:

```ruby
require 'socket'

s1 = Socket.new(Socket::AF_INET, Socket::SOCK_DGRAM, 0)
s2 = Socket.new(Socket::AF_INET, Socket::SOCK_DGRAM, 0)
s1.bind(Socket.sockaddr_in(0, "0.0.0.0"))
s2.send("foo", 0, s1.getsockname)
mesg, sockaddr = s1.recvfrom(10)
p mesg                                    # => "foo"
p sockaddr                                # => "\002\000\200r\177\000\000\001\000\000\000\000\000\000\000\000"
p Socket.unpack_sockaddr_in(sockaddr)     # => [32882, "127.0.0.1"]
```

### def recvfrom_nonblock(maxlen, flags=0, outbuf=nil, exception: true) -> [String, Addrinfo] | :wait_readable

ソケットをノンブロッキングモードに設定した後、
[man:recvfrom(2)] を呼び出します。

引数、返り値は [m:Socket#recvfrom] と同じです。

[man:recvfrom(2)] がエラーになった場合、
EAGAIN, EINTR を含め例外 [c:Errno::EXXX] が発生します。
Errno::EWOULDBLOCK、Errno::EAGAIN のような待ってからリトライすることが可能であることを意味する例外には、[c:IO::WaitReadable] が extend
されています。

- **param** `maxlen` -- ソケットから受けとるデータの最大値
- **param** `flags` -- フラグ
- **param** `outbuf` -- 受け取ったデータを格納する文字列を指定します。
- **param** `exception` -- false を指定すると、[c:IO::WaitReadable] を extend した例外を発生させる代わりに `:wait_readable` を返します。
- **raise** `Errno::EXXX` -- [man:recvfrom(2)] がエラーを報告した場合に発生します。詳しくは
       man を参照してください

### def sysaccept -> Array

接続したクライアントのファイル記述子とアドレスのペアを返すことを除けば [m:Socket#accept] と同じです。

### def ipv6only! -> ()

ソケットの IPV6_V6ONLY オプションを有効にします。

IPV6_V6ONLY オプションが使えない場合はこのメソッドは何もしません。

## Constants

#%include(constants)
