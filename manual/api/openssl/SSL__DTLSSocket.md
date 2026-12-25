---
library: openssl
since: "4.1"
---
# class OpenSSL::SSL::DTLSSocket < OpenSSL::SSL::SSLSocket

DTLS(Datagram Transport Layer Security)で通信するためのクラスです。

[c:OpenSSL::SSL::SSLSocket] のサブクラスで、1 つの DTLSSocket が 1 つの相手との接続を表します。
コンテキストには [m:OpenSSL::SSL::SSLContext.dtls] で生成したものを使います。
下位のソケット(通常は [c:UDPSocket])は、[m:OpenSSL::SSL::SSLSocket#accept] する側でもあらかじめ相手に接続しておく必要があります。

OpenSSL 3.2 以降で DTLS が有効な場合にのみ定義されます。

### 再送

ブロックするメソッドは、下位のソケットを待つ間に [m:OpenSSL::SSL::DTLSSocket#handle_events] を呼び出して再送を行います。
[m:OpenSSL::SSL::SSLSocket#connect_nonblock] などのノンブロッキングのメソッドを使うプログラムは、ハンドシェイクの後も含めて、[m:OpenSSL::SSL::DTLSSocket#event_timeout] の秒数が経過したら [m:OpenSSL::SSL::DTLSSocket#handle_events] を呼び出す必要があります。

```ruby invalid
loop do
  case ssl.connect_nonblock(exception: false)
  when :wait_readable
    udp.wait_readable(ssl.event_timeout)
  when :wait_writable
    udp.wait_writable(ssl.event_timeout)
  else
    break
  end
  ssl.handle_events
end
```

### 例

ループバックアドレスでサーバとクライアントが通信する例です。

```ruby
require 'socket'
require 'openssl'

key = OpenSSL::PKey::RSA.new(2048)
cert = OpenSSL::X509::Certificate.new
cert.subject = cert.issuer = OpenSSL::X509::Name.parse("/CN=localhost")
cert.public_key = key
cert.serial = 1
cert.not_before = Time.now - 60
cert.not_after = Time.now + 3600
cert.sign(key, "SHA256")

server_udp = UDPSocket.new
server_udp.bind("127.0.0.1", 0)
client_udp = UDPSocket.new
client_udp.bind("127.0.0.1", 0)
server_udp.connect("127.0.0.1", client_udp.addr[1])
client_udp.connect("127.0.0.1", server_udp.addr[1])

server_ctx = OpenSSL::SSL::SSLContext.dtls
server_ctx.add_certificate(cert, key)
server = OpenSSL::SSL::DTLSSocket.new(server_udp, server_ctx)
# この例では自己署名証明書を使うので、クライアントは証明書を検証しない
client = OpenSSL::SSL::DTLSSocket.new(client_udp)

thread = Thread.new do
  server.accept
  server.syswrite("pong: " + server.sysread(2048))
end
client.connect
client.syswrite("ping")
p client.sysread(2048) # => "pong: ping"
p client.ssl_version   # => "DTLSv1.2"
thread.join
```

## Class Methods

### def OpenSSL::SSL::DTLSSocket.new(io, context = OpenSSL::SSL::SSLContext.dtls, sync_close: nil) -> OpenSSL::SSL::DTLSSocket

`io` をラップして DTLSSocket オブジェクトを生成します。

- **param** `io` -- 相手に接続済みのソケット
- **param** `context` -- [m:OpenSSL::SSL::SSLContext.dtls] で生成したコンテキスト
- **param** `sync_close` -- 真を指定すると、DTLSSocket を閉じるときに `io` も閉じます

## Instance Methods

### def mtu=(mtu)

接続の MTU を設定します。

ハンドシェイクのメッセージは、この値以下の大きさ(IP ヘッダと UDP ヘッダを除いたバイト数)のデータグラムで送られます。
[m:OpenSSL::SSL::SSLContext#options=] に `OpenSSL::SSL::OP_NO_QUERY_MTU` も指定する必要があります。指定しないと、ハンドシェイクの開始時に OpenSSL がこの値を破棄します。

- **param** `mtu` -- MTU のバイト数
- **raise** `OpenSSL::SSL::SSLError` -- 設定に失敗した場合に発生します

### def event_timeout -> Float | nil

[m:OpenSSL::SSL::DTLSSocket#handle_events] を呼び出すべきときまでの秒数を返します。

タイマーが動いていない場合は nil を返します。

- **raise** `OpenSSL::SSL::SSLError` -- 取得に失敗した場合に発生します

### def handle_events -> nil

OpenSSL の `SSL_handle_events` 関数を 1 回呼び出します。

[m:OpenSSL::SSL::DTLSSocket#event_timeout] の時間が経過していれば、相手から応答のないメッセージを再送します。
このメソッドはブロックしません。

- **raise** `OpenSSL::SSL::SSLError` -- 失敗した場合(何度再送しても相手が応答しない場合など)に発生します

### def srtp_profile -> String | nil

ハンドシェイクで選ばれた SRTP プロテクションプロファイルの名前を返します。

選ばれていない場合は nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#srtp_profiles=]
