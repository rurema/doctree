---
type: library
category: Network
---
名前解決に resolv を使用するためのライブラリです。

# redefine IPSocket

## Class Methods

### def IPSocket.getaddress(host) -> String

[m:IPSocket.getaddress] を置きかえ、
[lib:resolv] ライブラリを使い名前解決します。

- **param** `host` -- ホスト名を指定します。
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

# redefine TCPSocket

## Class Methods

#%since 4.1
### def TCPSocket.open(host, serv, local_host=nil, local_service=nil, **kwargs) -> TCPSocket
### def TCPSocket.new(host, serv, local_host=nil, local_service=nil, **kwargs) -> TCPSocket
#%else
### def TCPSocket.open(host, serv, local_host=nil, local_service=nil) -> TCPSocket
### def TCPSocket.new(host, serv, local_host=nil, local_service=nil) -> TCPSocket
#%end

[m:TCPSocket.new] のパラメータ host と local_host
の名前解決に [lib:resolv] ライブラリを使います。

#%since 4.1
キーワード引数は、そのまま元の [m:TCPSocket.new] に渡します。
ただし、`host` と `local_host` の名前解決は元のメソッドを呼び出す前に行うため、`resolv_timeout` や `open_timeout` で指定したタイムアウトはこの名前解決には適用されません。
#%else
このライブラリを require すると、[m:TCPSocket.new] にキーワード引数を指定できなくなります。指定すると [c:TypeError] などの例外が発生します。
#%end

- **param** `host` --           ホスト名、またはインターネットアドレスを示す文字列を指定します。
- **param** `serv` --           /etc/services (または NIS) に登録されているサービス名かポート番号を指定します。
- **param** `local_host` --     ホスト名、またはインターネットアドレスを示す文字列を指定します。
- **param** `local_service` --  /etc/services (または NIS) に登録されているサービス名かポート番号を指定します。
#%since 4.1
- **param** `kwargs` --         `connect_timeout:` など、[m:TCPSocket.new] のキーワード引数を指定します。
#%end
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

# redefine UDPSocket

## Instance Methods

### def bind(host, port) -> Integer

[m:UDPSocket#bind]のパラメータ host の名前解決に [lib:resolv]
ライブラリを使います。

- **param** `host` -- bindするホスト名を文字列で指定します。
- **param** `port` -- bindするポートを指定します。
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

### def connect(host, port) -> Integer

[m:UDPSocket#connect] のパラメータ host の名前解決に
[lib:resolv] ライブラリを使います。

- **param** `host` -- connect するホスト名を文字列で指定します。
- **param** `port` -- connect するポートを指定します。
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

### def send(mesg, flags , dest_sockaddr=nil) -> Integer
### def send(mesg, flags, host, port) -> Integer

4 引数の形式で [m:UDPSocket#send] 実行したとき、パラメータ host の名前解決に
[lib:resolv] ライブラリを使います。

- **param** `mesg` -- 送るデータを文字列で与えます。
- **param** `flags` -- フラグを指定します。
- **param** `dest_sockaddr` -- データを送る先のアドレスを指定します。
- **param** `host` -- データを送る先のホストを指定します。
- **param** `port` -- データを送る先のポートを指定します。
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

# redefine SOCKSSocket

## Class Methods

### def SOCKSSocket.new(host, serv) -> SOCKSSocket

[m:SOCKSSocket.new]のパラメータ host の名前解決に [lib:resolv]
ライブラリを使います。

- **param** `host` -- ホスト名を文字列で指定します。
- **param** `serv` -- ホスト名を文字列で指定します。
- **raise** `SocketError` -- 名前解決に失敗した場合に発生します。

