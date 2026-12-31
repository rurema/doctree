---
library: _builtin
since: "3.0"
---
# class Ractor::Error < RuntimeError

[c:Ractor] に関する例外の基底クラスです。

[c:Ractor::IsolationError]、[c:Ractor::MovedError]、[c:Ractor::RemoteError]、
[c:Ractor::UnsafeError] はいずれもこのクラスのサブクラスです。

- **SEE** [c:Ractor]

#%since 4.1
## Public Instance Methods

### def detailed_message(highlight: false, **opt) -> String

[m:Exception#detailed_message] の返り値の末尾に、shareable にできないオブジェクトまでの参照の連鎖を追加した文字列を返します。

参照の連鎖は、[m:Ractor.make_shareable]、[m:Ractor.shareable_proc]、[m:Ractor.new] などが、参照をたどった先のオブジェクトが原因で失敗したときに、例外([c:Ractor::Error] や [c:Ractor::IsolationError])に記録されます。
`from Array element at index 1` のような行が 1 段につき 1 行、原因のオブジェクトに近いものから順に並びます。
連鎖が長い場合は、途中が `... 18 levels...` のような行に省略されます。

参照の連鎖がない例外では、[m:Exception#detailed_message] と同じ文字列を返します。
原因のオブジェクトを直接指定した場合や、`raise` で発生させた場合などがこれにあたります。

参照の連鎖は [m:Exception#message] には含まれません。
捕捉されなかった例外の報告や [m:Exception#full_message] には含まれます。

- **param** `highlight` -- エスケープシーケンスによる文字装飾をつけるかどうかを指定します。装飾は参照の連鎖の部分には付きません。

- **param** `opt` -- [m:Exception#detailed_message] にそのまま渡すキーワード引数です。

```ruby title="例"
begin
  Ractor.make_shareable({inputs: [1, STDIN]})
rescue Ractor::Error => e
  p e.message # => "can not make shareable object for #<IO:<STDIN>>"
  puts e.detailed_message
  # => can not make shareable object for #<IO:<STDIN>> (Ractor::Error)
  #      from Array element at index 1
  #      from Hash value at key :inputs
  p e.detailed_message(highlight: true)
  # => "\e[1mcan not make shareable object for #<IO:<STDIN>> (\e[1;4mRactor::Error\e[m\e[1m)\e[m\n  from Array element at index 1\n  from Hash value at key :inputs"
end
```

```ruby title="例 Proc の self が原因の場合"
begin
  Ractor.make_shareable([1, [2, proc {}]])
rescue Ractor::IsolationError => e
  puts e.detailed_message.lines.drop(1)
  # =>   from block's self (an instance of Object)
  #      from Array element at index 1
  #      from Array element at index 1
end
```

```ruby title="例 参照の連鎖がない場合"
begin
  Ractor.make_shareable(STDIN)
rescue Ractor::Error => e
  p e.detailed_message # => "can not make shareable object for #<IO:<STDIN>> (Ractor::Error)"
end
```

#%end
