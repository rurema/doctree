---
library: openssl
since: "4.1"
---
# class OpenSSL::HPKE::Context::Receiver < OpenSSL::HPKE::Context

HPKE の受信側を表すクラスです。

[m:OpenSSL::HPKE::Context::Receiver#decap] で送信側がカプセル化した鍵を取り出してから、[m:OpenSSL::HPKE::Context::Receiver#open] でメッセージを復号します。

## Class Methods

### def OpenSSL::HPKE::Context::Receiver.new(suite) -> OpenSSL::HPKE::Context::Receiver

暗号スイート `suite` を使う受信側のコンテキストを生成します。

- **param** `suite` -- 暗号スイート([c:OpenSSL::HPKE::Suite] のインスタンス)
- **raise** `OpenSSL::HPKE::HPKEError` -- 生成に失敗した場合や、`suite` が [c:OpenSSL::HPKE::Suite] でない場合に発生します

## Instance Methods

### def decap(enc, priv, info) -> true

[m:OpenSSL::HPKE::Context::Sender#encap] が返した `enc` から、秘密鍵 `priv` を使って鍵を取り出します。

`info` が送信側と異なる場合でもこのメソッドは成功しますが、後の [m:OpenSSL::HPKE::Context::Receiver#open] が失敗します。

1 つのオブジェクトにつき 1 回だけ呼び出せます。

- **param** `enc` -- 送信側がカプセル化した鍵
- **param** `priv` -- 受信側の秘密鍵([c:OpenSSL::PKey::PKey] のインスタンス)
- **param** `info` -- 送信側が指定したものと同じ文字列
- **raise** `OpenSSL::HPKE::HPKEError` -- 鍵の取り出しに失敗した場合に発生します

### def open(aad, ciphertext) -> String

[m:OpenSSL::HPKE::Context::Sender#seal] で暗号化された `ciphertext` を復号して返します。

送信側が複数回暗号化した場合は、暗号化した順に復号する必要があります。

- **param** `aad` -- 送信側が指定したものと同じ追加の認証データ
- **param** `ciphertext` -- 復号するデータ
- **raise** `OpenSSL::HPKE::HPKEError` -- 復号に失敗した場合(`aad` や `info` が送信側と異なる場合、データが改ざんされた場合など)に発生します
