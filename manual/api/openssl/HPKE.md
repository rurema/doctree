---
library: openssl
since: "4.1"
---
# module OpenSSL::HPKE

[RFC:9180] で定義されている HPKE(Hybrid Public Key Encryption)を扱うモジュールです。

HPKE は、鍵カプセル化メカニズム(KEM)、鍵導出関数(KDF)、認証付き暗号(AEAD)を組み合わせて、公開鍵の持ち主に宛ててメッセージを暗号化する方式です。
この 3 つの組み合わせは [c:OpenSSL::HPKE::Suite] で表します。

送信側は [c:OpenSSL::HPKE::Context::Sender] で受信側の公開鍵に向けて鍵をカプセル化し、AEAD でメッセージを暗号化します。
受信側は [c:OpenSSL::HPKE::Context::Receiver] で自分の秘密鍵を使ってその鍵を取り出し、メッセージを復号します。

HPKE のモードのうち、base モードのみに対応しています。

  - [c:OpenSSL::HPKE::Suite]
  - [c:OpenSSL::HPKE::Context]
  - [c:OpenSSL::HPKE::Context::Sender]
  - [c:OpenSSL::HPKE::Context::Receiver]
  - [c:OpenSSL::HPKE::HPKEError]

OpenSSL 3.2 以降でビルドした場合にのみ定義されます。

```ruby title="例"
require 'openssl'
suite = OpenSSL::HPKE::Suite.new("x25519", "hkdf-sha256", "aes-128-gcm")

# 受信側: 鍵ペアを生成して公開鍵を送信側に渡す
key = OpenSSL::HPKE.keygen(suite)

# 送信側
sender = OpenSSL::HPKE::Context::Sender.new(suite)
enc = sender.encap(key.raw_public_key, "info")
ciphertext = sender.seal("aad", "Hello, World!")
p enc.bytesize        # => 32
p ciphertext.bytesize # => 29

# 受信側: enc と ciphertext を受け取る
receiver = OpenSSL::HPKE::Context::Receiver.new(suite)
receiver.decap(enc, key, "info")
p receiver.open("aad", ciphertext) # => "Hello, World!"
```

## Module Functions

### module_function def keygen(suite) -> OpenSSL::PKey::PKey

`suite` の KEM に対応する鍵ペアを生成して返します。

- **param** `suite` -- 暗号スイート([c:OpenSSL::HPKE::Suite] のインスタンス)
- **raise** `OpenSSL::HPKE::HPKEError` -- 鍵の生成に失敗した場合や、`suite` が [c:OpenSSL::HPKE::Suite] でない場合に発生します

# class OpenSSL::HPKE::HPKEError < OpenSSL::OpenSSLError

HPKE の操作に失敗した場合に発生する例外です。
