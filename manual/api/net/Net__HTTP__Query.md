---
library: net/http
since: "4.1"
---
# class Net::HTTP::Query < Net::HTTPRequest

HTTP の QUERY リクエストを表すクラスです。

QUERY は [rfc:10008] で定義された、安全 (safe) かつ冪等 (idempotent) で、リクエストボディを持つメソッドです。

- **SEE** [m:Net::HTTP#query], [m:Net::HTTP#request_query]
