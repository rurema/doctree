---
library: prism
since: "3.4"
---
# class Prism::LexResult < Prism::Result

[m:Prism?.lex] や [m:Prism?.lex_file] の戻り値のクラスです。
字句解析の結果と、付随情報(コメント・エラー・警告など。
[c:Prism::Result] を参照)を保持します。

Ruby 3.3 の prism にはこのクラスはなく、[c:Prism::ParseResult] が使われていました(`value` の形式は同じです)。

- **SEE** [m:Prism?.lex], [m:Prism?.lex_file], [c:Prism::Result]

## Instance Methods

### def value -> Array

#%since 4.1
字句解析の結果を、[c:Prism::Token] のインスタンスの配列で返します。

以前の形式との互換性のため、直前からの字句解析器の状態を表す整数は [`Token#[]`](m:Prism::Token#[]) に 1 を指定して得られます。
#%else
字句解析の結果を、`[トークン, 直前からの字句解析器の状態を表す整数]`
という 2 要素配列の配列で返します。トークンは [c:Prism::Token] のインスタンスです。

トークンだけの配列が欲しい場合は `value.map(&:first)` のようにします。
#%end

```ruby title="例"
require "prism"

result = Prism.lex("1 + 2")
#%since 4.1
p result.value.map(&:type)
#%else
p result.value.map { |token, _state| token.type }
#%end
# => [:INTEGER, :PLUS, :INTEGER, :EOF]
```

#%since 3.4
### def deconstruct_keys(keys) -> Hash

パターンマッチのハッシュパターン(`case result; in {value:}`)で使われます。[m:Prism::Result#comments] などの付随情報と `value` をキーに持つハッシュを返します。

- **param** `keys` -- 取り出したいキーの配列を指定します。すべて取り出す場合は nil を指定します。

```ruby title="例"
require "prism"

result = Prism.lex("1 + 2")
case result
in {value:}
  p value.size
end
# => 4
```

#%end

