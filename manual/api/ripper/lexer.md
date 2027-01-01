---
type: library
since: "1.9.0"
---
Ruby プログラムをトークンのリストとして処理するためのライブラリです。

# reopen Ripper

### def Ripper.lex(src, filename = '-', lineno = 1, raise_errors: false) -> [[Integer, Integer], Symbol, String, Ripper::Lexer::State]

Ruby プログラム str をトークンに分割し、そのリストを返します。
ただし [m:Ripper.tokenize] と違い、トークンの種類と位置情報も付属します。

- **param** `src` -- Ruby プログラムを文字列か IO オブジェクトで指定します。

- **param** `filename` -- src のファイル名を文字列で指定します。省略すると "-" になります。

- **param** `lineno` -- src の開始行番号を指定します。省略すると 1 になります。

- **param** `raise_errors` -- true を指定すると、src にエラーがある場合に例外(SyntaxError)を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- raise_errors が true で、src に文法エラーがある場合に発生します。

```ruby
require 'ripper'

pp Ripper.lex("def m(a) nil end")
# => [[[1, 0], :on_kw, "def", FNAME],
#     [[1, 3], :on_sp, " ", FNAME],
#     [[1, 4], :on_ident, "m", ENDFN],
#     [[1, 5], :on_lparen, "(", BEG|LABEL],
#     [[1, 6], :on_ident, "a", ARG],
#     [[1, 7], :on_rparen, ")", ENDFN],
#     [[1, 8], :on_sp, " ", BEG],
#     [[1, 9], :on_kw, "nil", END],
#     [[1, 12], :on_sp, " ", END],
#     [[1, 13], :on_kw, "end", END]]

Ripper.lex("def req(true) end", raise_errors: true)
#%since 3.4
# ~> SyntaxError: syntax error, unexpected 'true', expecting ')'
#%else
# ~> SyntaxError: syntax error, unexpected `true', expecting ')'
#%end
```

Ripper.lex は分割したトークンを詳しい情報とともに返します。
返り値の配列の要素は 4 要素の配列 (概念的にはタプル) です。
その内訳を以下に示します。

- **位置情報 (Integer,Integer)**:
    トークンが置かれている行 (1-origin) と桁 (0-origin) の 2 要素の配列です。
- **種類 (Symbol)**:
    トークンの種類が「:on_XXX」の形式のシンボルで渡されます。
- **トークン (String)**:
    トークン文字列です。
- **ステート (Ripper::Lexer::State)**:
    トークンの状態を表す Ripper::Lexer::State のインスタンスです。

### def Ripper.tokenize(src, filename = '-', lineno = 1, raise_errors: false) -> [String]

Ruby プログラム str をトークンに分割し、そのリストを返します。

- **param** `src` -- Ruby プログラムを文字列か IO オブジェクトで指定します。

- **param** `filename` -- src のファイル名を文字列で指定します。省略すると "-" になります。

- **param** `lineno` -- src の開始行番号を指定します。省略すると 1 になります。

- **param** `raise_errors` -- true を指定すると、src にエラーがある場合に例外(SyntaxError)を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- raise_errors が true で、src に文法エラーがある場合に発生します。

```ruby
require 'ripper'

p Ripper.tokenize("def m(a) nil end")
# => ["def", " ", "m", "(", "a", ")", " ", "nil", " ", "end"]

Ripper.tokenize("def req(true) end", raise_errors: true)
#%since 3.4
# ~> SyntaxError: syntax error, unexpected 'true', expecting ')'
#%else
# ~> SyntaxError: syntax error, unexpected `true', expecting ')'
#%end
```

Ripper.tokenize は空白やコメントも含め、元の文字列にある文字は 1 バイトも残さずに分割します。
ただし、ごく僅かな例外として、`__END__` 以降の文字列は黙って捨てられます。
これは現在のところ仕様と考えてください。

### def Ripper.slice(src, pattern, n = 0) -> String | nil

Ruby プログラム src のうち、パターン pattern の n 番目の括弧にマッチする文字列を取り出します。

マッチしない場合は nil を返します。

- **param** `src` -- Ruby プログラムを文字列か IO オブジェクトで指定します。

- **param** `pattern` -- 取り出すプログラムのパターンを文字列で指定します。

- **param** `n` -- pattern で指定した文字列の内、n 番目の括弧の中の文字列だけが必要な時に指定します。省略すると 0 (pattern 全体)になります。

pattern は Ripper のイベント ID のリストを文字列で記述します。
また pattern には Ruby の正規表現と同じメタ文字も使えます。
ただし「.」は任意のトークン 1 つにマッチし、その他のメタ文字もすべて文字単位ではなくトークン単位で動作します。

```ruby title="使用例"
require 'ripper'
p Ripper.slice(%(<<HERE\nstring\#{nil}\nHERE),
               "heredoc_beg .*? nl $(.*?) heredoc_end", 1)
    # => "string\#{nil}\n"
```

イベント ID は [m:Ripper::SCANNER_EVENTS] で確認できます。

### def Ripper.token_match(src, pattern) -> Ripper::TokenPattern::MatchData | nil

Ruby プログラム src に対してパターン pattern をマッチし、マッチデータを返します。

ライブラリ内部で使用します。

# class Ripper::Lexer < Ripper

Ruby プログラムの字句解析器です。

## Instance Methods

### def tokenize(raise_errors: false) -> [String]

自身の持つ Ruby プログラムをトークンに分割し、そのリストを返します。

ライブラリ内部で使用します。 [m:Ripper.tokenize] を使用してください。

- **param** `raise_errors` -- true を指定すると、解析する Ruby プログラムにエラーがある場合に例外([c:SyntaxError])を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- `raise_errors` が true で、解析する Ruby プログラムに文法エラーがある場合に発生します。

### def lex(raise_errors: false) -> [[Integer, Integer], Symbol, String, Ripper::Lexer::State]

自身の持つ Ruby プログラムをトークンに分割し、そのリストを返します。

ライブラリ内部で使用します。 [m:Ripper.lex] を使用してください。

- **param** `raise_errors` -- true を指定すると、解析する Ruby プログラムにエラーがある場合に例外([c:SyntaxError])を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- `raise_errors` が true で、解析する Ruby プログラムに文法エラーがある場合に発生します。

### def parse(raise_errors: false) -> [Ripper::Lexer::Elem]

自身の持つ Ruby プログラムをトークンに分割し、そのリストを返します。ただし [m:Ripper::Lexer#lex] と違い、結果をソートしません。

配列の要素は [m:Ripper::Lexer#scan] の要素と同じく、位置・イベント名・トークン文字列・状態を保持するオブジェクトです。

ライブラリ内部で使用します。

- **param** `raise_errors` -- true を指定すると、解析する Ruby プログラムにエラーがある場合に例外([c:SyntaxError])を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- `raise_errors` が true で、解析する Ruby プログラムに文法エラーがある場合に発生します。

### def errors -> [Ripper::Lexer::Elem] | nil
{: since="2.7.0"}

直前に実行した解析([m:Ripper::Lexer#scan]・[m:Ripper::Lexer#lex]・[m:Ripper::Lexer#tokenize] など)で見つかった構文エラーの一覧を返します。エラーが見つからなかった場合は空の配列を返します。解析を一度も実行していない場合は `nil` を返します。

配列の要素は [m:Ripper::Lexer#scan] の要素と同じく、位置・イベント名・トークン文字列・状態に加えてエラーメッセージを保持するオブジェクトです。

- **SEE** [m:Ripper::Lexer#scan]

### def scan(raise_errors: false) -> [Ripper::Lexer::Elem]
{: since="2.7.0"}

自身の持つ Ruby プログラムを解析し、トークンの一覧を返します。[m:Ripper::Lexer#lex] や [m:Ripper::Lexer#tokenize] と異なり、[m:Ripper::Lexer#errors] で得られる構文エラーの要素も結果に含め、出現位置順に並べて返します。

配列の要素は位置・イベント名・トークン文字列・状態を保持するオブジェクトで、構文エラーの要素はさらにエラーメッセージを保持します。

- **param** `raise_errors` -- true を指定すると、解析する Ruby プログラムにエラーがある場合に例外([c:SyntaxError])を発生させます。省略すると false になります。

- **raise** `SyntaxError` -- `raise_errors` が true で、解析する Ruby プログラムに文法エラーがある場合に発生します。

- **SEE** [m:Ripper::Lexer#errors], [m:Ripper::Lexer#lex]

