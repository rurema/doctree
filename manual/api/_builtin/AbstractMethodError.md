---
library: _builtin
since: "4.1"
---
# class AbstractMethodError < ScriptError

実装されていない抽象メソッドが呼び出されたことを表す例外クラスです。

サブクラスで定義することを想定したメソッドをスーパークラスに用意しておき、サブクラスが定義し忘れた場合に `raise` するために使います。
Ruby 本体がこの例外を自動的に発生させることはありません。

[c:NotImplementedError] は、現在のプラットフォームで実装されていない機能が呼び出されたことを表す別の例外クラスです。

[c:StandardError] のサブクラスではないため、例外クラスを指定しない `rescue` 節では捕捉されません。

```ruby title="例"
class Shape
  def area
    raise AbstractMethodError, "#{self.class}#area is not implemented"
  end
end

class Square < Shape
  def initialize(side)
    @side = side
  end

  def area
    @side * @side
  end
end

class Circle < Shape
end

p Square.new(2).area # => 4
Circle.new.area      # ~> AbstractMethodError: Circle#area is not implemented
```
