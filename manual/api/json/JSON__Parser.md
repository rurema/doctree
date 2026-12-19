---
library: json
alias:
  - JSON::Ext::Parser
---
# class JSON::Parser < Object

## Singleton Methods

### def JSON::Parser.new(source, options => {}) -> JSON::Parser

パーサを初期化します。

第二引数のハッシュには以下のキーを指定できます。

- **`:max_nesting`**:
  データ構造のネストの深さの最大値を指定します。デフォルトは 100 です。
  チェックを無効にするにはゼロまたは偽を指定してください。
#%since 4.1
  負の数を指定すると [c:ArgumentError] が発生します。
#%end
- **`:allow_nan`**:
  真を指定すると [rfc:4627] を無視して NaN, Infinity, -Infinity をパースエラーにしません。
  デフォルトは偽です。
#%until 4.1
- **`:create_additions`**:
  偽を指定するとマッチするクラスや ID があっても付加情報を生成しません。デフォルトは偽です。
#%version 4.0...4.1
  Ruby 4.0 では真を指定しても付加情報を生成しません。
#%end
#%end
- **`:object_class`**:
  JSON のオブジェクトを変換するクラスを指定します。デフォルトは [c:Hash] です。
- **`:array_class`**:
  JSON の配列を変換するクラスを指定します。デフォルトは [c:Array] です。

このほかに [m:JSON?.parse] と同じオプションを指定できます。

- **param** `source` -- パーサの元となる文字列を指定します。

- **param** `options` -- オプションを指定するためのハッシュです。

#%since 4.1
- **raise** `ArgumentError` -- 未知のキーワードを指定した場合に発生します。

#%end

```ruby title="例"
require 'json'

parser = JSON::Parser.new(DATA.read)
print parser.source

# => {
# =>   "Tanaka": {
# =>     "name":"tanaka",
# =>     "age":20
# =>   },
# =>   "Suzuki": {
# =>     "name":"suzuki",
# =>     "age":25
# =>   }
# => }

__END__
{
  "Tanaka": {
    "name":"tanaka",
    "age":20
  },
  "Suzuki": {
    "name":"suzuki",
    "age":25
  }
}
```

```ruby title="例 object_class を指定する"
require 'json'

class Person
  attr_accessor :name, :age

  def []=(key, value)
    instance_variable_set("@#{key}", value)
  end
end

parser = JSON::Parser.new(DATA.read, object_class: Person)
person = parser.parse
person.class # => Person
person.name  # => "tanaka"
person.age   # => 20

__END__
{
  "name":"tanaka",
  "age":20
}
```

#%since 3.4
### def JSON::Parser.parse(source, options) -> object

`JSON::Parser.new(source, options).parse` と同様に、`source` をパースして
その結果を返します。[m:JSON::Parser.new] でインスタンスを作らずに直接パースできる分、
高速です。

- **param** `source` -- パースする文字列を指定します。
- **param** `options` -- オプションを指定するためのハッシュです。nil も指定できます。
           指定可能なオプションは [m:JSON::Parser.new] と同様です。

```ruby title="例"
require "json"

p JSON::Parser.parse(%q({"a":1}), {})                    # => {"a" => 1}
p JSON::Parser.parse(%q({"a":1}), symbolize_names: true) # => {a: 1}
```

- **SEE** [m:JSON::Parser.new]

#%end

## Public Instance Methods

### def parse -> object

現在のソースをパースして結果を Ruby のオブジェクトとして返します。

```ruby title="例"
require 'json'

class Person
  attr_accessor :name, :age

  def []=(key, value)
    instance_variable_set("@#{key}", value)
  end
end

parser = JSON::Parser.new(DATA.read, object_class: Person)
person = parser.parse
person.class # => Person
person.name  # => "tanaka"
person.age   # => 20

__END__
{
  "name":"tanaka",
  "age":20
}
```

- **SEE** [m:JSON::Parser#source]

### def source -> String

現在のソースのコピーを返します。

```ruby title="例"
require 'json'

parser = JSON::Parser.new(DATA.read)
print parser.source

# => {
# =>   "Tanaka": {
# =>     "name":"tanaka",
# =>     "age":20
# =>   },
# =>   "Suzuki": {
# =>     "name":"suzuki",
# =>     "age":25
# =>   }
# => }

__END__
{
  "Tanaka": {
    "name":"tanaka",
    "age":20
  },
  "Suzuki": {
    "name":"suzuki",
    "age":25
  }
}
```
