---
type: library
category: Text
---
UNIX Bourne シェルの単語分割規則に従った文字列分割機能と文字列エスケープ機能を提供します。

Shellwords モジュールは、空白区切りの単語分割を行う shellsplit、文字列をエスケープする shellescape、文字列エスケープを文字列リストに対して適用する shelljoin の3つのモジュール関数を提供します。

また、shellwords ライブラリを require すると、組み込みクラス String
と Array が拡張され、これらのモジュール関数と同じ機能が
String#shellsplit, String#shellescape, Array#shelljoin として使えるようになります。

# module Shellwords

UNIX Bourne シェルの単語分割規則に従った文字列分割と文字列エスケープを行うモジュールです。

Shellwords モジュールは、空白区切りの単語分割を行う shellsplit、文字列をエスケープする shellescape、文字列エスケープを文字列リストに対して適用する shelljoin の3つのモジュール関数を提供します。

これらのメソッドの別名として、Shellwords.split, Shellwords.escape,
Shellwords.join も使用可能です。
ただし、これらの短縮形式のメソッドはクラスメソッドとしてのみ定義されるため、関数形式の呼び出しはできません。

## Module Functions

### module_function def shellsplit(line) -> [String]
### module_function def shellwords(line) -> [String]

Bourne シェルの単語分割規則に従った空白区切りの単語分割を行い、単語 (文字列) の配列を返します。

空白、シングルクォート (')、ダブルクォート (")、バックスラッシュ (\)
を解釈します。

#%since 4.1
クォートの外やダブルクォートの中にあるバックスラッシュと改行の組は、行継続として取り除きます。
シングルクォートの中では取り除きません。
行継続だけが空白で区切られて現れても、それが単語になることはありません。
バックスラッシュの直後が CRLF の場合は行継続として扱いません。

#%end
- **param** `line` -- 分割の対象となる文字列を指定します。
- **return** -- 分割結果の各文字列を要素とする配列を返します。
- **raise** `ArgumentError` -- 引数の中に対でないシングルクォートまたはダブルクォートが現れた場合に発生します。

```ruby title="例"
require 'shellwords'
    
p Shellwords.shellwords(%q{  foo bar "foo bar"\ baz 'foo bar'  })
# => ["foo", "bar", "foo bar baz", "foo bar"]
     
p Shellwords.shellwords(%q{  A B C "D E F" "G","H I"  })
# => ["A", "B", "C", "D E F", "G,H I"]
#%since 4.1

# 行継続
p Shellwords.shellwords("foo \\\nbar")      # => ["foo", "bar"]
p Shellwords.shellwords("foo\\\nbar")       # => ["foobar"]
p Shellwords.shellwords("foo \\\n bar")     # => ["foo", "bar"]
p Shellwords.shellwords("\"foo\\\nbar\"")   # => ["foobar"]
p Shellwords.shellwords("'foo\\\nbar'")     # => ["foo\\\nbar"]
#%end
```

### module_function def shellescape(str) -> String

文字列を Bourne シェルのコマンドライン中で安全に使えるようにエスケープします。

- **param** `str` -- エスケープの対象となる文字列を指定します。
- **return** -- エスケープされた文字列を返します。

```ruby title="例"
require 'shellwords'
    
pattern = 'Jan 15'
puts "grep #{Shellwords.shellescape(pattern)} file"
# => grep Jan\ 15 file
```

### module_function def shelljoin(array) -> String

配列の各要素である文字列に対して、Bourne シェルのコマンドライン中で安全に使えるためのエスケープを適用し、空白文字を介してそれらを連結したコマンドライン文字列を生成します。

個々の配列要素に対するエスケープには、[m:Shellwords?.shellescape] と同じ規則が適用されます。

- **param** `array` -- エスケープ対象の文字列を要素とする配列を指定します。
- **return** -- エスケープ結果を連結した文字列を返します。

```ruby title="例"
require 'shellwords'
    
pattern = 'Jan 15'
file = 'file name with spaces'
puts Shellwords.shelljoin(['grep', pattern, file])
# => grep Jan\ 15 file\ name\ with\ spaces
```

## Singleton Methods

### def Shellwords.split(line) -> [String]

Bourne シェルの単語分割規則に従った空白区切りの単語分割を行い、単語 (文字列) の配列を返します。

このメソッドは、[m:Shellwords?.shellsplit] の別名です。

- **param** `line` -- 分割の対象となる文字列を指定します。
- **return** -- 分割結果の各文字列を要素とする配列を返します。
- **raise** `ArgumentError` -- 引数の中に対でないシングルクォートまたはダブルクォートが現れた場合に発生します。

### def Shellwords.escape(str) -> String

文字列を Bourne シェルのコマンドライン中で安全に使えるようにエスケープします。

このメソッドは、[m:Shellwords?.shellescape] の別名です。

- **param** `str` -- エスケープの対象となる文字列を指定します。
- **return** -- エスケープされた文字列を返します。

### def Shellwords.join(array) -> String

配列の各要素である文字列に対して、Bourne シェルのコマンドライン中で安全に使えるためのエスケープを適用し、空白文字を介してそれらを連結したコマンドライン文字列を生成します。

このメソッドは、[m:Shellwords?.shelljoin] の別名です。

- **param** `array` -- エスケープ対象の文字列を要素とする配列を指定します。
- **return** -- エスケープ結果を連結した文字列を返します。

# reopen String

## Instance Methods

### def shellsplit -> [String]

Bourne シェルの単語分割規則に従った空白区切りの単語分割を行い、単語 (文字列) の配列を返します。

string.shellsplit は、Shellwords.shellsplit(string) と等価です。

- **return** -- 分割結果の各文字列を要素とする配列を返します。
- **raise** `ArgumentError` -- 引数の中に対でないシングルクォートまたはダブルクォートが現れた場合に発生します。
- **SEE** [m:Shellwords?.shellsplit]

### def shellescape -> String

文字列を Bourne シェルのコマンドライン中で安全に使えるようにエスケープします。

string.shellescape は、Shellwords.escape(string) と等価です。

- **return** -- エスケープされた文字列を返します。
- **SEE** [m:Shellwords?.shellescape]

# reopen Array

## Instance Methods

### def shelljoin -> String

配列の各要素である文字列に対して、Bourne シェルのコマンドライン中で安全に使えるためのエスケープを適用し、空白文字を介してそれらを連結したコマンドライン文字列を生成します。

array.shelljoin は、Shellwords.shelljoin(array) と等価です。

- **return** -- エスケープ結果を連結した文字列を返します。
- **SEE** [m:Shellwords?.shelljoin]
