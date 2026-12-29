---
library:
#%since 3.4
  - rdoc/code_object/top_level
#%else
  - rdoc/top_level
#%end
---
# class RDoc::TopLevel < RDoc::Context

最上位のコンテキスト(ソースファイル)を表現するクラスです。

## Class Methods

### def RDoc::TopLevel.new(absolute_name, relative_name = absolute_name) -> RDoc::TopLevel

自身を初期化します。

- **param** `absolute_name` -- ファイルの絶対パスを文字列で指定します。

- **param** `relative_name` -- ソースディレクトリからの相対パスを文字列で指定します。省略した場合は `absolute_name` と同じです。

## Instance Methods

### def add_class_or_module(mod, self_hash, all_hash) -> RDoc::NormalClass | RDoc::SingleClass | RDoc::NormalModule

クラス、モジュール `mod` を self の子として追加し、`mod` を返します。

- **param** `mod` -- 追加する [c:RDoc::NormalClass]、[c:RDoc::SingleClass]、[c:RDoc::NormalModule] オブジェクトを指定します。

- **param** `self_hash` -- self が持つクラスまたはモジュールの [c:Hash] オブジェクト(`classes_hash` または `modules_hash`)を指定します。`mod` の名前をキーにして登録します。

- **param** `all_hash` -- すべてのクラスまたはモジュールを登録する [c:Hash] オブジェクト(`RDoc::Store` の `classes_hash` または `modules_hash`)を指定します。`mod` の完全な名前をキーにして登録します。

`RDoc::CodeObject#done_documenting` が true を返す場合、`self_hash` と `all_hash` への登録は行いません。

### def find_local_symbol(name) -> RDoc::NormalClass | RDoc::SingleClass | RDoc::NormalModule | RDoc::AnyMethod | RDoc::Alias | RDoc::Attr | RDoc::Constant

クラス、モジュール、メソッド、定数、属性、alias、ファイルから name で指定したものを返します。見つからなかった場合は nil を返します。

### def find_module_named(name) -> RDoc::NormalModule

RDoc が収集したクラスの内、name で指定した名前のモジュールを返します。
見つからなかった場合は nil を返します。

- **param** `name` -- モジュール名を文字列で指定します。

### def full_name -> String

自身が管理するファイルの名前を返します。

#%until 4.0
### def file_stat -> File::Stat

自身が管理するファイルに関する [c:File::Stat] オブジェクトを返します。

### def file_stat=(val)

自身が管理するファイルに関する [c:File::Stat] オブジェクトを設定します。

- **param** `val` -- [c:File::Stat] オブジェクトを指定します。

#%end

### def display? -> bool
{: since="1.9.3"}

`self` が管理するファイルがテキストファイルであり、かつドキュメントとして表示すべきものである場合に true を返します。
テキストファイルでない場合は false を返します。

#%until 4.0
### def last_modified -> Time | nil
{: since="1.9.2"}

`self` が管理するファイルの最終更新日時を返します。取得できなかった場合は nil を返します。

- **SEE** [m:RDoc::TopLevel#file_stat]

#%end

