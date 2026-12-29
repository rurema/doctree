---
type: library
require:
  - syslog
  - logger
---
[c:Logger] のようなインターフェイスを用いて syslog にログを記録するためのサブライブラリです。[c:Syslog::Logger] を使って複数のマシンでログを集約する事もできます。

デフォルトでは、[c:Syslog::Logger] はプログラム名として 'ruby' を使用します。これを変更したい場合は [m:Syslog::Logger.new] の第一引数にプログラム名を渡してください。

[注意] [c:Syslog::Logger] のプログラム名の変更は最初の初期化の時だけしか行う事ができません。これは [c:Syslog::Logger] が syslog を利用する上での制限です。(これは [man:syslog(3)] の制限でもあります)。一度
[c:Syslog::Logger] オブジェクトを作成した後はプログラム名を変更しようとしても無視されます。

### 例

ローカルマシンの syslogd にログを保存:

```ruby
require 'syslog/logger'

log = Syslog::Logger.new 'my_program'
log.info 'this line will be logged via syslog(3)'
```

環境によっては syslog.conf の設定が必要である可能性があります。FreeBSD
では、/etc/syslog.conf に以下のような記述が必要です。

```text
!my_program
*.*                                             /var/log/my_program.log
```

この場合、/var/log/my_program.log に touch して syslogd に HUP シグナルを送信する必要があります。(Free BSD だと killall -HUP syslogd)

自動ロテートや自動圧縮などの細かい設定については、
[man:newsyslog.conf(5)] や [man:newsyslog(8)] を参照してください。

# class Syslog::Logger

[c:Logger] のようなインターフェイスを用いて syslog にログを記録するためのクラスです。

## Class Methods

### def Syslog::Logger.new(program_name = 'ruby', facility = nil) -> Syslog::Logger

[c:Syslog::Logger] オブジェクトを初期化します。

- **param** `program_name` -- [c:Logger] との互換性のために用意されています。
                    プログラム名を文字列で指定できますが、最初の
                    [c:Syslog::Logger] の初期化時のみ、指定した値がセットされます(syslog の仕様で 1 つのプログラム名のみが採用されます)。

- **param** `facility` -- このオブジェクトがログを出力するときのファシリティを `Syslog::LOG_LOCAL0` などの定数で指定します。`nil` の場合は、内部の [c:Syslog] オブジェクトのファシリティを使います。

### def Syslog::Logger.syslog -> Syslog

内部の [c:Syslog] オブジェクトを返します。

デフォルトでは、最初の [c:Syslog::Logger] オブジェクトの作成時に作られたものを返します。

### def Syslog::Logger.syslog=(syslog)

内部の [c:Syslog] オブジェクトを引数 syslog で指定したものに設定します。

- **param** `syslog` -- [c:Syslog] オブジェクトを指定します。

### def Syslog::Logger.make_methods(meth)

ライブラリ内部で使用します。

## Instance Methods

### def unknown(message = nil, &block) -> true

UNKNOWN 情報を出力します。syslog の alert の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#unknown]

### def unknown? -> bool

self が UNKNOWN 以上の(syslog の alert)ログレベルのメッセージを記録する場合に true を返します。

### def fatal(message = nil, &block) -> true

FATAL 情報を出力します。syslog の err の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#fatal]

### def fatal? -> bool

self が FATAL 以上の(syslog の err)ログレベルのメッセージを記録する場合に true を返します。

### def error(message = nil, &block) -> true

ERROR 情報を出力します。syslog の warning の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#error]

### def error? -> bool

self が ERROR 以上の(syslog の warning)ログレベルのメッセージを記録する場合に true を返します。

### def warn(message = nil, &block) -> true

WARN 情報を出力します。syslog の notice の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#warn]

### def warn? -> bool

self が WARN 以上の(syslog の notice)ログレベルのメッセージを記録する場合に true を返します。

### def info(message = nil, &block) -> true

INFO 情報を出力します。syslog の info の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#info]

### def info? -> bool

self が INFO 以上の(syslog の info)ログレベルのメッセージを記録する場合に true を返します。

### def debug(message = nil, &block) -> true

DEBUG 情報を出力します。syslog の DEBUG の情報として記録されます。

ブロックを与えなかった場合は、message をメッセージとしてログを出力します。

ブロックを与えた場合は、ブロックを評価した結果をメッセージとして ログを出力します。

引数とブロックを同時に与えた場合は、message をメッセージとしてログを出力します(ブロックは評価されません)。

- **SEE** [m:Syslog::Logger::LEVEL_MAP], [m:Logger#debug]

### def debug? -> bool

self が DEBUG 以上の(syslog の debug)ログレベルのメッセージを記録する場合に true を返します。

### def level -> Integer

self に設定されたログレベルを返します。

ログレベルは [c:Logger] と互換性があります。

- **SEE** [m:Syslog::Logger#level=]

### def level=(val)

self のログレベルを引数 val で指定した値に設定します。

- **param** `val` -- ログレベルを指定します。

- **SEE** [m:Syslog::Logger#level]

### def formatter -> Logger::Formatter | Proc

ログを出力する際に使用するフォーマッターを取得します。

デフォルトでは [c:Logger::Formatter] オブジェクトを返します。

- **SEE** [m:Syslog::Logger#formatter=]

### def formatter=(formatter)

ログを出力する際に使用するフォーマッターをセットします。

- **param** `formatter` -- 4 つの引数 (severity, time, program name, message) を受け取る call メソッドを 持つオブジェクトを指定します。

引数 formatter が持つ call メソッドは以下の 4 つの引数 (severity,
time, program name, message) を受けとります。

- **`severity`**:

  このメッセージのログレベル([c:Logger::Severity] 参照)。

- **`time`**:

  このメッセージが記録された時刻を表す [c:Time] オブジェクト。

- **`progname`**:

  無視されます。互換性のために用意されています。

- **`message`**:

  記録するメッセージ。

call メソッドは文字列を返す必要があります。

- **SEE** [m:Syslog::Logger#formatter]

### def add(severity, message = nil, progname = nil, &block) -> true

メッセージをログに記録します。[m:Logger#add] とほぼ同じ動作をします。

ブロックを与えた場合はブロックを評価した返り値をメッセージとしてログに記録します。 ユーザがこのメソッドを直接使うことはあまりありません。

- **param** `severity` -- ログレベル。Logger クラスで定義されている定数を指定します。この値がレシーバーに設定されているレベルよりも低い場合、メッセージは記録されません。

- **param** `message` -- ログに出力するメッセージを表すオブジェクトを指定します。
               省略すると nil が用いられます。

- **param** `progname` -- 無視されます。

- **param** `block` -- ログに記録するメッセージを返すブロックを指定します。

- **SEE** [m:Logger#add]

## Constants

### const VERSION -> String

[c:Syslog::Logger] のバージョンを表す文字列です。

### const LEVEL_MAP -> {Integer => Integer}

[c:Logger] のログレベルと [man:syslog(3)] のログレベルのマッピングを表す [c:Hash] オブジェクトです。

[c:Syslog::Logger] では、Ruby アプリケーションからのメッセージはシステム上の他のデーモンからの [man:syslog(3)] に記録されるメッセージと比べて、ログレベルを 1 つ下げて記録されます
([m:Logger::Severity::DEBUG] と [m:Logger::Severity::INFO] は除く)。
例えば、[m:Logger::Severity::FATAL] として記録した場合、
[m:Syslog::Level::LOG_ERR] として処理されます。

# class Syslog::Logger::Formatter

[c:Syslog::Logger] のデフォルトのログフォーマッタクラスです。

##  Instance Methods

### def call(severity, time, progname, message) -> String

引数を元にフォーマットした文字列を返します。

ライブラリ内部で使用します。
