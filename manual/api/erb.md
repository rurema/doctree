---
type: library
category: Text
---
eRuby スクリプトを扱うためのライブラリです。

# class ERB < Object

eRuby スクリプトを処理するクラス。

従来 ERbLight と呼ばれていたもので、標準出力への印字が文字列の挿入とならない点が eruby と異なります。

- <https://magazine.rubyist.net/articles/0017/0017-BundledLibraries.html>

### 使い方

ERB クラスを使うためには require 'erb' する必要があります。

```ruby title="例"
require 'erb'

ERB.new($<.read).run
```

### trim_mode

trim_mode は整形の挙動を変更するオプションです。次の振舞いを指定できます。
  - 改行の扱い
  - %ではじまる行の扱い (ERB 2.0 から追加されました)

trim_mode に指定できる値は次の通りです。

  - ERb-1.4.x 互換の指定方法
    - nil, 0: そのまま変換
    - 1: 行末が%>のとき改行を出力しない
    - 2: 行頭が<%で行末が%>のとき改行を出力しない

  - 2.0 からの指定方法
    - nil, "": そのまま変換
    - ">": 1と同じ
    -  "<>": 2と同じ
    - "-": 行末が-%>のとき改行を出力しない。また、行頭が<%-のとき行頭の空白文字を削除する
    - "%": %ではじまる行を<%..%>とみなして変換する。この行の改行は出力しない
    - "%>", ">%": 1と"%"の両方を行なう
    - "%<>", "<>%": 2と"%"の両方を行なう
    - "%-": "-"と"%"の両方を行なう

```text title="実行例"
# スクリプト
<% 3.times do |n| %>
% n = 0
* <%= n%>
<% end %>
  
# trim_mode = nil, '', 0
  
% n = 0
* 0
  
% n = 0
* 1
  
% n = 0
* 2
  
# trim_mode = 1, '>'
% n = 0
* 0% n = 0
* 1% n = 0
* 2
  
# trim_mode = 2, '<>'
% n = 0
* 0
% n = 0
* 1
% n = 0
* 2
  
# trim_mode = '%'
  
* 0
  
* 0
  
* 0
  
# trim_mode = '%>', '>%'
* 0* 0* 0
  
# trim_mode = '%<>', '<>%'
* 0
* 0
* 0
  
# スクリプト
<% 3.times do |n| -%>
% n = 0
  <%- m = 0 %>*
* <%= n%>
<% end -%>
  
# trim_mode = '%-'
*
* 0
*
* 0
*
* 0
  
# スクリプト
<% 3.times do |n| %>
% n = 0
  <%- m = 0 %>*
* <%= n%>
<% end %>
  
# trim_mode = '%'
  
  *
* 0
  
  *
* 0
  
  *
* 0
```

### エンコーディング

ERB は入力した文字列と同じエンコーディングの文字列を返すのがデフォルトの動作ですが、以下のようにマジックコメントを指定すると、ERB によって生成される文字列のエンコーディングを指定できます。

```ruby
# encoding: UTF-8
require 'erb'
  
template = ERB.new <<EOF
<%# encoding: Big5 %>
  __ENCODING__ is <%= __ENCODING__ %>.
EOF
puts template.result # => __ENCODING__ is Big5
```

## Class Methods

#%since 4.0
### def ERB.new(str, trim_mode: nil, eoutvar: '_erbout') -> ERB
#%else
### def ERB.new(str, safe_level=NOT_GIVEN, trim_mode=NOT_GIVEN, eoutvar=NOT_GIVEN, trim_mode: nil, eoutvar: '_erbout') -> ERB
#%end
eRubyスクリプト から ERB オブジェクトを生成して返します。

- **param** `str` -- eRubyスクリプトを表す文字列
#%until 4.0
- **param** `safe_level` -- eRubyスクリプトが実行されるときのセーフレベル
#%end
- **param** `trim_mode` -- 整形の挙動を変更するオプション

- **param** `eoutvar` -- eRubyスクリプトの中で出力をためていく変数の名前を表す文字列。eRuby スクリプトの中でさらに ERB を使うときに変更します。通常は指定する必要はありません。

#%until 4.0
Ruby 2.6 から位置引数での safe_level, trim_mode, eoutvar の指定は非推奨です。
Ruby 4.0 で削除されました。
trim_mode と eoutvar の指定はキーワード引数に移行してください。
#%end

```ruby title="例"
require "erb"

# build data class
class Listings
  PRODUCT = { :name => "Chicken Fried Steak",
              :desc => "A well messages pattie, breaded and fried.",
              :cost => 9.95 }

  attr_reader :product, :price

  def initialize( product = "", price = "" )
    @product = product
    @price = price
  end

  def build
    b = binding
    # create and run templates, filling member data variables
    ERB.new(<<~'END_PRODUCT', eoutvar: "@product").result b
      <%= PRODUCT[:name] %>
      <%= PRODUCT[:desc] %>
    END_PRODUCT
    ERB.new(<<~'END_PRICE', eoutvar: "@price").result b
      <%= PRODUCT[:name] %> -- <%= PRODUCT[:cost] %>
      <%= PRODUCT[:desc] %>
    END_PRICE
  end
end

# setup template data
listings = Listings.new
listings.build

puts listings.product + "\n" + listings.price

# Chicken Fried Steak
# A well messages pattie, breaded and fried.
# 
# Chicken Fried Steak -- 9.95
# A well messages pattie, breaded and fried.
```

### def ERB.version -> String

erb.rbのリビジョン情報を返します。

## Instance Methods

### def run(b=TOPLEVEL_BINDING) -> nil

ERB を b の binding で実行し、結果を標準出力へ印字します。

- **param** `b` -- eRubyスクリプトが実行されるときのbinding

```ruby title="例"
require 'erb'
erb = ERB.new("test <%= test1 %>\ntest <%= test2 %>\n")
test1 = "foo"
test2 = "bar"
erb.run
# test foo
# test bar
```

### def result(b=TOPLEVEL_BINDING) -> String

ERB を b の binding で実行し、結果の文字列を返します。

- **param** `b` -- eRubyスクリプトが実行されるときのbinding

```ruby title="例"
require 'erb'
erb = ERB.new("test <%= test1 %>\ntest <%= test2 %>\n")
test1 = "foo"
test2 = "bar"
puts erb.result
# test foo
# test bar
```

- **SEE** [m:ERB#result_with_hash]

### def result_with_hash(hash) -> String

ERB をハッシュオブジェクトで指定されたローカル変数を持つ新しいトップレベルバインディングで実行し、結果の文字列を返します。

- **param** `hash` -- ローカル変数名をキーにしたハッシュ

- **SEE** [m:ERB#result]

### def src -> String

変換した Ruby スクリプトを取得します。

```ruby title="例"
require 'erb'
erb = ERB.new("test1<%= @arg1%>\ntest2<%= @arg2%>\n\n")
puts erb.src

# #coding:UTF-8
# _erbout = +''; _erbout.<< "test1".freeze; _erbout.<<(( @arg1).to_s); _erbout.<< "\ntest2".freeze
# ; _erbout.<<(( @arg2).to_s); _erbout.<< "\n\n".freeze
#
# ; _erbout
```

### def def_method(mod, methodname, fname='(ERB)') -> nil

変換した Ruby スクリプトをメソッドとして定義します。

定義先のモジュールは mod で指定し、メソッド名は methodname で指定します。
fname はスクリプトを定義する際のファイル名です。主にエラー時に活躍します。

- **param** `mod` -- メソッドを定義するモジュール（またはクラス）

- **param** `methodname` -- メソッド名

- **param** `fname` -- スクリプトを定義する際のファイル名

```ruby title="例"
require "erb"

class MyClass
end

erb = ERB.new(<<~ERB)
  arg1: <%= arg1 %>
  arg2: <%= arg2 %>
ERB

erb.def_method(MyClass, "m(arg1, arg2)")

print MyClass.new.m("foo", 123)
# => arg1: foo
#    arg2: 123
```

### def def_module(methodname='erb') -> Module

変換した Ruby スクリプトをメソッドとして定義した無名のモジュールを返します。

- **param** `methodname` -- メソッド名

```ruby title="例"
require "erb"

erb = ERB.new(<<~ERB)
  arg1: <%= arg1 %>
  arg2: <%= arg2 %>
ERB

MyModule = erb.def_module("render(arg1, arg2)")

class MyClass
  include MyModule
end

print MyClass.new.render("foo", 123)
# => arg1: foo
#    arg2: 123
```

### def def_class(superklass=Object, methodname='erb') -> Class

変換した Ruby スクリプトをメソッドとして定義した無名のクラスを返します。

#%# 使い途がなさそうだ…。
 
- **param** `superklass` -- 無名クラスのスーパークラス

- **param** `methodname` -- メソッド名

```ruby title="例"
require "erb"

class MyBaseClass
  def initialize(arg1, arg2)
    @arg1 = arg1
    @arg2 = arg2
  end
end

erb = ERB.new(<<~ERB)
  arg1: <%= @arg1 %>
  arg2: <%= @arg2 %>
ERB

MySubClass = erb.def_class(MyBaseClass, :render)

print MySubClass.new("foo", 123).render()
# => arg1: foo
#    arg2: 123
```

### def set_eoutvar(compiler, eoutvar = '_erbout') -> Array

ERBの中でeRubyスクリプトの出力をためていく変数を設定します。

ERBでeRubyスクリプトの出力をためていく変数を設定するために使用します。
この設定は ERB#new でも行えるため、通常はそちらを使用した方がより容易です。
本メソッドを使用するためには、引数にて指定する eRuby コンパイラを事前に生成しておく必要があります。

- **param** `compiler` -- eRubyコンパイラ

- **param** `eoutvar` -- eRubyスクリプトの中で出力をためていく変数

### def filename -> String

エラーメッセージを表示する際のファイル名を取得します。

```ruby title="例"
require 'erb'
filename = 'example.rhtml'
erb = ERB.new(File.read(filename))
p erb.filename # => nil
erb.filename = filename
p erb.filename # =>"example.rhtml"
```

### def filename=(filename)

エラーメッセージを表示する際のファイル名を設定します。

filename を設定しておくことにより、エラーが発生した eRuby スクリプトの特定が容易になります。filename を設定していない場合は、エラー発生箇所は「 (ERB) 」という出力となります。

- **param** `filename` -- ファイル名を文字列で指定します。

```ruby title="例"
require 'erb'
filename = 'example.rhtml'
erb = ERB.new(File.read(filename))
p erb.filename # => nil
erb.filename = filename
p erb.filename # =>"example.rhtml"
```

### def encoding -> Encoding
{: since="2.2.0"}

コンパイルされた eRuby スクリプトを `eval` するときに使われるエンコーディングを返します。

```ruby title="例"
require 'erb'
erb = ERB.new('<%= 1 + 1 %>')
p erb.encoding # => #<Encoding:UTF-8>
```

### def lineno -> Integer
{: since="2.2.0"}
### def lineno=(n)
{: since="2.2.0"}

eRuby スクリプトを `eval` するときに [m:Kernel?.eval] に渡す行番号を取得・設定します。

エラーが発生した際の報告に使われます。

- **param** `n` -- 設定する行番号を整数で指定します。

```ruby title="例"
require 'erb'
erb = ERB.new('<%= 1 + 1 %>')
p erb.lineno    # => 0
erb.lineno = 3
p erb.lineno    # => 3
```

- **SEE** [m:ERB#filename], [m:ERB#filename=]

### def location=((filename, lineno))
{: since="2.2.0"}

エラーメッセージや `eval` に使われるファイル名と行番号をまとめて設定します。

引数には `[filename, lineno]` の形の配列を指定します。
`filename` はファイル名を文字列で、`lineno` は行番号を整数で指定します。
`lineno` に `nil` を渡した場合、行番号は変更されません。

```ruby title="例"
require 'erb'
erb = ERB.new('<%= 1 + 1 %>')
erb.location = ['file.erb', 10]
p erb.filename # => "file.erb"
p erb.lineno   # => 10
```

- **SEE** [m:ERB#filename=]

### def make_compiler(trim_mode) -> ERB::Compiler
{: since="2.0.0"}

自身のための `ERB::Compiler` オブジェクトを新しく作成して返します。

このメソッドは [m:ERB.new] から呼び出されます。`ERB` のサブクラスでこのメソッドを再定義すると、
コンパイラの生成方法をカスタマイズできます。

- **param** `trim_mode` -- [m:ERB.new] に指定した trim_mode を渡します。

```ruby title="例"
require 'erb'
erb = ERB.new('<%= 1 + 1 %>')
p erb.make_compiler(nil).class # => ERB::Compiler
```

# module ERB::Util

eRubyスクリプトのためのユーティリティを提供するモジュールです。

## Module Functions

### module_function def html_escape(s) -> String
### module_function def h(s) -> String

文字列 s を HTML用にエスケープした文字列を返します。

文字列 s 中に含まれる  &"<> を、実体参照 &amp; &quot; &lt; &gt; にそれぞれ変更した文字列を返します
([m:CGI.escapeHTML]とほぼ同じです)。

- **param** `s` -- HTMLエスケープを行う文字列

```ruby title="例"
require "erb"
include ERB::Util

puts html_escape("is a > 0 & a < 10?")
# is a &gt; 0 &amp; a &lt; 10?
```

### module_function def url_encode(s)  -> String
### module_function def u(s) -> String

文字列 s をパーセントエンコードした文字列を返します。

文字列 s 中に含まれる 2バイト文字や半角スペースについてパーセントエンコードを行った文字列を返します([m:CGI.escape]とほぼ同じです)。

- **param** `s` -- パーセントエンコードを行う文字列

```ruby title="例"
require "erb"
include ERB::Util

puts url_encode("Programming Ruby:  The Pragmatic Programmer's Guide")
# Programming%20Ruby%3A%20%20The%20Pragmatic%20Programmer%27s%20Guide
```

# module ERB::DefMethod

def_erb_methodを提供するモジュールです。

## Module Functions

### module_function def def_erb_method(methodname, erb) -> nil

self に erb のスクリプトをメソッドとして定義します。

メソッド名は methodname で指定します。
erb が文字列の時、そのファイルを読み込み ERB で変換したのち、メソッドとして定義します。

- **param** `methodname` -- メソッド名

- **param** `erb` -- ERBインスタンスもしくはERBソースファイル名

```ruby title="例"
require 'erb'
class Writer
  extend ERB::DefMethod
  def_erb_method('to_html', 'writer.erb')
  # ...
end
# ...
puts writer.to_html
```
