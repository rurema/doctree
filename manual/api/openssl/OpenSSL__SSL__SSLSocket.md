---
library: openssl
include:
  - Enumerable
  - OpenSSL::SSL::SocketForwarder
  - OpenSSL::Buffering
---
# class OpenSSL::SSL::SSLSocket < Object

ソケットをラップして SSL での認証と暗号通信を実現するためのクラスです。

### 例

SSL/TLS サーバに接続して write します。

```ruby
require 'socket'
require 'openssl'
include OpenSSL
  
ctx = SSL::SSLContext.new
ctx.set_params(verify_mode: OpenSSL::SSL::VERIFY_PEER, verify_hostname: true)
  
soc = TCPSocket.new('www.example.com', 443)
ssl = SSL::SSLSocket.new(soc, ctx)
ssl.hostname = 'www.example.com' # SNI
ssl.connect
ssl.post_connection_check('www.example.com')
raise "verification error" if ssl.verify_result != OpenSSL::X509::V_OK
print ssl.peer_cert.to_text
  
# HTTP リクエストを送信
ssl.write("GET / HTTP/1.1\r\n")
ssl.write("Host: www.example.com\r\n")
ssl.write("Connection: close\r\n")
ssl.write("\r\n")
print ssl.read
  
ssl.close
soc.close
```

## Class Methods

### def OpenSSL::SSL::SSLSocket.new(socket) -> OpenSSL::SSL::SSLSocket
### def OpenSSL::SSL::SSLSocket.new(socket, context) -> OpenSSL::SSL::SSLSocket

socket をラップして SSLSocket オブジェクトを生成します。

socket には ラップする [c:TCPSocket] オブジェクトを与え、
context には SSL の設定情報を所持している
[c:OpenSSL::SSL::SSLContext] オブジェクトを与えます。

context を省略した場合は [m:OpenSSL::SSL::SSLContext.new] で新たにコンテキストを生成してそれを用います。
#%since 4.1

socket には [c:TCPSocket] などのソケット以外にも、`write_nonblock`・`read_nonblock`・`wait_readable`・`wait_writable`・`close`・`closed?` の各メソッドを持ち、[c:IO] の同名のメソッドと同じように振る舞うオブジェクトを指定できます。
今後のバージョンでは、[c:IO] の他のメソッドも必要になる可能性があります。
#%end

- **param** `socket` -- ラップするソケット
- **param** `context` -- SSL の設定情報を持つ SSL コンテキストオブジェクト
- **raise** `OpenSSL::SSL::SSLError` -- オブジェクトの生成に失敗した場合に発生します

## Instance Methods

### def io -> IO
### def to_io -> IO

SSLSocket オブジェクトを生成する時に渡されたソケットを返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket.new]

### def context -> OpenSSL::SSL::SSLContext

SSLSocket オブジェクトを生成する時に渡されたコンテクストを返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket.new]

### def sync_close -> bool

SSLSocket を close するときにラップしているソケットも close するかどうかを返します。

true でソケットも close します。

### def sync_close=(bool)

SSLSocket を close するときにラップしているソケットも close するかどうかを設定します。

true でソケットも close するようになります。

- **param** `bool` -- 設定する真偽値

#%since 4.1
### def timeout -> Numeric | nil
{: since="3.4.0"}
### def timeout=(numeric)
{: since="3.4.0"}

ラップされているソケットに設定されている入出力のタイムアウトを秒単位で取得・設定します。

[m:IO#timeout], [m:IO#timeout=] と同様です。

- **param** `numeric` -- タイムアウトの秒数。nil を指定するとタイムアウトを解除します

### def min_version=(version)

この接続で使う SSL/TLS プロトコルバージョンの下限を設定します。

[m:OpenSSL::SSL::SSLContext#min_version=] と違い、この接続にだけ適用されます。指定できる値は同じです。
ハンドシェイクを行う前に呼び出してください。

- **param** `version` -- 設定するプロトコルバージョンの下限(整数の定数、シンボル、もしくは nil)
- **raise** `OpenSSL::SSL::SSLError` -- バージョンの設定に失敗した場合に発生します
- **raise** `ArgumentError` -- `version` が認識できない値の場合に発生します
- **SEE** [m:OpenSSL::SSL::SSLSocket#max_version=]

### def max_version=(version)

この接続で使う SSL/TLS プロトコルバージョンの上限を設定します。

指定できる値などは [m:OpenSSL::SSL::SSLSocket#min_version=] と同様です。

- **param** `version` -- 設定するプロトコルバージョンの上限(整数の定数、シンボル、もしくは nil)
- **raise** `OpenSSL::SSL::SSLError` -- バージョンの設定に失敗した場合に発生します
- **raise** `ArgumentError` -- `version` が認識できない値の場合に発生します
- **SEE** [m:OpenSSL::SSL::SSLSocket#min_version=]

### def add_certificate(certificate, pkey, extra_certs = nil) -> self

この接続で使う証明書とその秘密鍵を追加します。

[m:OpenSSL::SSL::SSLContext#add_certificate] と違い、この接続にだけ適用されます。引数の意味は同じです。
ハンドシェイクを行う前に呼び出してください。

- **param** `certificate` -- 追加する証明書([c:OpenSSL::X509::Certificate] のインスタンス)
- **param** `pkey` -- `certificate` に対応する秘密鍵([c:OpenSSL::PKey::PKey] のインスタンス)
- **param** `extra_certs` -- `certificate` に続けて送信する証明書チェイン([c:OpenSSL::X509::Certificate] の配列)
- **raise** `ArgumentError` -- `certificate` が公開鍵を含んでいない場合や、`pkey` が `certificate` の公開鍵と一致しない場合に発生します
- **raise** `OpenSSL::SSL::SSLError` -- 証明書や秘密鍵の設定に失敗した場合に発生します

#%end

### def cert -> OpenSSL::X509::Certificate | nil

自分自身を証明する証明書を返します。

自分自身を証明する証明書を使わなかった場合は nil を返します。
[m:OpenSSL::SSL::SSLSocket#connect] や [m:OpenSSL::SSL::SSLSocket#accept]
で SSL/TLS ハンドシェイクを行う前にこのメソッドを呼んだ場合も nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#cert]

### def peer_cert -> OpenSSL::X509::Certificate | nil

接続相手の証明書オブジェクトを返します。

[m:OpenSSL::SSL::SSLSocket#connect] や [m:OpenSSL::SSL::SSLSocket#accept]
で SSL/TLS ハンドシェイクを行う前にこのメソッドを呼ぶと nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket#peer_cert_chain]

### def peer_cert_chain -> [OpenSSL::X509::Certificate] | nil

接続相手の証明書チェインを [c:OpenSSL::X509::Certificate] オブジェクトの配列で返します。

[m:OpenSSL::SSL::SSLSocket#connect] や [m:OpenSSL::SSL::SSLSocket#accept]
で SSL/TLS ハンドシェイクを行う前にこのメソッドを呼ぶと nil を返します。

以下の順の配列を返します。

```text
[接続相手の証明書, 下位CAの証明書,... 中間CAの証明書]
```

ルート CA の証明書は含まれないことに注意してください。

- **SEE** [m:OpenSSL::SSL::SSLSocket#peer_cert]

### def state -> String

現在の状態をアルファベット 6 文字の文字列で返します。

### def cipher -> [String, String, Integer, Integer]

現在実際に使われている暗号の情報を配列で返します。

返される配列の形式は以下の例のように [暗号名, TLS/SSLのバージョン, 鍵長, アルゴリズムで使われる bit 数] となります。

```text
["DES-CBC3-SHA", "TLSv1/SSLv3", 168, 168]
```

[m:OpenSSL::SSL::SSLSocket#connect] や [m:OpenSSL::SSL::SSLSocket#accept]
で SSL/TLS ハンドシェイクを行う前にこのメソッドを呼ぶと nil を返します。

### def pending -> Integer | nil

OpenSSL内部のバッファが保持している、直ちに読み取り可能なデータのバイト数を返します。

ハンドシェイク開始前には nil を返します。

#%since 4.1
### def accept(timeout: self.timeout) -> self
#%else
### def accept -> self
#%end

TLS/SSL 通信をサーバモードとして開始し、クライアントからのハンドシェイク開始を待ち、クライアントとのハンドシェイクを実行します。

#%since 4.1
`timeout` 秒以内にハンドシェイクが完了しない場合は例外 [c:IO::TimeoutError] が発生します。
`timeout` を省略した場合はラップされているソケットのタイムアウト
([m:OpenSSL::SSL::SSLSocket#timeout])を使います。

- **param** `timeout` -- ハンドシェイクのタイムアウトの秒数。nil を指定するとタイムアウトしません
#%end
- **raise** `OpenSSL::SSL::SSLError` -- ハンドシェイクに失敗した(VERIFY_PEER で証明書の検証に失敗した場合や、プロトコル合意に失敗したなど)
       場合に発生します
#%since 4.1
- **raise** `IO::TimeoutError` -- `timeout` 秒以内にハンドシェイクが完了しなかった場合に発生します
#%end
- **SEE** [m:OpenSSL::SSL::SSLSocket#connect],
     [m:OpenSSL::SSL::SSLSocket#accept_nonblock]

#%since 4.1
### def connect(timeout: self.timeout) -> self
#%else
### def connect -> self
#%end

TLS/SSl 通信をクライアントモードとして開始し、サーバとのハンドシェイクを実行します。

#%since 4.1
`timeout` 秒以内にハンドシェイクが完了しない場合は例外 [c:IO::TimeoutError] が発生します。
`timeout` を省略した場合はラップされているソケットのタイムアウト
([m:OpenSSL::SSL::SSLSocket#timeout])を使います。

- **param** `timeout` -- ハンドシェイクのタイムアウトの秒数。nil を指定するとタイムアウトしません
#%end
- **raise** `OpenSSL::SSL::SSLError` -- ハンドシェイクに失敗した(VERIFY_PEER で証明書の検証に失敗した場合や、プロトコル合意に失敗したなど)
       場合に発生します
#%since 4.1
- **raise** `IO::TimeoutError` -- `timeout` 秒以内にハンドシェイクが完了しなかった場合に発生します
#%end
- **SEE** [m:OpenSSL::SSL::SSLSocket#accept],
     [m:OpenSSL::SSL::SSLSocket#connect_nonblock]

### def post_connection_check(hostname) -> true

接続後検証を行います。

検証に成功した場合は true を返し、失敗した場合は例外
[c:OpenSSL::SSL::SSLError] を発生させます。

OpenSSL の API では、
[m:OpenSSL::SSL::SSLSocket#connect] や [m:OpenSSL::SSL::SSLSocket#accept]
での検証は実用的には不完全です。
CA が証明書に署名してそれが失効していないことしか確認しません。
実用上は証明書に記載されている事項を見て、接続先が妥当であるかを確認する必要があります。通常は接続先ホストの FQDN と証明書に記載されている FQDN が一致しているかどうかを調べます。このメソッドはその FQDN のチェックを行ないます。

- **param** `hostname` -- チェックする FQDN の文字列
- **raise** `OpenSSL::SSL::SSLError` -- チェックに失敗した場合に発生します

### def sysclose -> nil

接続を閉じます。相手に'close notify'を送ります。

このメソッドは openssl ライブラリ内で管理しているバッファをフラッシュせずに接続を閉じます。そのため、通常はこれではなく [m:OpenSSL::Buffering#close] を呼ぶべきです。

[m:OpenSSL::SSL::SSLSocket#sync_close] が真である場合はこのメソッドを呼びだした時点で自身が保持しているソケットを同時に閉じます。

#%since 4.1
### def ssl_shutdown -> 0 | 1 | :wait_readable | :wait_writable

OpenSSL の `SSL_shutdown` 関数を 1 回呼び出します。

[m:OpenSSL::Buffering#close] や [m:OpenSSL::SSL::SSLSocket#close_write] が内部で使う低水準のメソッドです。
ソケットは閉じず、[c:OpenSSL::Buffering] の書き込みバッファも書き出しません。

最初の呼び出しでは相手に close_notify アラートを送ります。送信しただけで相手の close_notify をまだ受信していなければ 0 を、受信も済んでいれば 1 を返します。
もう一度呼び出すと相手の close_notify の受信を試み、受信できれば 1 を返します。

このメソッドはブロックしません。ソケットの準備ができていない場合は `:wait_readable` または `:wait_writable` を返します。

ほとんどの場合、このメソッドはアラートの送信にだけ使えば十分です。相手のアラートは、終端に達するまでソケットから読み込めば受け取れます。

- **raise** `OpenSSL::SSL::SSLError` -- ハンドシェイクを開始する前に呼び出した場合や、回復できないエラーが起きた場合に発生します
- **raise** `SystemCallError` -- ソケットへの入出力でエラーが起きた場合に発生します

#%end

### def sysread(length, buf=nil) -> String

データをバッファを経由せずに暗号化通信路から読み込み、読み込んだデータを文字列で返します。

基本的にはこのメソッドは使わず、[c:OpenSSL::Buffering] のメソッドを使ってデータを読み込むべきです。

length で読み込むバイト数を指定します。

bufに文字列を指定するとその文字列のメモリ領域にデータを直接書き込み、その String オブジェクトを返します。

[m:IO#sysread] と同様です。

- **param** `length` -- 読み込むバイト数を指定します
- **param** `buf` -- データを書き込むバッファ
- **raise** `EOFError` -- 入力が終端に達した場合に発生します
- **raise** `OpenSSL::SSL::SSLError` -- 読み込みに失敗した場合に発生します

### def syswrite(string) -> Integer

データをバッファを経由せずに暗号化通信路に書き込みます。

書き込んだバイト数を整数で返します。

基本的にはこのメソッドは使わず、[c:OpenSSL::Buffering] のメソッドを使ってデータを書き込むべきです。

[m:IO#syswrite] と同様です。

- **param** `string` -- 書き込むデータ文字列
- **raise** `OpenSSL::SSL::SSLError` -- 書き込みに失敗した場合に発生します

### def accept_nonblock(exception: true) -> self | :wait_readable | :wait_writable

ノンブロッキング方式で
TLS/SSL 通信をサーバモードとして開始し、クライアントとのハンドシェイクを実行します。

IO が読み込み待ち、もしくは書き込み待ちになった場合は例外を発生させ、ハンドシェイクを中断します。IO が読み込み/書き込み可能状態になってからこのメソッドをもう一度呼ぶとハンドシェイクを再開します。

`exception` に false を指定すると、読み込み待ち・書き込み待ちになった場合に例外を発生させる代わりに、それぞれシンボル `:wait_readable`・`:wait_writable` を返します。

- **param** `exception` -- false を指定すると、読み込み待ち・書き込み待ちの場合に例外ではなくシンボルを返します
- **raise** `OpenSSL::SSL::SSLError` -- ハンドシェイクに失敗した(VERIFY_PEER で証明書の検証に失敗した場合や、プロトコル合意に失敗したなど)
       場合に発生します
       (実際は [c:OpenSSL::SSL::SSLError] をこのモジュールで extend した例外オブジェクトが生成されます)
- **raise** `OpenSSL::SSL::SSLError` -- ソケットが読み込み/書き込み可能状態になるのを待つ必要がある場合に発生します。
       読み込み可能状態を待つ必要がある場合には [c:IO::WaitReadable] を、書き込み可能状態を待つ必要がある場合には [c:IO::WaitWritable] を、それぞれ extend した例外オブジェクトが生成されます。
- **SEE** [m:OpenSSL::SSL::SSLSocket#connect_nonblock],
     [m:OpenSSL::SSL::SSLSocket#accept]

### def connect_nonblock(exception: true) -> self | :wait_readable | :wait_writable

ノンブロッキング方式で
TLS/SSL 通信をクライアントモードとして開始し、サーバとのハンドシェイクを実行します。

IO が読み込み待ち、もしくは書き込み待ちになった場合は例外を発生させ、ハンドシェイクを中断します。IO が読み込み/書き込み可能状態になってからこのメソッドをもう一度呼ぶとハンドシェイクを再開します。

`exception` に false を指定すると、読み込み待ち・書き込み待ちになった場合に例外を発生させる代わりに、それぞれシンボル `:wait_readable`・`:wait_writable` を返します。

- **param** `exception` -- false を指定すると、読み込み待ち・書き込み待ちの場合に例外ではなくシンボルを返します
- **raise** `OpenSSL::SSL::SSLError` -- ハンドシェイクに失敗した(VERIFY_PEER で証明書の検証に失敗した場合や、プロトコル合意に失敗したなど)
       場合に発生します
- **raise** `OpenSSL::SSL::SSLError` -- ソケットが読み込み/書き込み可能状態になるのを待つ必要がある場合に発生します。
       読み込み可能状態を待つ必要がある場合には [c:IO::WaitReadable] を、書き込み可能状態を待つ必要がある場合には [c:IO::WaitWritable] を、それぞれ extend した例外オブジェクトが生成されます。
- **SEE** [m:OpenSSL::SSL::SSLSocket#accept_nonblock],
     [m:OpenSSL::SSL::SSLSocket#connect]

### def hostname -> String | nil

TLS の Server Name Indication 拡張で利用するサーバのホスト名を返します。

[m:OpenSSL::SSL::SSLSocket#hostname=] で設定した値がそのまま返されます。

設定していない場合は nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket#hostname=]

### def hostname=(hostname)

TLS の Server Name Indication(SNI) 拡張で利用するサーバのホスト名を設定します。

Server Name Indication については [RFC:3546] を参照してください。

このメソッドはハンドシェイク時にクライアント側がサーバ側にサーバのホスト名を伝えるために用います。そのため、クライアント側が [m:OpenSSL::SSL::SSLSocket#connect] を呼ぶ前にこのメソッドでホスト名を指定する必要があります。

hostname に nil を渡すと SNI 拡張を利用しません。

サーバ側については [m:OpenSSL::SSL::SSLContext#servername_cb=] を参照してください。

- **param** `hostname` -- ホスト名文字列
- **SEE** [m:OpenSSL::SSL::SSLSocket#hostname],
     [m:OpenSSL::SSL::SSLContext#servername_cb],
     [m:OpenSSL::SSL::SSLContext#servername_cb=]

### def session -> OpenSSL::SSL::Session

利用している SSL セッションを [c:OpenSSL::SSL::Session]
オブジェクトで返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket#session=],
     [m:OpenSSL::SSL::SSLSocket#session_reused?]

### def session=(sess)

ハンドシェイクで再利用する SSL セッションを設定します。

このメソッドはクライアント側でのみ有用です。
セッションを再利用する場合は、
[m:OpenSSL::SSL::SSLSocket#connect] を呼ぶ前にこのメソッドでセッションオブジェクト
([c:OpenSSL::SSL::Session] のインスタンス)
を設定します。

サーバ側の場合 [c:OpenSSL::SSL::SSLContext] がキャッシュの保持と管理を行います。

- **param** `sess` -- 設定するセッション
- **SEE** [m:OpenSSL::SSL::SSLSocket#session],
     [m:OpenSSL::SSL::SSLSocket#session_reused?]

### def session_reused? -> bool

利用している SSL セッションが再利用されたものである場合に真を返します。

- **SEE** [c:OpenSSL::SSL::Session],
     [m:OpenSSL::SSL::SSLSocket#session],
     [m:OpenSSL::SSL::SSLSocket#session=]

### def verify_result -> Integer

検証結果のエラーコードを整数値で返します。

エラーコードの整数値は [c:OpenSSL::X509] に定数が定義されています。
詳しくは [ref:c:OpenSSL::X509#verify_error] を見てください。
検証に成功した場合は [m:OpenSSL::X509::V_OK] を返します。

### def alpn_protocol -> String | nil
{: since="2.3.0"}

ハンドシェイクの結果、Application-Layer Protocol Negotiation(ALPN)で最終的に選択されたプロトコルを表す文字列を返します。

ALPN が使われなかった場合や、まだハンドシェイクが行われていない場合は nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#alpn_protocols=], [m:OpenSSL::SSL::SSLContext#alpn_select_cb=]

### def client_ca -> [OpenSSL::X509::Name] | nil
{: since="1.9.3"}

クライアント証明書を要求する際に提示される CA のリストを、[c:OpenSSL::X509::Name] の配列で返します。

[m:OpenSSL::SSL::SSLContext#client_ca=] とは異なり、[c:OpenSSL::X509::Certificate] の配列ではなく、各 CA のサブジェクトの識別名([c:OpenSSL::X509::Name])の配列を返すことに注意してください。

サーバモードでは [m:OpenSSL::SSL::SSLContext#client_ca=] で設定したリストを返します。クライアントモードでは、サーバから送られてきたクライアント CA のリストを返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#client_ca=]

#%since 3.4
### def close_read -> nil

`self` の読み込み側を閉じます。

OpenSSL には読み込み側だけを閉じる合理的な方法がないため、実際には何も行いません。ただし [c:IO] との互換性のために用意されています。

- **SEE** [m:IO#close_read], [m:OpenSSL::SSL::SSLSocket#close_write]

#%end

#%since 3.4
### def close_write -> nil

`self` の書き込み側を閉じます。

相手に 'close_notify' アラートを送信しますが、相手からの 'close_notify' の応答は待ちません。

動作は使われている OpenSSL のバージョンと TLS のプロトコルバージョンによって異なります。TLS 1.2 以前では、相手からの 'close_notify' を受信すると、`self` も 'close_notify' を返して即座に接続を閉じます。書き込みを待っているデータは破棄されます。そのため TLS 1.2 では、このメソッドの呼び出しによって接続全体が閉じられることになります。TLS 1.3 では、読み込み用に接続は開いたままになります。

- **SEE** [m:IO#close_write], [m:OpenSSL::SSL::SSLSocket#close_read]

#%end

#%since 3.2
### def export_keying_material(label, length, context = nil) -> String

[RFC:5705] に従って、共有されているセッション鍵の材料をエクスポートします。

TLS のマスターシークレットから `label`(と、指定した場合は `context`)を使って `length` バイトのデータを導出します。これは、TLS 接続の上位で追加の暗号鍵を安全に生成する場合などに使えます。

- **param** `label` -- 鍵導出に使うラベルを表す文字列
- **param** `length` -- 生成するデータのバイト数
- **param** `context` -- 鍵導出に使う追加のコンテキスト文字列
- **raise** `OpenSSL::SSL::SSLError` -- 鍵材料のエクスポートに失敗した場合に発生します

#%end

### def finished_message -> String

直近に送信した Finished メッセージを返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket#peer_finished_message]

### def npn_protocol -> String | nil
{: since="2.0.0"}

ハンドシェイクの結果、Next Protocol Negotiation(NPN)でクライアントが最終的に選択したプロトコルを表す文字列を返します。

NPN が使われなかった場合や、まだハンドシェイクが行われていない場合は nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#npn_protocols=], [m:OpenSSL::SSL::SSLContext#npn_select_cb=]

### def peer_finished_message -> String

直近に受信した Finished メッセージを返します。

- **SEE** [m:OpenSSL::SSL::SSLSocket#finished_message]

### def ssl_version -> String
{: since="2.0.0"}

コネクションで使われている SSL/TLS のバージョンを表す文字列を返します。

例えば "TLSv1.2" のような文字列を返します。

### def tmp_key -> OpenSSL::PKey::PKey | nil
{: since="2.4.0"}

Forward Secrecy(前方秘匿性)を持つ暗号スイートが使われた場合の、一時的な鍵を返します。

Forward Secrecy を持つ暗号スイートが使われなかった場合は nil を返します。

- **SEE** [m:OpenSSL::SSL::SSLContext#ecdh_curves=]

#%since 4.0
### def sigalg -> String | nil

TLS ハンドシェイクで自分側が署名に使った署名アルゴリズムの名前を返します。

`"rsa_pss_rsae_sha256"` のような、IANA に登録されている署名スキームの名前を返します。
自分側が署名していない場合(クライアント証明書を使わないクライアントなど)は nil を返します。

OpenSSL 3.5 以降が必要です。

- **SEE** [m:OpenSSL::SSL::SSLSocket#peer_sigalg], [m:OpenSSL::SSL::SSLContext#sigalgs=]

### def peer_sigalg -> String | nil

TLS ハンドシェイクで接続相手が署名に使った署名アルゴリズムの名前を返します。

`"rsa_pss_rsae_sha256"` のような、IANA に登録されている署名スキームの名前を返します。
接続相手が署名していない場合(クライアント証明書を使わないクライアントと接続したサーバなど)は nil を返します。

OpenSSL 3.5 以降が必要です。

- **SEE** [m:OpenSSL::SSL::SSLSocket#sigalg], [m:OpenSSL::SSL::SSLContext#sigalgs=]

### def group -> String | nil

現在の TLS セッションを確立する際の鍵共有に使われたグループの名前を返します。

例えば `"x25519"` のような文字列を返します。

OpenSSL 3.2 以降が必要です。

- **SEE** [m:OpenSSL::SSL::SSLContext#groups=]

#%end
