---
library: openssl
---
# class OpenSSL::Digest < Digest::Class

ハッシュ関数のためのインターフェースを提供するクラスです。

このインターフェースには2通りの利用法が存在します。
一方は文字列から直接ハッシュを計算する ([m:OpenSSL::Digest.digest],
[m:Digest::Base.hexdigest]) 方法です。短い文字列のダイジェストを取るときにはこちらを使えばよいでしょう。

もう一つはダイジェストオブジェクトを作成して、文字列を順次
[m:OpenSSL::Digest#update] で渡すことでダイジェストを計算します。大きなファイルのハッシュ値を計算する場合などに利用します。

```ruby title="例"
require 'openssl'
digest = OpenSSL::Digest.new("sha256")

File.open(filename){|f|
  while data = f.read(1024)
    digest.update(data)
  end
}
puts digest.hexdigest
```

[lib:digest] も参照してください。

## Class Method
### def OpenSSL::Digest.new(name, data=nil) -> OpenSSL::Digest

ダイジェストオブジェクトを生成します。

name でハッシュ関数の種類を選びます。

data に文字列を渡すと、その文字列でオブジェクトの内部状態を更新します。

- **param** `name` -- ハッシュ関数の種類を文字列("md5", "sha256" など)で指定
- **param** `data` -- 入力文字列
- **raise** `RuntimeError` -- サポートされていないアルゴリズムを指定した場合に発生します

### def OpenSSL::Digest.digest(name, data) -> String

data のダイジェストを計算します。

name でハッシュ関数を指定します。

- **param** `name` -- ハッシュ関数の種類を文字列("md5", "sha256" など)で指定
- **param** `data` -- ダイジェストを計算する文字列

#%since 3.4
### def OpenSSL::Digest.digests -> [String]

現在利用可能なすべてのダイジェストアルゴリズムの名前を配列で返します。

#%end

## Instance Method
### def reset -> self

ダイジェストオブジェクトの内部状態をリセットします。

### def update(data) -> self
### def <<(data) -> self

data でダイジェストオブジェクトの内部状態を更新します。

- **param** `data` -- 入力文字列

### def digest_length -> Integer

ハッシュ値の長さ(バイト数)を返します。

### def block_length -> Integer

ハッシュ関数のブロックサイズを返します。

### def name -> String

ハッシュ関数の名前を返します。

#%since 4.1
### def squeeze(length) -> String

SHAKE128 や SHAKE256 などの拡張可能出力関数(XOF)の出力を `length` バイト返します。

繰り返し呼び出すと、前回の続きの出力が得られます。

このメソッドはオブジェクトの内部状態を変更します。呼び出した後は [m:OpenSSL::Digest#update] や `<<` でデータを追加しないでください。例外が発生しない場合でも、以降の出力は正しい値になりません。
状態を変えずに出力を得たい場合は、[m:Object#dup] でコピーしたオブジェクトに対して呼び出してください。[m:OpenSSL::Digest#reset] すると最初からやり直せます。

OpenSSL 3.3 以降が必要です。

```ruby title="例"
require 'openssl'
digest = OpenSSL::Digest.new("SHAKE128")
digest << "abc"
p digest.squeeze(8).unpack1("H*") # => "5881092dd818bf5c"
p digest.squeeze(8).unpack1("H*") # => "f8a3ddb793fbcba7"
```

- **param** `length` -- 出力するバイト数
- **raise** `ArgumentError` -- `length` が負の場合に発生します
- **raise** `OpenSSL::Digest::DigestError` -- XOF でないハッシュ関数に対して呼び出した場合などに発生します
- **raise** `NotImplementedError` -- OpenSSL が対応していない場合に発生します

#%end

# class OpenSSL::Digest::DSS < OpenSSL::Digest

ハッシュ関数 DSS を表すクラス

## Class Method
### def OpenSSL::Digest::DSS.new(data=nil) -> OpenSSL::Digest::DSS

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::DSS.digest(data) -> String

data のダイジェストを DSS で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::DSS.hexdigest(data) -> String

data のダイジェストを DSS で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::DSS1 < OpenSSL::Digest

ハッシュ関数 DSS1 を表すクラス

## Class Method
### def OpenSSL::Digest::DSS1.new(data=nil) -> OpenSSL::Digest::DSS1

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::DSS1.digest(data) -> String

data のダイジェストを DSS1 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::DSS1.hexdigest(data) -> String

data のダイジェストを DSS1 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::MD2 < OpenSSL::Digest

ハッシュ関数 MD2 を表すクラス

## Class Method
### def OpenSSL::Digest::MD2.new(data=nil) -> OpenSSL::Digest::MD2

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::MD2.digest(data) -> String

data のダイジェストを MD2 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::MD2.hexdigest(data) -> String

data のダイジェストを MD2 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::MD4 < OpenSSL::Digest

ハッシュ関数 MD4 を表すクラス

## Class Method
### def OpenSSL::Digest::MD4.new(data=nil) -> OpenSSL::Digest::MD4

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::MD4.digest(data) -> String

data のダイジェストを MD4 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::MD4.hexdigest(data) -> String

data のダイジェストを MD4 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::MD5 < OpenSSL::Digest

ハッシュ関数 MD5 を表すクラス

## Class Method
### def OpenSSL::Digest::MD5.new(data=nil) -> OpenSSL::Digest::MD5

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::MD5.digest(data) -> String

data のダイジェストを MD5 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::MD5.hexdigest(data) -> String

data のダイジェストを MD5 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::MDC2 < OpenSSL::Digest

ハッシュ関数 MDC2 を表すクラス

## Class Method
### def OpenSSL::Digest::MDC2.new(data=nil) -> OpenSSL::Digest::MDC2

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::MDC2.digest(data) -> String

data のダイジェストを MDC2 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::MDC2.hexdigest(data) -> String

data のダイジェストを MDC2 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::RIPEMD160 < OpenSSL::Digest

ハッシュ関数 RIPEMD160 を表すクラス

## Class Method
### def OpenSSL::Digest::RIPEMD160.new(data=nil) -> OpenSSL::Digest::RIPEMD160

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::RIPEMD160.digest(data) -> String

data のダイジェストを RIPEMD160 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::RIPEMD160.hexdigest(data) -> String

data のダイジェストを RIPEMD160 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA < OpenSSL::Digest

ハッシュ関数 SHA を表すクラス

## Class Method
### def OpenSSL::Digest::SHA.new(data=nil) -> OpenSSL::Digest::SHA

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA.digest(data) -> String

data のダイジェストを SHA で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA.hexdigest(data) -> String

data のダイジェストを SHA で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA1 < OpenSSL::Digest

ハッシュ関数 SHA1 を表すクラス

## Class Method
### def OpenSSL::Digest::SHA1.new(data=nil) -> OpenSSL::Digest::SHA1

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA1.digest(data) -> String

data のダイジェストを SHA1 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA1.hexdigest(data) -> String

data のダイジェストを SHA1 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA224 < OpenSSL::Digest

ハッシュ関数 SHA224 を表すクラス

## Class Method
### def OpenSSL::Digest::SHA224.new(data=nil) -> OpenSSL::Digest::SHA224

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA224.digest(data) -> String

data のダイジェストを SHA224 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA224.hexdigest(data) -> String

data のダイジェストを SHA224 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA256 < OpenSSL::Digest

ハッシュ関数 SHA256 を表すクラス

## Class Method
### def OpenSSL::Digest::SHA256.new(data=nil) -> OpenSSL::Digest::SHA256

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA256.digest(data) -> String

data のダイジェストを SHA256 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA256.hexdigest(data) -> String

data のダイジェストを SHA256 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA384 < OpenSSL::Digest

ハッシュ関数 SHA384 を表すクラス

## Class Method
### def OpenSSL::Digest::SHA384.new(data=nil) -> OpenSSL::Digest::SHA384

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA384.digest(data) -> String

data のダイジェストを SHA384 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA384.hexdigest(data) -> String

data のダイジェストを SHA384 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::SHA512 < OpenSSL::Digest

ハッシュ関数 SHA512 を表すクラス

## Class Method
### def OpenSSL::Digest::SHA512.new(data=nil) -> OpenSSL::Digest::SHA512

新しいダイジェストオブジェクトを生成します。

data に文字列を渡すとその内容で内部状態を更新します。

- **param** `data` -- 入力文字列

### def OpenSSL::Digest::SHA512.digest(data) -> String

data のダイジェストを SHA512 で計算します。

- **param** `data` -- ダイジェストを計算する文字列

### def OpenSSL::Digest::SHA512.hexdigest(data) -> String

data のダイジェストを SHA512 で計算し、16進文字列で返します。

- **param** `data` -- ダイジェストを計算する文字列

# class OpenSSL::Digest::DigestError < OpenSSL::OpenSSLError

OpenSSL のハッシュ関数関連のエラーが起きたときに発生する例外のクラスです。
