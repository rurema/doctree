---
library: _builtin
since: "4.1"
---
# module Ruby::Prism

インタプリタに組み込まれた prism パーサを提供するモジュールです。
Ruby 4.1 で導入されました。[bug:22379]

実行中のプログラムを解析したパーサそのものを使って、Ruby プログラムを解析できます。
[lib:prism] の `Prism` モジュールとは独立していて、API は同じ構成です。
たとえば `Ruby::Prism.parse` は [m:Prism?.parse] に対応します。
このページには各メソッドのエントリを置いていません。メソッドの詳細は [lib:prism] のエントリを参照してください。

構文木のノードは `Ruby::Prism::Node` のサブクラスです。ノードに共通の API は [c:Prism::Node] と同じです。

このモジュールは、最初に参照したときに自動的に読み込まれます。`require "ruby/prism"` で明示的に読み込むこともできます。
ただし、`--parser=parse.y` を指定して起動した場合は自動的には読み込まれず、`Ruby::Prism` を参照すると [c:NameError] が発生します。この場合も `require "ruby/prism"` で読み込めば使えます。

`Ruby::Prism::VERSION` で、組み込まれている prism のバージョンが分かります。

API は Ruby の minor バージョン間で変わる可能性があります。実行中のインタプリタのパーサが必要な場合以外は、[lib:prism] を使ってください。

[m:Method#syntax_tree]・[m:UnboundMethod#syntax_tree]・[m:Proc#syntax_tree]・[m:Thread::Backtrace::Location#syntax_tree]・[m:RubyVM::InstructionSequence#syntax_tree] は、このモジュールのノードを返します。
`require "prism"` した prism gem の `Prism` とは別のモジュールで、ノードのクラスも別です。

そのため、`is_a?` やクラスを指定したパターンマッチ(`in Prism::DefNode` など)、`Prism::Pattern` のようにノードのクラスで判定するコードは、もう一方のモジュールのノードには一致しません。
[m:Prism::Node#type] が返すシンボルによる判定と、`Prism::Visitor` のサブクラスによる走査([m:Prism::Node#accept])は、どちらのモジュールのノードにも使えます。

`Ruby::Prism::AST_VERSION` と `Prism::AST_VERSION` は、構文木の構造の版を表す整数です。
両者が等しければ、同じソースとオプションから同じ構造の構文木が得られ、[m:Prism::Node#node_id] も一致します。

#%until 4.2
Ruby 4.1.0 に組み込まれている `Ruby::Prism.find` は、Ruby 4.1.0 に付属する prism 2.3.0 の [m:Prism?.find] と次の点で動作が異なります。

- 読み込んだ後にソースファイルが書き換えられていても nil を返さず、書き換え後のソースの無関係なノードを返すことがあります。
- `--parser=parse.y` でコンパイルされたメソッドや手続きオブジェクト、バックトレースの位置に対しては nil を返します。

#%end

```ruby title="例"
result = Ruby::Prism.parse("def m = 1")
p result.class                          # => Ruby::Prism::ParseResult
p result.value.class                    # => Ruby::Prism::ProgramNode
node = result.value.statements.body.first
p node.class                            # => Ruby::Prism::DefNode
p node.slice                            # => "def m = 1"

def m; end
p method(:m).syntax_tree.class          # => Ruby::Prism::DefNode

require "prism"
p Prism.equal?(Ruby::Prism)             # => false
p -> { 42 }.syntax_tree.is_a?(Prism::LambdaNode)       # => false
p -> { 42 }.syntax_tree.is_a?(Ruby::Prism::LambdaNode) # => true
p -> { 42 }.syntax_tree.type                           # => :lambda_node
p Prism.parse("-> { 42 }").value.statements.body.first.type # => :lambda_node
```
