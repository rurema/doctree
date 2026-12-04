---
type: library
require:
  - rubygems
  - rubygems/version
  - rubygems/requirement
  - rubygems/platform
---
Gem パッケージのメタデータを扱うためのライブラリです。

通常 gemspec ファイルや Rakefile でメタデータを定義します。

```ruby title="例"
spec = Gem::Specification.new do |s|
  s.name = 'rfoo'
  s.version = '1.0'
  s.summary = 'Example gem specification'
  # ...
end
```

#%# @see

# class Gem::Specification

Gem パッケージのメタデータを扱うためのクラスです。

## Instance Methods

### def _dump -> String

重要なインスタンス変数のみを [m:Marshal?.dump] します。

- **SEE** [m:Marshal?.dump]

### def add_bindir(executables) -> Array | nil

実行コマンドの格納場所を返します。

- **param** `executables` -- 実行コマンド名を格納した配列を指定します。

### def add_development_dependency(gem, *requirements) -> [Gem::Dependency]

この gem の DEVELOPMENT 依存性を追加します。
この gem の開発時に必要となる gem を指定します。

```ruby
gem "rack", "~> 1.6", ">= 1.6.12"
```

- **param** `gem` -- 依存する gem の名前か [c:Gem::Dependency] のインスタンスを指定します。

- **param** `requirements` -- バージョンの必要条件を 0 個以上指定します。デフォルトは ">= 0" です。

- **SEE** [m:Gem::Specification#add_runtime_dependency], [c:Gem::Dependency]

### def add_dependency(gem, *requirements) -> [Gem::Dependency]
### def add_runtime_dependency(gem, *requirements) -> [Gem::Dependency]

この gem の RUNTIME 依存性を追加します。
実行時に必要となる gem を指定します。

```ruby
# https://github.com/rurema/bitclust/blob/v1.2.3/bitclust-core.gemspec#L25
s.add_runtime_dependency "progressbar", ">= 1.9.0", "< 2.0"
```

- **param** `gem` -- 依存する gem の名前か [c:Gem::Dependency] のインスタンスを指定します。

- **param** `requirements` -- バージョンの必要条件を 0 個以上指定します。デフォルトは ">= 0" です。

- **SEE** [m:Gem::Specification#add_development_dependency], [c:Gem::Dependency]

### def author -> String

作成者の名前を返します。

### def author=(name)

作成者の名前をセットします。

### def authors -> Array

作成者の名前の配列を返します。

### def authors=(names)

作成者の名前の配列をセットします。

### def autorequire -> String

非推奨の属性です。

### def autorequire=(lib)

非推奨の属性です。

### def bindir -> String

実行ファイルを格納するディレクトリを返します。

### def bindir=(dir)

実行ファイルを格納するディレクトリをセットします。

- **param** `dir` -- 実行ファイルを格納するディレクトリを指定します。デフォルトは "bin" です。

### def cert_chain -> Array
#%todo

### def cert_chain=(arr)
#%todo

- **param** `arr` -- デフォルトは空の配列です。

### def date -> Time

日付を返します。

### def date=(date)

- **param** `date` -- 日付をセットします。デフォルトは今日です。

#%until 4.0
### def default_executable -> String | nil

Gem パッケージ内で gem コマンド経由で実行するファイルを返します。

### def default_executable=(executable)

Gem パッケージ内で gem コマンド経由で実行するファイルをセットします。

- **param** `executable` -- 実行ファイルを指定します。

#%end
### def dependencies -> Array

依存している Gem のリストを返します。

- **SEE** [c:Gem::Dependency]

### def dependent_gems -> Array

この Gem に依存している全ての Gem の情報のリストを返します。

それぞれのエントリは配列になっており、各要素は以下のようになっています。

0. [c:Gem::Specification]
1. [c:Gem::Dependency]
2. [c:Gem::Specification] の配列

### def description -> String

Gem パッケージの説明を返します。

### def description=(desc)

Gem パッケージの説明をセットします。

- **param** `desc` -- パッケージの詳細を説明する文章を指定します。

### def development_dependencies -> Array

この Gem が依存している Gem のリストを返します。

### def email -> String

メールアドレスを返します。

### def email=(email)

メールアドレスをセットします。

- **param** `email` -- メールアドレスを指定します。

### def executable -> String

実行可能ファイル名を返します。

### def executable=(executable)

実行可能ファイル名をセットします。

- **param** `executable` -- 実行可能ファイル名を指定します。

### def executables -> [String]

実行可能ファイル名のリストを返します。

### def executables=(executables)

実行可能ファイル名のリストをセットします。

- **param** `executables` -- 実行可能ファイル名のリストを指定します。

### def extensions -> [String]

拡張ライブラリをコンパイルするために必要な extconf.rb 形式のファイルのリストを返します。

### def extensions=(paths)

拡張ライブラリをコンパイルするために必要な extconf.rb 形式のファイルのリストをセットします。

- **param** `paths` -- 拡張ライブラリをコンパイルするために必要な extconf.rb 形式のファイルのリストを指定します。

### def extra_rdoc_files -> [String]

RDoc でドキュメントを作成する際に使用する特別なファイルのリストを返します。

### def extra_rdoc_files=(paths)

RDoc でドキュメントを作成する際に使用する特別なファイルのリストをセットします。

- **param** `paths` -- RDoc でドキュメントを作成する際に使用する特別なファイルのリストを指定します。

### def file_name -> String

生成される Gem パッケージの名前を返します。

### def files -> [String]

この Gem パッケージに含まれるファイル名の配列を返します。

### def files=(files)

この Gem パッケージに含まれるファイル名の配列をセットします。

- **param** `files` -- この Gem パッケージに含まれるファイル名の配列を指定します。

### def full_gem_path -> String

この Gem パッケージへのフルパスを返します。

### def full_name -> String

この Gem パッケージのバージョンを含む完全な名前 (name-version) を返します。

プラットフォームの情報が指定されている場合は、それも含みます (name-version-platform)。

#%until 4.0
### def has_rdoc -> bool

真の場合は RDoc を生成しません。偽の場合は RDoc を生成します。

### def has_rdoc=(flag)

RDoc を生成するかどうかをセットします。デフォルトは偽です。

### def has_rdoc? -> bool

真の場合は RDoc を生成しません。偽の場合は RDoc を生成します。

- **SEE** [m:Gem::Specification#has_rdoc]

#%end
### def has_test_suite? -> bool

このメソッドは非推奨です。 [m:Gem::Specification#has_unit_tests?] を使用してください。

### def has_unit_tests? -> bool

この Gem パッケージがユニットテストを含むかどうか返します。

真の場合はユニットテストを含みます。そうでない場合は偽を返します。

### def homepage -> String

この Gem パッケージを作成しているプロジェクトか作成者のウェブサイトの URI を返します。

### def homepage=(uri)

この Gem パッケージを作成しているプロジェクトか作成者のウェブサイトの URI をセットします。

- **param** `uri` -- この Gem パッケージを作成しているプロジェクトか作成者のウェブサイトの URI を指定します。

### def lib_files -> [String]

この Gem パッケージに含まれているファイルのうち [m:Gem::Specification#require_paths]
以下にあるファイルのリストを返します。

### def loaded_from -> String

この Gem パッケージの gemspec がある場所を返します。

この属性は永続化されません。

### def loaded_from=(path)

この Gem パッケージの gemspec がある場所をセットします。

- **param** `path` -- この Gem パッケージの gemspec がある場所を指定します。

#%until 3.4
### def mark_version -> String

RubyGems のバージョンを内部にセットします。

#%end
### def name -> String

この Gem パッケージの名前を返します。

### def name=(name)

この Gem パッケージの名前をセットします。

- **param** `name` -- この Gem パッケージの名前を指定します。

### def normalize -> [String]

この Gem パッケージの含まれるファイルリストから重複を取り除きます。

### def original_name -> String

このメソッドは後方互換性のために残されています。

- **SEE** [m:Gem::Specification#full_name]

### def original_platform -> String

この属性は古いバージョンの Gem パッケージをアンインストールするために残されています。

### def original_platform=(platform)

この属性は古いバージョンの Gem パッケージをアンインストールするために残されています。

- **param** `platform` -- プラットフォームを指定します。

### def platform -> String

この Gem パッケージを使用できるプラットフォームを返します。

### def platform=(platform)

この Gem パッケージを使用できるプラットフォームをセットします。

- **param** `platform` -- この Gem パッケージを使用できるプラットフォームを指定します。
       デフォルトは [m:Gem::Platform::RUBY] です。

- **SEE** [m:Gem::Platform::RUBY]

### def post_install_message -> String

インストール完了後に表示するメッセージを返します。

### def post_install_message=(message)

インストール完了後に表示するメッセージをセットします。

- **param** `message` -- メッセージを指定します。

### def rdoc_options -> [String]

API ドキュメントを生成するときに rdoc コマンドに与えるオプションを返します。

### def rdoc_options=(options)

API ドキュメントを生成するときに rdoc コマンドに与えるオプションをセットします。

- **param** `options` -- API ドキュメントを生成するときに rdoc コマンドに与えるオプションを指定します。

### def require_path -> String

[m:Gem::Specification#require_paths] の単数バージョンです。

- **SEE** [m:Gem::Specification#require_paths]

### def require_path=(path)

[m:Gem::Specification#require_paths=] の単数バージョンです。

- **param** `path` -- この Gem パッケージを使用した際に require するファイルが置かれているディレクトリを指定します。

- **SEE** [m:Gem::Specification#require_paths=]

### def require_paths -> [String]

この Gem パッケージを使用した際に require するファイルが置かれているディレクトリのリストを返します。

### def require_paths=(paths)

この Gem パッケージを使用した際に require するファイルが置かれているディレクトリのリストをセットします。

- **param** `paths` -- この Gem パッケージを使用した際に require するファイルが置かれているディレクトリのリストを指定します。

### def required_ruby_version -> Gem::Requirement

この Gem パッケージを動作させるのに必要な Ruby のバージョンを返します。

### def required_ruby_version=(requirement)

この Gem パッケージを動作させるのに必要な Ruby のバージョンをセットします。

- **param** `requirement` -- [m:Gem::Requirement.create] が受け付ける形式のオブジェクトを指定します。

- **SEE** [c:Gem::Requirement]

### def required_rubygems_version -> Gem::Requirement

この Gem パッケージを動作させるのに必要な RubyGems のバージョンを返します。

### def required_rubygems_version=(requirement)

この Gem パッケージを動作させるのに必要な RubyGems のバージョンをセットします。

- **param** `requirement` -- [m:Gem::Requirement.create] が受け付ける形式のオブジェクトを指定します。

- **SEE** [c:Gem::Requirement]

### def requirements -> Array

この Gem パッケージを動作させるのに必要な条件を返します。
これはユーザのためのシンプルな情報です。

### def requirements=(informations)

この Gem パッケージを動作させるのに必要な条件をセットします。
これはユーザのためのシンプルな情報をセットします。

- **param** `informations` -- 情報を文字列の配列で指定します。

### def rubygems_version -> String

この Gem パッケージを作成した RubyGems のバージョンを返します。

### def rubygems_version=(version)

この Gem パッケージを作成した RubyGems のバージョンをセットします。
この属性は Gem パッケージが作成された時に自動的にセットされます。

- **param** `version` -- RubyGems のバージョンを指定します。

### def runtime_dependencies -> Array

この Gem パッケージが依存している Gem パッケージのリストを返します。

### def satisfies_requirement?(dependency) -> bool

この Gem パッケージが与えられた依存関係を満たすかどうかを返します。

依存関係を満たす場合は真を返します。そうでない場合は偽を返します。

- **param** `dependency` -- チェックしたい依存関係を指定します。

- **SEE** [c:Gem::Dependency]

### def signing_key -> String

この Gem パッケージの署名に使用するキーを返します。

### def signing_key=(key)

この Gem パッケージの署名に使用するキーをセットします。

- **param** `key` -- 署名に使用するキーを指定します。

### def specification_version -> Integer

この Gem パッケージに用いられている gemspec のバージョンを返します。

### def specification_version=(version)

この Gem パッケージに用いられている gemspec のバージョンをセットします。

- **param** `version` -- gemspec のバージョンを指定します。

- **SEE** [m:Gem::Specification::SPECIFICATION_VERSION_HISTORY]

### def summary -> String

この Gem パッケージの短い説明を返します。

### def summary=(summary)

この Gem パッケージの短い説明をセットします。

- **param** `summary` -- 短い説明を指定します。

### def test_file -> String

[m:Gem::Specification#test_files] の単数バージョンです。

### def test_file=(file)

[m:Gem::Specification#test_files=] の単数バージョンです。

### def test_files -> [String]

ユニットテストのファイルのリストを返します。

### def test_files=(files)

ユニットテストのファイルのリストをセットします。

- **param** `files` -- ユニットテストのファイルのリストを指定します。

### def to_ruby -> String

自身を再現するための Ruby スクリプトを文字列で返します。

省略されている値はデフォルト値が使用されます。

### def validate -> bool

必須属性のチェックと自身の基本的な正当性チェックを行います。

チェックにパスした場合は常に true を返します。そうでない場合は例外が発生します。

- **raise** `Gem::InvalidSpecificationException` -- チェックにパスしなかった場合に発生します。

### def version -> Gem::Version

この Gem パッケージのバージョンを返します。

### def version=(version)

この Gem パッケージのバージョンをセットします。

- **param** `version` -- バージョンを文字列か [c:Gem::Version] のインスタンスで指定します。

### def yaml_initialize
#%todo

### def activate -> bool
{: since="1.9.3"}

`self` を activate します。

`self` を「ロード済みの仕様書」として登録し、[m:Gem::Specification#require_paths]
を `$LOAD_PATH` に追加します。

同じ名前の gem が既に activate 済みの場合、バージョンが `self` と同じであれば
何もせず `false` を返します。バージョンが異なる場合は例外が発生します。
まだ同じ名前の gem が activate されていない場合は、依存関係の競合が無いことを
確認したうえで activate を行い `true` を返します。

- **return** -- activate を行った場合は `true` を、同じバージョンで既に
           activate 済みだった場合は `false` を返します。
- **raise** `Gem::LoadError` -- `self` とは異なるバージョンの同名の gem が既に activate 済みの場合に発生します。
- **raise** `Gem::ConflictError` -- 依存関係の競合がある場合に発生します。

- **SEE** [m:Gem::Specification#activated?]

### def activated? -> bool
{: since="1.9.3"}

`self` が activate 済みであれば true を返します。

この属性は永続化されません。

- **SEE** [m:Gem::Specification#activate]

### def base_dir -> String
{: since="1.9.3"}

gem をインストールするベースディレクトリのフルパスを返します。

例えば `/usr/local/lib/ruby/gems/3.4` のようなパスです。
[m:Gem::Specification#loaded_from] が設定されていない場合は [m:Gem?.dir] を返します。

- **SEE** [m:Gem::Specification#loaded_from], [m:Gem?.dir]

### def bin_dir -> String
{: since="1.9.3"}

インストールされた gem の実行ファイル格納ディレクトリへのフルパスを返します。

[m:Gem::Specification#bindir] とは異なり、こちらはフルパスを返します。

- **SEE** [m:Gem::Specification#bindir]

### def bin_file(name) -> String
{: since="1.9.3"}

この gem に含まれる実行可能ファイル `name` へのフルパスを返します。

- **param** `name` -- 実行可能ファイル名を指定します。

- **SEE** [m:Gem::Specification#bin_dir]

### def build_args -> [String]
{: since="2.0.0"}

この gem をインストールした際に使われたビルド引数を返します。

ビルド情報を保存したファイルが存在しない場合は空の配列を返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.build_args   # => []
```

### def cache_dir -> String
{: since="1.9.3"}

この spec のキャッシュされた gem ファイルを格納するディレクトリへのフルパスを返します。

- **SEE** [m:Gem::Specification#cache_file]

### def cache_file -> String
{: since="1.9.3"}

この spec のキャッシュされた gem ファイルへのフルパスを返します。

- **SEE** [m:Gem::Specification#cache_dir]

### def conflicts -> {Gem::Specification => [object]}
{: since="1.9.3"}

現在ロードされている仕様書との間で発生しうる依存関係の競合を返します。

キーが競合する [c:Gem::Specification]、値がその競合の原因となった依存関係
([c:Gem::Dependency] や [c:Gem::Requirement])の配列であるハッシュを返します。
競合が無い場合は空のハッシュを返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.conflicts   # => {}
```

- **SEE** [m:Gem::Specification#has_conflicts?]

#%since 4.1
### def content_address -> String | nil

この gem の content address(gem ファイルの内容の SHA-256 ダイジェストの先頭部分)を返します。

content-addressable な gem では、ファイル名やインストール先の名前でプラットフォームの代わりに使われます(例: `example-1.0-78be552b` の `78be552b`)。
content-addressable でない gem では nil を返します。
content address は小文字の 16 進数 8 文字以上 64 文字以下の文字列です。

- **SEE** [m:Gem::Specification#content_address=], [m:Gem::Package.build]

### def content_address=(address)

この gem の content address を設定します。

- **param** `address` -- content address を小文字の 16 進数の文字列で指定します。content-addressable でない gem では nil を指定します。

- **SEE** [m:Gem::Specification#content_address]

#%end
### def dependent_specs -> [Gem::Specification]
{: since="1.9.3"}

`self` の RUNTIME 依存性を満たす仕様書をまとめて返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.dependent_specs   # => []
```

- **SEE** [m:Gem::Specification#dependencies], [m:Gem::Specification#runtime_dependencies]

### def doc_dir(type = nil) -> String
{: since="1.9.3"}

この spec のドキュメント格納ディレクトリへのフルパスを返します。

`type` を指定した場合は、そのディレクトリの下の `type` という名前のディレクトリ
(例えば `"ri"`)へのパスを返します。

- **param** `type` -- ドキュメントの種類を表す文字列を指定します。省略した場合は
           ドキュメント格納ディレクトリ自体のパスを返します。

- **SEE** [m:Gem::Specification#ri_dir]

### def extension_dir -> String
{: since="2.1.0"}

この gem 専用の拡張ライブラリのインストール先ディレクトリへのフルパスを返します。

[m:Gem::Specification#extensions_dir] の下に作られる、
[m:Gem::Specification#full_name] という名前のディレクトリです。

- **SEE** [m:Gem::Specification#extensions_dir]

### def extensions_dir -> String
{: since="2.1.0"}

拡張ライブラリのインストール先として使われるディレクトリ(プラットフォームごとに
共有される)へのフルパスを返します。

- **SEE** [m:Gem::Specification#extension_dir]

### def gem_dir -> String
{: since="1.9.3"}

この spec の gem 本体が格納されているディレクトリへのフルパスを返します。

[m:Gem::Specification#full_gem_path] と同じ値を返します。

- **SEE** [m:Gem::Specification#full_gem_path], [m:Gem::Specification#gems_dir]

### def gems_dir -> String
{: since="1.9.3"}

この spec の [m:Gem::Specification#gem_dir] を含む、gem のインストール先
ディレクトリへのフルパスを返します。

- **SEE** [m:Gem::Specification#gem_dir]

### def has_conflicts? -> bool
{: since="2.3.0"}

現在ロードされている仕様書との間で発生しうる依存関係の競合があれば true を返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.has_conflicts?   # => false
```

- **SEE** [m:Gem::Specification#conflicts]

### def license -> String
{: since="1.9.2"}

[m:Gem::Specification#licenses] の最初の要素を返します。

- **SEE** [m:Gem::Specification#licenses]

### def license=(o)
{: since="1.9.2"}

この gem のライセンスをセットします。

SPDX ライセンス識別子を 1 つ指定します。複数のライセンスが適用される gem の場合は
[m:Gem::Specification#licenses=] を使ってください。

- **param** `o` -- ライセンスを表す SPDX ライセンス識別子の文字列を指定します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
spec.license = "MIT"
p spec.license    # => "MIT"
```

- **SEE** [m:Gem::Specification#licenses=]

### def licenses -> [String]
{: since="1.9.2"}

この gem のライセンスを表す SPDX ライセンス識別子の配列を返します。

- **SEE** [m:Gem::Specification#license]

### def licenses=(licenses)
{: since="1.9.2"}

この gem のライセンスをセットします。

複数のライセンスが適用される gem の場合は、[m:Gem::Specification#license=] とは
異なりこちらを使って各ライセンスを別々の要素として指定します。

- **param** `licenses` -- ライセンスを表す SPDX ライセンス識別子の文字列の配列を指定します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
spec.licenses = ["MIT", "GPL-2.0-only"]
p spec.licenses   # => ["MIT", "GPL-2.0-only"]
p spec.license    # => "MIT"
```

- **SEE** [m:Gem::Specification#license=]

### def metadata -> {String => String}
{: since="2.0.0"}

この gem のメタデータを返します。

- **SEE** [m:Gem::Specification#metadata=]

### def metadata=(metadata)
{: since="2.0.0"}

この gem のメタデータをセットします。

メタデータは gem の作者以外の利用者にも有用な追加情報です。
キーと値がともに文字列である [c:Hash] を指定します。キーは最大 128 バイト、
値は最大 1024 バイトまでで、全て UTF-8 文字列でなければなりません。
ホームページやリポジトリ、changelog、issue tracker などの URI を指定するのに使えます。

- **param** `metadata` -- キーと値がいずれも文字列の [c:Hash] を指定します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
spec.metadata = { "source_code_uri" => "https://example.com/rfoo" }
p spec.metadata["source_code_uri"]   # => "https://example.com/rfoo"
```

- **SEE** [m:Gem::Specification#metadata]

### def missing_extensions? -> bool
{: since="2.2.0"}

この spec に拡張ライブラリのビルドが必要なものが含まれていて、
かつまだビルドされていない場合に true を返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.missing_extensions?   # => false
```

### def name_tuple -> Gem::NameTuple
{: since="2.0.0"}

`self` を表す `Gem::NameTuple` を返します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.name_tuple         # => #<Gem::NameTuple rfoo, 1.0, ruby>
p spec.name_tuple.class   # => Gem::NameTuple
```

- **SEE** [m:Gem::Specification#full_name]

### def ri_dir -> String
{: since="1.9.3"}

この spec の ri 形式のドキュメントを格納するディレクトリへのフルパスを返します。

- **SEE** [m:Gem::Specification#doc_dir]

#%since 4.1
### def ruby_abi -> String | nil

この gem が対象とする Ruby の ABI を、[m:Gem::Specification#required_ruby_version] から求めて `"X.Y"` 形式の文字列で返します。

`required_ruby_version` が `~> X.Y.0` の形式の単一の条件である場合だけ ABI を求められます。
それ以外の場合は nil を返します。

- **SEE** [m:Gem::Specification#required_ruby_version], [m:Gem?.ruby_abi]

#%end
### def spec_dir -> String
{: since="1.9.3"}

この spec の gemspec ファイルが置かれているディレクトリへのフルパスを返します。

- **SEE** [m:Gem::Specification#spec_file]

### def spec_file -> String
{: since="1.9.3"}

この spec の gemspec ファイルへのフルパスを返します。

例えば `/usr/local/lib/ruby/gems/3.4/specifications/rfoo-1.0.gemspec` のような
パスです。

- **SEE** [m:Gem::Specification#spec_dir], [m:Gem::Specification#spec_name]

### def spec_name -> String
{: since="1.9.2"}

gemspec ファイルのデフォルトの名前を返します。

[m:Gem::Specification#file_name] も参照してください。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo"; s.version = "1.0" }
p spec.spec_name   # => "rfoo-1.0.gemspec"
```

- **SEE** [m:Gem::Specification#file_name], [m:Gem::Specification#spec_file]

### def stubbed? -> bool
{: since="2.1.0"}

常に false を返します。

`self` は既に完全にロードされた仕様書であり、スタブ(gemspec ファイルの内容を
遅延読み込みする軽量なオブジェクト)ではないためです。

- **SEE** [m:Gem::Specification.stubs]

### def to_spec -> self
{: since="2.1.0"}

`self` を返します。

- **SEE** [m:Gem::Specification#to_ruby]

## Singleton Methods

### def Gem::Specification._load(str) -> Gem::Specification

マーシャルされたデータをロードするためのメソッドです。

- **param** `str` -- マーシャルされたデータを指定します。

### def Gem::Specification.array_attributes -> Array

@@array_attributes の複製を返します。

- **SEE** [m:Object#dup]

### def Gem::Specification.attribute_names -> Array

属性名の配列を返します。

### def Gem::Specification.from_yaml(input) -> Gem::Specification

YAML ファイルから gemspec をロードします。

YAML ファイルから [c:Gem::Specification] をロードすると、通常の Ruby オブジェクトの初期化ルーチン (#initialize) を通りません。このメソッドは初期化ルーチンの一部を実行し、
gemspec のバージョンチェックも行います。

- **param** `input` -- 文字列か [c:IO] オブジェクトを指定します。

### def Gem::Specification.load(filename) -> Gem::Specification

gemspec ファイルをロードします。

- **param** `filename` -- gemspec のファイル名を指定します。

- **raise** `StandardError` -- gemspec ファイル内でこのメソッドを呼んでいる場合に発生します。

### def Gem::Specification.normalize_yaml_input(input) -> String

YAML 形式の gemspec を正しくフォーマットします。

- **param** `input` -- 文字列か [c:IO] オブジェクトを指定します。

### def Gem::Specification.required_attribute?(name) -> bool

必須属性であれば真を返します。

- **param** `name` -- 属性名を指定します。

### def Gem::Specification.required_attributes -> Array

必須属性のリストを返します。

### def Gem::Specification.stubs -> Array

インストールされている全ての Gem の情報を、Gem::StubSpecification（gemspec ファイルの内容を遅延読み込みする軽量なスタブオブジェクト）の配列として返します。

`Gem::Specification.list` とは異なり、gemspec ファイルの内容を実際に読み込まずにスタブを生成するため、高速に動作します。

```ruby title="例"
p Gem::Specification.stubs.first(3).map(&:class)
# => [Gem::StubSpecification, Gem::StubSpecification, Gem::StubSpecification]

p Gem::Specification.stubs.first.name
# => "abbrev"
```

- **SEE** [m:Gem::Specification.stubs_for]

### def Gem::Specification.stubs_for(name) -> Array

指定した名前を持つ Gem の Gem::StubSpecification の配列を返します。

[m:Gem::Specification.stubs] と同様、gemspec ファイルの内容を遅延読み込みするスタブオブジェクトを返すため高速に動作します。

- **param** `name` -- Gem の名前を文字列で指定します。

```ruby title="例"
p Gem::Specification.stubs_for("abbrev").map(&:name)
# => ["abbrev"]
```

- **SEE** [m:Gem::Specification.stubs]

#%since 3.2
### def Gem::Specification.add_spec(spec) -> ()

既知の仕様書の一覧に `spec` を追加します。

追加後、一覧はソートされた状態に保たれます。

- **param** `spec` -- 追加する [c:Gem::Specification] を指定します。

```ruby title="例"
spec = Gem::Specification.new { |s| s.name = "rfoo_unique_test"; s.version = "1.0" }
p Gem::Specification.all_names.include?("rfoo_unique_test-1.0")   # => false
Gem::Specification.add_spec(spec)
p Gem::Specification.all_names.include?("rfoo_unique_test-1.0")   # => true
Gem::Specification.remove_spec(spec)
p Gem::Specification.all_names.include?("rfoo_unique_test-1.0")   # => false
```

- **SEE** [m:Gem::Specification.remove_spec]

#%end
### def Gem::Specification.all -> [Gem::Specification]
{: since="1.9.3"}

既知の全ての仕様書を返します。

このメソッドの利用は推奨されません。`Gem::Specification` は `Enumerable` を
extend しているため、代わりに [m:Gem::Specification.each] などの
`Enumerable` のメソッドを使ってください。

- **SEE** [m:Gem::Specification.each]

### def Gem::Specification.all=(specs)
{: since="1.9.3"}

既知の仕様書の一覧を `specs` にセットします。

- **param** `specs` -- 仕様書の一覧として設定する [c:Gem::Specification] の配列を指定します。

- **SEE** [m:Gem::Specification.all]

### def Gem::Specification.all_names -> [String]
{: since="1.9.3"}

既知の全ての仕様書の [m:Gem::Specification#full_name] をソートした配列で返します。

### def Gem::Specification.dirs -> [String]
{: since="1.9.3"}

`Gem::Specification` が仕様書を探すディレクトリの一覧を返します。

- **SEE** [m:Gem::Specification.dirs=]

### def Gem::Specification.dirs=(dirs)
{: since="1.9.3"}

`Gem::Specification` が仕様書を探すディレクトリを `dirs` にセットします。

このメソッドを呼ぶと、既知の仕様書の一覧はリセットされます。

- **param** `dirs` -- 仕様書を探すディレクトリの配列を指定します。

- **SEE** [m:Gem::Specification.dirs], [m:Gem::Specification.reset]

### def Gem::Specification.each {|spec| ... } -> [Gem::Specification]
### def Gem::Specification.each               -> Enumerator
{: since="1.9.3"}

既知の仕様書 1 つ 1 つに対してブロックを評価します。

ブロックを省略した場合は `Enumerator` を返します。

- **SEE** [m:Gem::Specification.dirs=]

### def Gem::Specification.find_all_by_full_name(full_name) -> [Gem::Specification]
{: since="2.5.0"}

指定した `full_name` を持つ全ての仕様書を返します。

- **param** `full_name` -- 探す仕様書の [m:Gem::Specification#full_name] を文字列で指定します。

#%since 3.3
- **SEE** [m:Gem::Specification.find_by_full_name]
#%end

### def Gem::Specification.find_all_by_name(name, *requirements) -> [Gem::Specification]
{: since="1.9.3"}

指定した `name` と `requirements` にマッチする全ての仕様書を返します。

- **param** `name` -- 探す gem の名前を指定します。
- **param** `requirements` -- バージョンの必要条件を 0 個以上指定します。省略した場合は
           全てのバージョンにマッチします。

- **SEE** [m:Gem::Specification.find_by_name]

#%since 3.3
### def Gem::Specification.find_by_full_name(full_name) -> Gem::Specification | nil

指定した `full_name` にもっとも合致する仕様書を返します。

見つからなかった場合は nil を返します。

- **param** `full_name` -- 探す仕様書の [m:Gem::Specification#full_name] を文字列で指定します。

- **SEE** [m:Gem::Specification.find_all_by_full_name]

#%end
### def Gem::Specification.find_by_name(name, *requirements) -> Gem::Specification
{: since="1.9.3"}

指定した `name` と `requirements` にもっとも合致する仕様書を返します。

- **param** `name` -- 探す gem の名前を指定します。
- **param** `requirements` -- バージョンの必要条件を 0 個以上指定します。省略した場合は
           全てのバージョンにマッチします。
- **raise** `Gem::MissingSpecError` -- `name` を持つ gem が 1 つもインストールされていない場合に発生します。
- **raise** `Gem::MissingSpecVersionError` -- `name` を持つ gem はインストールされているものの、
           `requirements` を満たすバージョンが無い場合に発生します。

- **SEE** [m:Gem::Specification.find_all_by_name]

### def Gem::Specification.find_by_path(path) -> Gem::Specification | nil
{: since="1.9.3"}

指定した `path` にマッチするファイルを含む、もっとも合致する仕様書を返します。

見つからなかった場合は nil を返します。

- **param** `path` -- 探すファイルのパスを指定します。

- **SEE** [m:Gem::Specification.find_inactive_by_path]

### def Gem::Specification.find_inactive_by_path(path) -> Gem::Specification | nil
{: since="2.0.0"}

指定した `path` にマッチするファイルを含む仕様書のうち、まだ activate されて
いないものの中からもっとも合致するものを返します。

見つからなかった場合は nil を返します。

- **param** `path` -- 探すファイルのパスを指定します。

#%since 4.0
- **SEE** [m:Gem::Specification.find_by_path], [m:Gem::Specification#activated?], [m:Gem::Specification.find_unloaded_by_path]
#%else
- **SEE** [m:Gem::Specification.find_by_path], [m:Gem::Specification#activated?]
#%end

#%since 4.0
### def Gem::Specification.find_unloaded_by_path(path) -> Gem::Specification | nil
{: since="4.0.2"}

指定した `path` にマッチするファイルを含む仕様書のうち、同じ名前の gem がまだ読み込まれていないものの中からもっとも合致するものを返します。

[m:Gem::Specification.find_inactive_by_path] は activate されていない仕様書から探しますが、このメソッドは [m:Gem?.loaded_specs] に同じ名前の gem がある仕様書を除きます。

見つからなかった場合は nil を返します。

- **param** `path` -- 探すファイルのパスを指定します。

- **SEE** [m:Gem::Specification.find_inactive_by_path], [m:Gem::Specification.find_by_path]

#%end
### def Gem::Specification.latest_spec_for(name) -> Gem::Specification | nil

指定した `name` を持つ gem のうち、インストールされている最新の仕様書を返します。

見つからなかった場合は nil を返します。

- **param** `name` -- 探す gem の名前を指定します。

- **SEE** [m:Gem::Specification.latest_specs]

### def Gem::Specification.latest_specs(prerelease = false) -> [Gem::Specification]
{: since="1.9.3"}

インストールされている最新の仕様書の一覧を返します。

- **param** `prerelease` -- true を指定するとプレリリース版の仕様書も対象に含めます。

- **SEE** [m:Gem::Specification.latest_spec_for]

### def Gem::Specification.outdated -> [String]
{: since="1.9.3"}

古くなっているローカルの gem の名前の一覧を返します。

このメソッドはサーバへ問い合わせて仕様書を取得する必要があるため負荷が高い処理です。
最新のリモートバージョンも合わせて取得したい場合は
[m:Gem::Specification.outdated_and_latest_version] を使ってください。

- **SEE** [m:Gem::Specification.outdated_and_latest_version]

### def Gem::Specification.outdated_and_latest_version {|local_spec, latest_version| ... } -> nil
### def Gem::Specification.outdated_and_latest_version                                     -> Enumerator
{: since="2.1.0"}

古くなっているローカルの gem について、ローカルの仕様書と最新のリモートバージョンを
ブロックに渡して評価します。

サーバの索引に対して 1 つ 1 つのローカル gem を問い合わせるため、返るまでに時間が
かかることがあります。ブロックを省略した場合は `Enumerator` を返します。

- **SEE** [m:Gem::Specification.outdated]

#%since 3.2
### def Gem::Specification.remove_spec(spec) -> ()

既知の仕様書の一覧から `spec` を削除します。

- **param** `spec` -- 削除する [c:Gem::Specification] を指定します。

- **SEE** [m:Gem::Specification.add_spec]

#%end
### def Gem::Specification.reset -> ()
{: since="1.9.3"}

既知の仕様書の一覧をリセットします。

リセットの前後で、`Gem` に登録された reset 前後のフック
(`Gem.pre_reset_hooks`・`Gem.post_reset_hooks`)を実行します。

- **SEE** [m:Gem::Specification.dirs=]

## Constants

### const CURRENT_SPECIFICATION_VERSION -> 2

現在の gemspec のバージョンを表す定数です。

### const MARSHAL_FIELDS -> Hash
#%todo

### const NONEXISTENT_SPECIFICATION_VERSION -> -1

明確に指定されていない時の gemspec のバージョンを表します。

### const SPECIFICATION_VERSION_HISTORY -> Hash

gemspec ファイルのバージョンの歴史を表す定数です。

### const TODAY -> Time

本日の日付を返します。
