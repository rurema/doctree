---
library: _builtin
---
# class ScriptError < Exception

スクリプトのエラーを表す例外クラスです。

以下の例外クラスのスーパークラスです。

#%# list child classes automatically
#%since 4.1
  - [c:AbstractMethodError]
#%end
  - [c:LoadError]
  - [c:NotImplementedError]
  - [c:SyntaxError]

これらの例外が発生したときは Ruby スクリプト自体にバグがある可能性が高いと考えられます。
