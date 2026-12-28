---
library: openssl
since: "4.1"
---
# class OpenSSL::HPKE::Context::Sender < OpenSSL::HPKE::Context

HPKE の送信側を表すクラスです。

[m:OpenSSL::HPKE::Context::Sender#encap] で受信側の公開鍵に向けて鍵をカプセル化してから、[m:OpenSSL::HPKE::Context::Sender#seal] でメッセージを暗号化します。

## Class Methods

### def OpenSSL::HPKE::Context::Sender.new(suite) -> OpenSSL::HPKE::Context::Sender

暗号スイート `suite` を使う送信側のコンテキストを生成します。

- **param** `suite` -- 暗号スイート([c:OpenSSL::HPKE::Suite] のインスタンス)
- **raise** `OpenSSL::HPKE::HPKEError` -- 生成に失敗した場合や、`suite` が [c:OpenSSL::HPKE::Suite] でない場合に発生します

## Instance Methods

### def encap(pub, info) -> String

受信側の公開鍵 `pub` に向けて鍵をカプセル化し、カプセル化した鍵を返します。

返り値は受信側に渡して、[m:OpenSSL::HPKE::Context::Receiver#decap] に指定します。
`pub` には [c:OpenSSL::PKey::PKey] のオブジェクトではなく、公開鍵のバイト列を指定します。
X25519 や X448 の場合は [m:OpenSSL::PKey::PKey#raw_public_key]、P-256 などの楕円曲線の場合は鍵の `public_key.to_octet_string(:uncompressed)` で得られます。

1 つのオブジェクトにつき 1 回だけ呼び出せます。

- **param** `pub` -- 受信側の公開鍵のバイト列
- **param** `info` -- 鍵の用途を区別するための文字列。受信側も同じ値を指定する必要があります
- **raise** `OpenSSL::HPKE::HPKEError` -- カプセル化に失敗した場合に発生します

### def seal(aad, plaintext) -> String

`plaintext` を AEAD で暗号化して返します。

`aad` は暗号化されませんが、改ざんを検出する対象になります。
[m:OpenSSL::HPKE::Context::Receiver#open] では同じ `aad` を指定する必要があります。
繰り返し呼び出すことができ、受信側は暗号化した順に復号します。

- **param** `aad` -- 追加の認証データ
- **param** `plaintext` -- 暗号化する文字列
- **raise** `OpenSSL::HPKE::HPKEError` -- 暗号化に失敗した場合([m:OpenSSL::HPKE::Context::Sender#encap] より前に呼び出した場合など)に発生します
