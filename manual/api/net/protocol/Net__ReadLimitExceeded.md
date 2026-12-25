---
library: net/protocol
since: "4.1"
---
# class Net::ReadLimitExceeded < Net::ProtocolError

データを読み出すときに、区切りが見つかるまでのサイズが上限を超えた場合に発生する例外です。

[lib:net/http] はレスポンスのステータス行やヘッダなどを 1 行ずつ読み込むときに 1 MiB の上限を設定しています。超えた場合は、この例外を原因 ([m:Exception#cause]) とする [c:Net::HTTPBadResponse] が発生します。
