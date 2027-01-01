---
library: optparse
---
# class OptionParser < Object

コマンドラインのオプションを取り扱うためのクラスです。

オプションが指定された時に呼ばれるブロックを
[m:OptionParser#on] メソッドで登録していきます。
つまり、OptionParser を使う場合、基本的には

  1. OptionParser オブジェクト opt を生成する。
  2. オプションを取り扱うブロックを opt に登録する。
  3. opt.parse(ARGV) でコマンドラインを実際に parse する。

というような流れになります。

```ruby
require "optparse"
ProgramConfig = Hash.new
opts = OptionParser.new
opts.on("-a"){|v| ProgramConfig[:a] = true } # オプション「-a」がコマンドラインで指定されていた場合の動作。
opts.parse!(ARGV)                            # 実際にコマンドラインの parse を行う。
```

### デフォルトで利用可能なオプション

以下はデフォルトで利用可能なオプションです。オプションサマリには出てきません。

- **`--help`**:
  オプションサマリを表示してから exit します。

- **`--version`**:

  [m:OptionParser#ver] を表示してから exit します。
  [m:OptionParser#ver] が定義されていない場合は、そのようにエラーメッセージを出力して abort します。
  オプション「--version」に「,」で区切られたクラス名かモジュール名を引数として与えた場合は、そのクラスおよびモジュールで定義されている定数「Version」および「Release」を表示して、終了します。
  ```
   $ ruby t.rb --version=OptionParser,URI,OpenSSL
   t: OptionParser version 12203 (2007-04-20)
   t: URI version 0.9.11
   t: OpenSSL version 1.0.0
  ```

## Class Methods

### def OptionParser.new(banner = nil, width = 32, indent = ' ' * 4)              -> OptionParser
### def OptionParser.new(banner = nil, width = 32, indent = ' ' * 4) {|opt| ...}  -> OptionParser

OptionParser オブジェクトを生成して返します。

ブロックが与えられた場合、生成した OptionParser オブジェクトを引数としてブロックを評価します。つまり、以下のような書き方が可能です。

```ruby
require 'optparse'
OptionParser.new do |opt|

  opt.on('-a') {|v| p v }
  opt.on('-b') {|v| p v }

  opt.parse!(ARGV)
end
```

- **param** `banner` -- ヘルプ(サマリ)の最初の部分に表示される、アプリケーションの説明などを文字列で与えます。

- **param** `width` -- サマリの幅を整数で与えます。

- **param** `indent` -- サマリのインデントを文字列で与えます。

### def OptionParser.accept(klass, pat = /.*/){|str| ...}    -> ()

オプションの引数を文字列から Ruby のオブジェクトに変換するためのブロックを登録します。すべての OptionParser インスタンスに共通です。

ブロックには、文字列として与えられるオプションの引数から klass のインスタンスを生成して返すものを指定します。

[m:OptionParser#on] で klass を指定した場合、コマンドラインのオプションに与えられた引数は、この accept で登録したブロックで
klass のインスタンスに変換されてから、OptionParser#on メソッドで登録したブロックに渡されます。

```ruby
require "optparse"
require "time"

OptionParser.accept(Time) do |s,|
  begin
    Time.parse(s) if s
  rescue
    raise OptionParser::InvalidArgument, s
  end
end

opts = OptionParser.new

opts.on("-t", "--time [TIME]", Time) do |time|
  p time.class # => Time
end

opts.parse!(ARGV)
```

いくつかのクラスに対しては変換用のブロックがデフォルトで登録されています。[m:OptionParser#on] を参照して下さい。

- **param** `klass` -- クラスオブジェクトを与えます。

- **param** `pat` -- match メソッドを持ったオブジェクト([c:Regexp] オブジェクトなど)を与えます。

### def OptionParser.reject(klass)    -> ()

[m:OptionParser.accept] メソッドで登録したブロックを削除します。

- **param** `klass` -- 削除したいクラスオブジェクトを指定します。

```ruby title="例"
require "optparse"
require "time"

def parse(option_parser)
  option_parser.on("-t", "--time [TIME]", Time) do |time|
    p time.class
  end
  option_parser.parse(ARGV)
end

OptionParser.accept(Time) do |s,|
  begin
    Time.parse(s) if s
  rescue
    raise OptionParser::InvalidArgument, s
  end
end

opts1 = OptionParser.new
parse(opts1) # => Time
OptionParser.reject(Time)
opts2 = OptionParser.new
parse(opts2) # => unsupported argument type: Time (ArgumentError)
```

#%since 3.3
### def OptionParser.getopts(argv, *opts, symbolize_names: false)   -> Hash
### def OptionParser.getopts(*opts, symbolize_names: false)         -> Hash
#%else
### def OptionParser.getopts(argv, *opts)   -> Hash
### def OptionParser.getopts(*opts)         -> Hash
#%end

引数をパースした結果を、Hash として返します。(self.new.getopts と同じです)

- **param** `argv` -- パースしたい配列を指定します。

- **param** `opts` -- 引数を文字列で指定します。

#%since 3.3
- **param** `symbolize_names` -- true を指定すると、戻り値の [c:Hash] はキーがシンボルになります。false を指定した場合、戻り値の [c:Hash] はキーが文字列になります。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

#%#noexample OptionParser#getopts を参照

- **SEE** [m:OptionParser#getopts]

### def OptionParser.terminate(arg = nil) -> ()
{: since=""}

[m:OptionParser#terminate] と同じです。

- **param** `arg` -- パース結果の先頭に戻す文字列を指定します。省略した場合は何も戻しません。

#%#noexample OptionParser#terminate を参照

- **SEE** [m:OptionParser#terminate]

## Instance Methods

### def accept(klass, pat = /.*/){|str| ...}    -> ()

[m:OptionParser.accept] と同様ですが、登録したブロックはレシーバーに限定されます。

- **param** `klass` -- クラスオブジェクトを与えます。

- **param** `pat` -- match メソッドを持ったオブジェクト([c:Regexp] オブジェクトなど)を与えます。

```ruby title="例"
require "optparse"
require "time"

opts = OptionParser.new
opts.accept(Time) do |s,|
  begin
    Time.parse(s) if s
  rescue
    raise OptionParser::InvalidArgument, s
  end
end

opts.on("-t", "--time [TIME]", Time) do |time|
  p time.class # => Time
end

opts.parse!(ARGV)
```

### def reject(klass)    -> ()

[m:OptionParser#accept] で登録したクラスとブロックを自身から削除します。

- **param** `klass` -- 自身から削除したいクラスを指定します。

```ruby title="例"
require "optparse"
require "time"

def parse(option_parser)
  option_parser.on("-t", "--time [TIME]", Time) do |time|
    p time.class
  end
  option_parser.parse(ARGV)
end

opts = OptionParser.new
opts.accept(Time) do |s,|
  begin
    Time.parse(s) if s
  rescue
    raise OptionParser::InvalidArgument, s
  end
end

parse(opts) # => Time
opts.reject(Time)
parse(opts) # => unsupported argument type: Time (ArgumentError)
```

### def banner            -> String

サマリの最初に表示される文字列を返します。

- **return** -- サマリの最初に表示される文字列を返します。

```ruby title="例"
require "optparse"

options = {}
opts = OptionParser.new do |opts|
  opts.banner = "Usage: example.rb [options]"

  opts.on("-v", "--[no-]verbose", "Run verbosely") do |v|
    options[:verbose] = v
  end
end

p opts.banner # => "Usage: example.rb [options]"
```

### def banner=(heading)
### def set_banner(heading)
{: since=""}

サマリの最初に表示される文字列を指定します。

- **param** `heading` -- サマリの最初に表示される文字列を指定します。

```ruby title="例"
require "optparse"

options = {}
opts = OptionParser.new do |opts|
  opts.banner = "Usage: example.rb [options]" # => "Usage: example.rb [options]"

  opts.on("-v", "--[no-]verbose", "Run verbosely") do |v|
    options[:verbose] = v
  end
end

p opts.banner # => "Usage: example.rb [options]"
```

### def summary_width         -> Integer

サマリを表示するときの幅を整数で返します。

- **return** -- サマリを表示するときの幅を整数で返します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.summary_width   # => 32
p opts.summarize
# => ["    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
opts.summary_width = 8
p opts.summary_width   # =>8
p opts.summarize
# => ["    -i\n", "        --init\n", "    -u\n", "        --update\n", "    -h\n", "        --help\n"]
```

### def summary_width=(width)
### def set_summary_width(width)
{: since=""}

サマリを表示するときの幅を整数で指定します。

- **param** `width` -- サマリを表示するときの幅を整数で指定します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.summary_width   # => 32
p opts.summarize
# => ["    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
opts.summary_width = 8 # => 8
p opts.summary_width   # => 8
p opts.summarize
# => ["    -i\n", "        --init\n", "    -u\n", "        --update\n", "    -h\n", "        --help\n"]
```

### def summary_indent          -> String

サマリを表示する時のインデントを文字列で返します。

- **return** -- サマリを表示する時のインデントを文字列で返します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.summary_indent       # => "    "
p opts.summarize
# => ["    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
opts.summary_indent = "  "
p opts.summary_indent       # => "  "
p opts.summarize
# => ["  -i, --init\n", "  -u, --update\n", "  -h, --help\n"]
```

### def summary_indent=(indent)
### def set_summary_indent(indent)
{: since=""}

サマリを表示する時のインデントを文字列で指定します。

- **param** `indent` -- サマリを表示する時に使われるインデントを文字列で指定します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.summary_indent       # => "    "
p opts.summarize
# => ["    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
opts.summary_indent = "  "  # => "  "
p opts.summary_indent       # => "  "
p opts.summarize
# => ["  -i, --init\n", "  -u, --update\n", "  -h, --help\n"]
```

### def program_name           -> String

プログラムの名前を文字列で返します。

デフォルトは $0 が使われます。

- **return** -- プログラムの名前を文字列で返します。

```ruby title="例"
require "optparse"

OptionParser.new do |opts|
  p $0                 # => /path/to/filename.rb
  p opts.program_name  # => filename
end
```

### def program_name=(name)
### def set_program_name(name)
{: since=""}

プログラムの名前を文字列で指定します。

- **param** `name` -- プログラムの名前を文字列で指定します。

```ruby title="例"
require "optparse"

OptionParser.new do |opts|
  p $0                       # => /path/to/filename.rb
  p opts.program_name        # => filename
  opts.program_name = 'test' # => "test"
  p opts.program_name        # => "test"
end
```

### def version       -> String

プログラムのバージョンを文字列で返します。

- **return** -- プログラムのバージョンを文字列で返します。

#%#noexample OptionParser#verを参照

- **SEE** [m:OptionParser#ver]

### def version=(ver)

プログラムのバージョンを文字列で指定します。

- **param** `ver` -- プログラムのバージョンを文字列で指定します。

#%#noexample OptionParser#verを参照

- **SEE** [m:OptionParser#ver]

### def release       -> String

プログラムのリリースを文字列で返します。

```ruby title="例"
require "optparse"

OptionParser.new do |opts|
  p opts.release # => nil
  opts.release = "2019-05-01"
  p opts.release # => "2019-05-01"
end
```

### def release=(rel)

プログラムのリリースを文字列で指定します。

- **param** `rel` -- プログラムのリリースを文字列で指定します。

#%#noexample OptionParser#verを参照

- **SEE** [m:OptionParser#ver]

### def ver    -> String

program_name、version と release から生成したバージョンを表す文字列を返します。

```ruby title="例"
require "optparse"

OptionParser.new do |opts|
  opts.banner = "Usage: example.rb [options]"
  opts.program_name = "Optparse Example"
  opts.version = [0, 1]
  opts.release = "2019-05-01"

  opts.on_tail("--version", "Show version") do
    puts opts.ver # => "Optparse Example 0.1 (2019-05-01)"
    exit
  end

  opts.parse!(ARGV)
end
```

### def summarize(to = [], width = self.summary_width, max = width - 1, indent= self.summary_indent)               -> ()
### def summarize(to = [], width = self.summary_width, max = width - 1, indent= self.summary_indent) {|line| ... } -> ()

サマリを指定された to へと加えていきます。

ブロックが与えられた場合、サマリの各行を引数としてブロックを評価します。
この場合、ブロックの中で明示的に to へと加えていかない限り、
to にサマリが加えられることはありません。

- **param** `to` -- サマリを出力するオブジェクトを指定します。to には << メソッドが定義されいる必要があります。

- **param** `width` -- サマリの幅を整数で指定します。

- **param** `max` -- サマリの最大幅を整数で指定します。

- **param** `indent` -- サマリのインデントを文字列で指定します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.summarize
# => ["    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
p opts.summarize(["description\n"], 10, 8, "  ")
# => ["description\n", "  -i\n", "      --init\n", "  -u\n", "      --update\n", "  -h\n", "      --help\n"]
```

### def help    -> String
### def to_s    -> String

サマリの文字列を返します。

```ruby title="例"
require "optparse"

options = {}
opts = OptionParser.new do |opts|
  opts.banner = "Usage: example.rb [options]"

  opts.on("-v", "--[no-]verbose", "Run verbosely") do |v|
    options[:verbose] = v
  end
end

puts opts.help

# => Usage: example.rb [options]
#    -v, --[no-]verbose               Run verbosely
```

### def to_a    -> [String]

サマリの各行を要素とした配列を返します。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p opts.to_a # => ["Usage: test [options]", "    -i, --init\n", "    -u, --update\n", "    -h, --help\n"]
```

### def separator(sep)    -> ()

サマリにオプションを区切るための文字列 sep を挿入します。
オプションにいくつかの種類がある場合に、サマリがわかりやすくなります。

サマリには on メソッドを呼んだ順にオプションが表示されるので、区切りを挿入したいところでこのメソッドを呼びます。

- **param** `sep` -- サマリの区切りを文字列で指定します。

```ruby
require 'optparse'
opts = OptionParser.new
opts.banner = "Usage: example.rb [options]"

opts.separator ""
opts.separator "Specific options:"

opts.on("-r", "--require LIBRARY") do |lib|
        options.library << lib
end

opts.separator ""
opts.separator "Common options:"

opts.on_tail("-h", "--help", "Show this message") do
  puts opts
  exit
end
```

### def on(short, desc = "") {|v| ... }        -> self
### def on(long, desc = "") {|v| ... }         -> self
### def on(short, long, desc = "") {|v| ... }  -> self

オプションを取り扱うためのブロックを自身に登録します。
ブロックはコマンドラインのパース時に、オプションが指定されていれば呼ばれます。

ショートオプションとロングオプションを同時に登録することもできます。

```text
opts.on("-r", "--require LIBRARY"){|lib| ...}
```

これは以下と同値です。

```text
opts.on("-r LIBRARY"){|lib| ...}
opts.on("--require LIBRARY"){|lib| ...}
```

複数の異なるオプションに同じブロックを一度に登録することもできます。

```text
opt.on('-v', '-vv'){|boolean| ...}
opt.on('--require X', '--need', '--dependon'){|x| ... }
```

- **param** `short` -- ショートオプションを表す文字列を指定します。
             そのオプションが引数をとらない場合は、
  ```
    on("-x"){|boolean| ...}
  ```
             となります。コマンドラインにオプションが存在した場合 true を引数と
             してブロックを評価します。
             ショートオプションが引数をとる場合は、以下のようになります。
  ```
    on("-x MANDATORY"){|val| ...} # " MANDATORY" の部分は任意の文字列で構いません
    on("-xSTRING"){|val| ...} # スペース無しで任意の文字列を入れても同様
  ```
             オプションの引数が必須でない場合は [ ] をつけて、
  ```
    on("-x [OPTIONAL]"){|val| ...}
  ```
             となります。

- **param** `long` -- ロングオプションを表す文字列を指定します。ショートオプションの時とほぼ同様に、
  ```
    on("--long"){|boolean| ...}  # オプションが引数をとらない場合。boolean には true が渡されます。
    on("--long MANDATORY"){|val| ...} # オプションが引数をとる場合。" MANDATORY" の部分は任意の文字列で構いません
    on("--long=MANDATORY"){|val| ...} # 空白のかわりに = を使って指定することもできます
    # on("--longSTRING"){|val| ...} # ロングオプションでは、ショートオプションの場合と違って空白が必ず必要です。このようにすると --longSTRING という名前の引数をとらないオプションになります。
    on("--long [OPTIONAL]"){|val| ...}  # 引数が必須でないオプション
  ```
            と指定できます。

- **param** `desc` -- オプションの説明を文字列で与えます。サマリに表示されます。

### def on(short, pat = /.*/, desc = "") {|v| ...}        -> self
### def on(long, pat = /.*/, desc = "") {|v| ...}         -> self
### def on(short, long, pat = /.*/, desc = "") {|v| ...}  -> self

オプションを取り扱うためのブロックを自身に登録します。
ブロックはコマンドラインのパース時に、オプションが指定されていれば呼ばれます。

pat にはオプションの引数に許すパターンを表す正規表現で与えます。
コマンドに与えられた引数がパターンにマッチしない場合、例外 OptionParser::InvalidArgument が parse 実行時に投げられます。

```text
opts.on("--username VALUE", /[a-zA-Z0-9_]+/){|name| ...}
# ruby command --username=ruby_user
# ruby command --username=ruby.user #=> Error
```

- **param** `short` -- ショートオプションを表す文字列を指定します。

- **param** `long` -- ロングオプションを表す文字列を指定します。

- **param** `pat` -- オプションの引数に許すパターンを表す正規表現で指定します。

- **param** `desc` -- オプションの説明を文字列で与えます。サマリに表示されます。

### def on(short, klass = String, desc = "") {|v| ...}        -> self
### def on(long, klass = String, desc = "") {|v| ...}         -> self
### def on(short, long, klass = String, desc = "") {|v| ...}  -> self

オプションを取り扱うためのブロックを自身に登録します。
ブロックはコマンドラインのパース時に、オプションが指定されていれば呼ばれます。

klass にはクラスを与えます。どのようなクラスを受け付けるかは、以下の「デフォルトで利用可能な引数クラス」を参照して下さい。
OptionParser.accept や OptionParser#accept によって、受け付けるクラスを増やすことができます。登録されていないクラスが指定された場合、例外 [c:ArgumentError] を投げます。
また、登録されたクラスであっても引数が変換できないものである場合、例外
[c:OptionParser::InvalidArgument] を投げます。

オプションの引数は accept で登録したブロックで klass のインスタンスに変換されてから、ブロックに渡されます。

```text
opts.on("-w", "--width N", Integer){|w|
  p w.class #=> Integer
}
# ruby command --width=32

opts.on("-o", "--overwrite VALUE", TrueClass){|boolean| ...}
# ruby command --overwrite yes
```

- **param** `short` -- ショートオプションを表す文字列を指定します。

- **param** `long` -- ロングオプションを表す文字列を指定します。

- **param** `klass` -- オプションの引数のクラスを指定します。

- **param** `desc` -- オプションの説明を文字列で与えます。サマリに表示されます。

- **raise** `ArgumentError` -- 登録されていないクラスが klass に指定された場合に発生します。

### デフォルトで利用可能な引数クラス

- **`Object`**:
  オプションの引数は変換されません。

- **`String`**:
  オプションの引数は変換されません。ただし、空文字列を指定すると
  [c:OptionParser::InvalidArgument] が発生します。

- **`Integer`**:
  Integer オブジェクトに変換されます。"0b1"、"07"、"99"、"0xff" といった
  2進数、8進数、10進数、16進数の整数のフォーマットを指定できます。

- **`Float`**:
  Float オブジェクトに変換されます。"1.0" や "0.5e0" のようなフォーマットを指定できます。

- **`Numeric`**:
  整数の場合は Integer オブジェクトに、実数の場合は Float オブジェクトに変換されます。

- **`OptionParser::DecimalInteger`**:
  Integer オブジェクトに変換されます。10進数の整数の整数のフォーマットのみを指定できます。

- **`OptionParser::OctalInteger`**:
  Integer オブジェクトに変換されます。"0b1"、"07"、"0xff" といった 2進数、
  8進数、16進数の整数のフォーマットを指定できます。

- **`OptionParser::DecimalNumeric`**:
  整数の場合は Integer オブジェクトに、実数の場合は Float オブジェクトに変換されます。10進数のフォーマットを指定できます。

- **`TrueClass`**:
  true か false に変換されます。"yes" や "no"、"true" や "false"、"+"
  や "-" を指定できます。オプションの引数を省略した場合は true になります。
  また、"no-" をオプションの先頭に付けた場合は値が反転します。

- **`FalseClass`**:
  true か false に変換されます。TrueClass との違いはオプションの引数を省略した場合に false になります。

- **`Array`**:
  文字列の配列に変換されます。"," ごとに 1つの要素になります。

### def on(short, *rest) {|v| ...}        -> self
### def on(long, *rest) {|v| ...}         -> self
### def on(short, long, *rest) {|v| ...}  -> self

オプションを取り扱うためのブロックを自身に登録します。
ブロックはコマンドラインのパース時に、オプションが指定されていれば呼ばれます。

コマンドに与えられた引数が配列やハッシュに含まれない場合、例外
[c:OptionParser::InvalidArgument] が [m:OptionParser#parse] 実行時に発生します。

- **param** `short` -- ショートオプションを表す文字列を指定します。

- **param** `long` -- ロングオプションを表す文字列を指定します。

- **param** `rest` -- 可能な引数を列挙した配列やハッシュを与えます。文字列を与えた場合は、サマリに表示されるオプションの説明と見なします。

```ruby
opts.on("--protocol VALUE", [:http, :ftp, :https]){|w|
  p w
}
# ruby command --protocol=http # => :http

opts.on("-c", "--charset VALUE", {"jis" => "iso-2022-jp", "sjis" => "shift_jis"}){|w|
  p w
}
# ruby command --charset=jis # => "iso-2022-jp"
```

### def make_switch(opts, block = nil) -> Array

[m:OptionParser#on] や [m:OptionParser#on_head]、[m:OptionParser#on_tail]
などがオプションを登録する際に内部で使う、下請けのメソッドです。
opts からオプションの短縮形・完全形・引数の変換方法・説明文などを解析し、その結果をまとめた配列を返します。

戻り値は以下の要素からなる配列です。

  - オプションの引数を解析するオブジェクト([c:OptionParser::Switch] のインスタンス)
  - ショートオプション名の配列("-" を除いた文字列)
  - ロングオプション名の配列("--" を除いた文字列)
  - "--[no-]xxx" 形式のオプションを指定した場合の、否定形を扱う同様のオブジェクト(それ以外は nil)
  - 否定形のロングオプション名の配列(例: "no-xxx")

- **param** `opts` -- [m:OptionParser#on] に指定するのと同じ形式の引数の配列を指定します。

- **param** `block` -- オプションが指定されたときに呼ばれるブロックを指定します。
             opts の要素として [c:Proc] や [c:Method] を含めることでも指定できます。

```ruby
require 'optparse'

parser = OptionParser.new
switch, short, long, = parser.make_switch(["-x", "--example VALUE", "説明"])
p short # => ["x"]
p long  # => ["example"]
```

- **SEE** [m:OptionParser#on]

### def on_head(*arg, &block) -> self

オプションを取り扱うためのブロックを自身の持つリストの最初に登録します。

- **param** `arg` -- [m:OptionParser#on] と同様です。

- **param** `block` -- [m:OptionParser#on] と同様です。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

puts opts.help

# => Usage: test [options]
#    -i, --init
#    -u, --update
#    -h, --help
```

- **SEE** [m:OptionParser#on], [m:OptionParser#on_tail]

### def on_tail(*arg, &block) -> self

オプションを取り扱うためのブロックを自身の持つリストの最後に登録します。

--version や --help の説明をサマリの最後に表示したい時に便利です。

- **param** `arg` -- [m:OptionParser#on] と同様です。

- **param** `block` -- [m:OptionParser#on] と同様です。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

puts opts.help

# => Usage: test [options]
#    -i, --init
#    -u, --update
#    -h, --help
```

```ruby title="例"
require "optparse"

opts = OptionParser.new
opts.on_tail("-h", "--help", "Show this message") do
  puts opts
  exit
end

opts.on_tail("--version", "Show version") do
  puts OptionParser::Version.join('.')
  exit
end
```

- **SEE** [m:OptionParser#on], [m:OptionParser#on_head]

#%since 3.4
### def order(argv, into: nil, exact: self.require_exact)            -> [String]
### def order(argv, into: nil, exact: self.require_exact){|s| ...}   -> [String]
### def order(*args, into: nil, exact: self.require_exact)           -> [String]
### def order(*args, into: nil, exact: self.require_exact){|s| ...}  -> [String]
#%else
### def order(argv, into: nil)            -> [String]
### def order(argv, into: nil){|s| ...}   -> [String]
### def order(*args, into: nil)           -> [String]
### def order(*args, into: nil){|s| ...}  -> [String]
#%end

与えられた argv を順番にパースします。
オプションではないコマンドの引数(下の例で言うと somefile)に出会うと、パースを中断します。
argv からオプションを取り除いたものを返します。

ブロックが与えられている場合は、パースを中断せずに引数をブロックに渡してブロックを評価し、パースを継続します。argv を返します。

下の例で言うと、コマンドの引数 somefile よりも後ろにオプションを置くことができません。-b もコマンドのオプションではない引数として扱われてしまいます。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `args` -- パースしたい引数を順に文字列として与えます。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="opt.rb"
require 'optparse'
opt = OptionParser.new

opt.on('-a [VAL]') {|v| p :a }
opt.on('-b') {|v| p :b }

opt.order(ARGV)
p ARGV
```

↓

```console
$ ruby opt.rb -a foo somefile -b
:a
["-a", "foo", "somefile", "-b"]
```

#%since 3.4
### def order!(argv = self.default_argv, into: nil, exact: self.require_exact)             -> [String]
### def order!(argv = self.default_argv, into: nil, exact: self.require_exact) {|s| ...}   -> [String]
#%else
### def order!(argv = self.default_argv, into: nil)             -> [String]
### def order!(argv = self.default_argv, into: nil) {|s| ...}   -> [String]
#%end

与えられた argv を順番に破壊的にパースします。
argv からオプションがすべて取り除かれます。
argv を返します。

オプションではないコマンドの引数(下の例で言うと somefile)に出会うと、パースを中断します。
ブロックが与えられている場合は、パースを中断せずに引数をブロックに渡してブロックを評価し、パースを継続します。argv を返します。

下の例で言うと、コマンドの引数 somefile よりも後ろにオプションを置くことができません。
-b もコマンドのオプションではない引数として扱われてしまいます。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="opt.rb"
require 'optparse'
opt = OptionParser.new

opt.on('-a [VAL]') {|v| p :a }
opt.on('-b') {|v| p :b }

opt.order!(ARGV)
p ARGV
```

↓

```console
$ ruby opt.rb -a foo somefile -b
:a
["somefile", "-b"]
```

#%since 3.4
### def permute(argv, into: nil, exact: self.require_exact)   -> [String]
### def permute(*args, into: nil, exact: self.require_exact)  -> [String]
#%else
### def permute(argv, into: nil)   -> [String]
### def permute(*args, into: nil)  -> [String]
#%end

与えられた argv をパースします。
オプションではないコマンドの引数(下の例で言うと somefile)があってもパースを中断しません。
argv からオプションを取り除いたものを返します。

下の例で言うと、order と違いコマンドの引数 somefile よりも後ろにオプションを置くことができます。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `args` -- パースしたい引数を順に文字列として与えます。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="opt.rb"
require 'optparse'
opt = OptionParser.new

opt.on('-a [VAL]') {|v| p :a }
opt.on('-b ') {|v| p :b }

opt.permute!(ARGV)
p ARGV
```

↓

```console
$ ruby opt.rb -a foo somefile -b
:a
:b
["somefile"]
```

#%since 3.4
### def permute!(argv = self.default_argv, into: nil, exact: self.require_exact)    -> [String]
#%else
### def permute!(argv = self.default_argv, into: nil)    -> [String]
#%end

与えられた argv を破壊的にパースします。argv からオプションがすべて取り除かれます。
オプションではないコマンドの引数(下の例で言うと somefile)があってもパースを中断しません。
argv を返します。

下の例で言うと、order と違いコマンドの引数 somefile よりも後ろにオプションを置くことができます。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="opt.rb"
require 'optparse'
opt = OptionParser.new

opt.on('-a [VAL]') {|v| p :a }
opt.on('-b ') {|v| p :b }

opt.permute!(ARGV)
p ARGV
```

↓

```console
$ ruby opt.rb -a foo somefile -b
:a
:b
["somefile"]
```

#%since 3.4
### def parse(argv, into: nil, exact: self.require_exact)   -> [String]
### def parse(*args, into: nil, exact: self.require_exact)  -> [String]
#%else
### def parse(argv, into: nil)   -> [String]
### def parse(*args, into: nil)  -> [String]
#%end

与えられた argv をパースします。
argv からオプションを取り除いたものを返します。

[m:OptionParser#permute] と同様に振舞います。しかし、環境変数に POSIXLY_CORRECT が設定されている場合は、
[m:OptionParser#order] と同様に振舞います。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `args` -- パースしたい引数を順に文字列として与えます。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p ARGV           # => ["-i", "-u", "-h", "test"]
p opts.parse(ARGV) # => ["test"]
```

#%since 3.4

```ruby title="例 exact を指定する"
require "optparse"

opts = OptionParser.new
opts.on("--verbose")

p opts.parse(["--verb", "x"])               # => ["x"]
begin
  opts.parse(["--verb", "x"], exact: true)
rescue OptionParser::InvalidOption => e
  puts e.message   # => invalid option: --verb
end
```

#%end

#%since 3.4
### def parse!(argv = self.default_argv, into: nil, exact: self.require_exact)   -> [String]
#%else
### def parse!(argv = self.default_argv, into: nil)   -> [String]
#%end

与えられた argv をパースします。

[m:OptionParser#permute!] と同様に argv を破壊的にパースします。
環境変数に POSIXLY_CORRECT が設定されている場合は、
[m:OptionParser#order!] と同様に振舞います。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい引数を文字列の配列で指定します。

- **param** `into` -- オプションを格納するハッシュを指定します。
            指定したハッシュにはオプションの名前をキーとして、[m:OptionParser#on]に渡されたブロックの値が格納されます。
            キーの名前はロングオプションが定義されていればロングオプションの値を、ショートオプションのみの場合はショートオプションの値から、先頭の "-" を除いてシンボル化した値が使用されます。

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="例"
require "optparse"

opts = OptionParser.new do |opts|
  opts.on_head("-i", "--init")
  opts.on("-u", "--update")
  opts.on_tail("-h", "--help")
end

p ARGV            # => ["-i", "-u", "-h", "test"]
p opts.parse(ARGV)  # => ["test"]
p ARGV            # => ["-i", "-u", "-h", "test"]
p opts.parse!(ARGV) # => ["test"]
p ARGV            # => ["test"]
```

#%since 3.4
### def load(filename = nil, into: nil, exact: self.require_exact)     -> bool
#%end
#%version 3.2...3.4
### def load(filename = nil, into: nil)     -> bool
#%end
#%until 3.2
### def load(filename = nil)     -> bool
#%end

指定された filename を読み込んで各行をまとめたものに対して [m:OptionParser#parse] を行ないます。

パースが成功した場合に true を返します。
ファイルが存在しなかった場合に false を返します。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `filename` -- 各行をパースしたいファイルの名前を文字列で指定します。
                指定されないか nil である場合、~/.options/ にプログラムのサフィックスを付けた '~/.options/コマンド名' というファイルをパースします。

#%since 3.2
- **param** `into` -- オプションを格納するハッシュを指定します。[m:OptionParser#parse] の `into` と同じです。
#%end

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

```ruby title="例"
require "optparse"

IO.write("options.txt", %w(-a --b).join("\n"))
options = { a: false, b: false }
OptionParser.new do |opt|
  opt.on('-a') { |v| options[:a] = v }
  opt.on('--b') {|v| options[:b] = v }
  p opt.load("options.txt") # => true
  p opt.load("not_exist.txt") # => false
end

#%since 3.4
p options # => {a: true, b: true}
#%else
p options # => {:a=>true, :b=>true}
#%end
```

#%since 3.4
### def environment(env = File.basename($0, '.*'), into: nil, exact: self.require_exact)    -> [String] | nil
#%else
### def environment(env = File.basename($0, '.*'))    -> [String] | nil
#%end

環境変数 env に対して
[m:Shellwords?.shellwords] を呼んで配列にしてから parse を行ないます。

`env` という名前の環境変数がない場合は、`env` を大文字にした名前の環境変数を使います。
どちらもない場合は、何もせずに nil を返します。

#%since 3.4
`into` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `env` -- 環境変数名を文字列で与えます。省略した場合は、`$0` のファイル名から拡張子を除いた名前です。

#%since 3.4
- **param** `into` -- オプションを格納するハッシュを指定します。[m:OptionParser#parse] の `into` と同じです。

- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

```ruby title="例"
require "optparse"

config = {}
opts = OptionParser.new
opts.on("-r", "--require LIBRARY"){|lib| config[:lib] = lib }

# HOGE_OPT は hoge というプログラム名に対応した名前です
ENV['HOGE_OPT'] = %q{--require lib1 'remain data'}
p opts.environment('HOGE_OPT') # => ["remain data"]
#%since 3.4
p config                           # => {lib: "lib1"}
#%else
p config                           # => {:lib=>"lib1"}
#%end
```

### def default_argv    -> [String]

自身がデフォルトでパースする引数を文字列の配列で返します。

```ruby title="例"
require "optparse"

opts = OptionParser.new

# --hoo param1 --bar param2 をパラメーターに指定して実行
p opts.default_argv # => ["--foo", "param1", "--bar", "param2"]
```

### def default_argv=(argv)

自身がデフォルトでパースする引数を文字列の配列で指定します。

[m:OptionParser#parse] の引数が指定されなかったときに使われます。

- **param** `argv` -- デフォルトでパースしたい文字列の配列を指定します。

```ruby title="例"
require "optparse"

config = {}
opts = OptionParser.new
opts.on("-r", "--require LIBRARY"){|lib| config[:lib] = lib }

# パラメーター指定なしで実行
p opts.default_argv # => []
opts.parse!
p config          # => {}

opts.default_argv = ["--require", "lib1"] # => ["--require", "lib"]
p opts.default_argv # => ["--require", "param1"]
opts.parse!
#%since 3.4
p config          # => {lib: "lib1"}
#%else
p config          # => {:lib=>"lib1"}
#%end
```

#%since 3.4
### def getopts(argv, *opts, symbolize_names: false, exact: self.require_exact)   -> Hash
### def getopts(*opts, symbolize_names: false, exact: self.require_exact)         -> Hash
#%end
#%version 3.3...3.4
### def getopts(argv, *opts, symbolize_names: false)   -> Hash
### def getopts(*opts, symbolize_names: false)         -> Hash
#%end
#%until 3.3
### def getopts(argv, *opts)   -> Hash
### def getopts(*opts)         -> Hash
#%end

引数をパースした結果を、Hash として返します。

配列 argv を与えた場合、argv をパースします。そうでない場合は、
default_argv をパースします。

```ruby
opt = OptionParser.new
params = opt.getopts(ARGV, "ab:", "foo", "bar:")
# params["a"] = true   # -a
# params["b"] = "1"    # -b1
# params["foo"] = true  # --foo
# params["bar"] = "x"  # --bar x
```

#%since 3.4
`symbolize_names` と `exact` 以外のキーワード引数を渡しても無視されます([c:ArgumentError] は発生しません)。

#%end

- **param** `argv` -- パースしたい配列を指定します。

- **param** `opts` -- 引数を文字列で指定します。

#%since 3.3
- **param** `symbolize_names` -- true を指定すると、戻り値の [c:Hash] はキーがシンボルになります。false を指定した場合、戻り値の [c:Hash] はキーが文字列になります。
#%end

#%since 3.4
- **param** `exact` -- 真を指定すると、ロングオプションを省略した形([m:OptionParser#require_exact] を参照)を受け付けなくなります。省略時は [m:OptionParser#require_exact] の値です。
#%end

- **raise** `OptionParser::ParseError` -- パースに失敗した場合、発生します。
                                実際は OptionParser::ParseError のサブクラスになります。

### def define(*params) {|v| ... } -> OptionParser::Switch
{: since=""}
### def def_option(*params) {|v| ... } -> OptionParser::Switch
{: since=""}

オプションを登録します。[m:OptionParser#on] と同じ引数を受け付けますが、`self` ではなく登録した [c:OptionParser::Switch] オブジェクトを返します。

- **param** `params` -- [m:OptionParser#on] と同じです。
- **return** -- 登録した [c:OptionParser::Switch] オブジェクトを返します。

- **SEE** [m:OptionParser#on]

### def define_head(*params) {|v| ... } -> OptionParser::Switch
{: since=""}
### def def_head_option(*params) {|v| ... } -> OptionParser::Switch
{: since=""}

オプションを、サマリの先頭に表示される位置に登録します。[m:OptionParser#on_head] と同じ引数を受け付けますが、`self` ではなく登録した [c:OptionParser::Switch] オブジェクトを返します。

- **param** `params` -- [m:OptionParser#on_head] と同じです。
- **return** -- 登録した [c:OptionParser::Switch] オブジェクトを返します。

- **SEE** [m:OptionParser#on_head]

### def define_tail(*params) {|v| ... } -> OptionParser::Switch
{: since=""}
### def def_tail_option(*params) {|v| ... } -> OptionParser::Switch
{: since=""}

オプションを、サマリの末尾に表示される位置に登録します。[m:OptionParser#on_tail] と同じ引数を受け付けますが、`self` ではなく登録した [c:OptionParser::Switch] オブジェクトを返します。

- **param** `params` -- [m:OptionParser#on_tail] と同じです。
- **return** -- 登録した [c:OptionParser::Switch] オブジェクトを返します。

- **SEE** [m:OptionParser#on_tail]

### def terminate(arg = nil) -> ()
{: since=""}

オプションのパースを打ち切ります。

`arg` を指定すると、パースされずに残った引数の先頭に `arg` を戻します。
オプションを処理するブロックの中から呼び出し、その時点でパースを終了させたい場合に使います。

内部では [m:OptionParser.terminate] を呼び出しています。

- **param** `arg` -- パース結果の先頭に戻す文字列を指定します。省略した場合は何も戻しません。

```ruby
require "optparse"

opts = OptionParser.new
opts.on("-a"){ |v| }
opts.on("-b"){ |v| opts.terminate("leftover") }
p opts.parse(["-b", "-a"])   # => ["leftover", "-a"]
```

- **SEE** [m:OptionParser.terminate]

#%since 3.1
### def require_exact           -> bool
### def require_exact=(newstate)

長い形式のオプション([m:OptionParser#on] で登録するロングオプション)の指定を、
省略せずに完全な形で行うことを要求するかどうかを表します。デフォルトは false です。

true を指定すると、一意に補完できる範囲であっても省略した形式のロングオプションを
受け付けなくなり、完全に一致しない場合は例外 [c:OptionParser::InvalidOption] が発生します。

- **param** `newstate` -- 完全な形式のみを受け付けるかどうかを true か false で指定します。

- **return** -- 現在の設定を true か false で返します。

```ruby
require "optparse"

opts = OptionParser.new
opts.on("--foobar")

opts.require_exact = false
p opts.parse(["--foo"])   # => []

opts.require_exact = true
begin
  opts.parse(["--foo"])
rescue OptionParser::ParseError => e
  puts e.message   # => invalid option: --foo
end
```

#%end

#%since 3.2
### def raise_unknown           -> bool
### def raise_unknown=(newstate)

未知のオプションを検出した時に例外を発生させるかどうかを表します。デフォルトは true です。

false を指定すると、未知のオプションに出会った時点で例外を発生させずに、
[m:OptionParser#terminate] を呼んだときと同様にその場でパースを打ち切ります。
そのオプション以降の引数は、パースされずに残った引数として返り値に含まれます。

- **param** `newstate` -- 未知のオプションで例外を発生させるかどうかを true か false で指定します。

- **return** -- 現在の設定を true か false で返します。

```ruby
require "optparse"

opts = OptionParser.new
opts.on("-a")
opts.raise_unknown = false
p opts.parse(["-a", "-x", "-a"])   # => ["-x", "-a"]
```

#%end

### def candidate(word) -> [String]
{: since="1.9.3"}

`word` で始まるオプション名の補完候補を配列で返します。

デフォルトで利用可能な `--*-completion-bash` オプションの処理で、
コマンドラインの補完候補を求めるために使われます。

- **param** `word` -- 補完したいオプション名の断片を文字列で指定します。
             `--` で始まる場合はロングオプション、`-` 1 文字だけの場合は
             ショートオプションとロングオプションの両方、それ以外の `-` で始まる
             文字列の場合はショートオプションが候補の対象になります。

```ruby
require "optparse"

opts = OptionParser.new
opts.on("-f", "--foo VALUE")
opts.on("-b", "--bar")
p opts.candidate("--f")   # => ["--foo"]
p opts.candidate("-f")    # => ["-f"]
p opts.candidate("-")     # => ["--foo", "-f", "--bar", "-b"]
```

#%since 3.4
### def help_exit -> ()

サマリ([m:OptionParser#help] と同じ内容)を表示してから、プロセスを終了します。

標準出力がターミナル(tty)に接続されており、かつ環境変数 `RUBY_PAGER` か `PAGER`
のいずれかが空でない値に設定されている場合は、そのページャー経由でサマリを表示します。
それ以外の場合は標準出力に直接出力します。

デフォルトで利用可能な `--help` オプションの処理で使われるメソッドです。

内部で `exit` を呼び出すため、呼び出し元には戻りません。

- **SEE** [m:OptionParser#help]

#%end

