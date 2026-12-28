---
library: openssl
since: "4.1"
---
# class OpenSSL::HPKE::Context < Object

HPKE の送信側と受信側の状態を表すクラスの基底クラスです。

このクラスのインスタンスは直接生成せず、[c:OpenSSL::HPKE::Context::Sender] か [c:OpenSSL::HPKE::Context::Receiver] を使います。

## Instance Methods

### def export(length, label) -> String

共有している鍵から、`label` に対応する `length` バイトの秘密の値を導出して返します。

送信側は [m:OpenSSL::HPKE::Context::Sender#encap]、受信側は [m:OpenSSL::HPKE::Context::Receiver#decap] で鍵を共有した後に呼び出してください。
両者が同じ `length` と `label` を指定すると、同じ値が得られます。

```ruby title="例"
require 'openssl'
suite = OpenSSL::HPKE::Suite.new("x25519", "hkdf-sha256", "aes-128-gcm")
key = OpenSSL::HPKE.keygen(suite)
sender = OpenSSL::HPKE::Context::Sender.new(suite)
enc = sender.encap(key.raw_public_key, "info")
receiver = OpenSSL::HPKE::Context::Receiver.new(suite)
receiver.decap(enc, key, "info")
p sender.export(32, "label") == receiver.export(32, "label") # => true
```

- **param** `length` -- 導出する値のバイト数
- **param** `label` -- 導出する値を区別するための文字列
- **raise** `OpenSSL::HPKE::HPKEError` -- 導出に失敗した場合(鍵を共有する前に呼び出した場合など)に発生します
