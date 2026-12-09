---
library: prism
since: "3.4"
---
# class Prism::ParseLexResult < Prism::Result

[m:Prism?.parse_lex] や [m:Prism?.parse_lex_file] の戻り値のクラスです。
構文解析と字句解析の両方の結果と、付随情報(コメント・エラー・警告など。[c:Prism::Result] を参照)を保持します。

Ruby 3.3 の prism にはこのクラスはなく、[c:Prism::ParseResult] が使われていました(`value` の形式は同じです)。

- **SEE** [m:Prism?.parse_lex], [m:Prism?.parse_lex_file], [c:Prism::Result]

## Instance Methods

### def value -> Array

`[構文木, トークンの配列]` という 2 要素配列を返します。構文木は
`Prism::ProgramNode`、トークンの配列は [c:Prism::LexResult] の
#%since 4.1
`value` と同じ [c:Prism::Token] の配列です。
#%else
`value` と同じ「[c:Prism::Token] と字句解析器の状態の整数のペア」の配列です。
#%end

```ruby title="例"
require "prism"

ast, tokens = Prism.parse_lex("1 + 2").value
p ast.class      # => Prism::ProgramNode
#%since 4.1
p tokens.map(&:type)
#%else
p tokens.map { |token, _state| token.type }
#%end
# => [:INTEGER, :PLUS, :INTEGER, :EOF]
```

#%since 3.4
### def deconstruct_keys(keys) -> Hash

パターンマッチのハッシュパターン(`case result; in {value:}`)で使われます。[m:Prism::Result#comments] などの付随情報と `value` をキーに持つハッシュを返します。

- **param** `keys` -- 取り出したいキーの配列を指定します。すべて取り出す場合は nil を指定します。

```ruby title="例"
require "prism"

result = Prism.parse_lex("1 + 2")
case result
in {value:}
  ast, tokens = value
  p [ast.class, tokens.size]
end
# => [Prism::ProgramNode, 4]
```

#%end

