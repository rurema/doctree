---
library: _builtin
since: "1.9.1"
---
# module GC::Profiler

GC の起動回数や起動したタイミング、処理時間などの GC に関するプロファイル情報や、ヒープ全体のサイズ、ヒープ内での使用サイズやヒープ内に存在するオブジェクトの個数といった情報を扱うモジュールです。

- **SEE** [c:GC]

## Singleton Methods

### def GC::Profiler.enabled? -> bool

GC のプロファイラを起動中であれば true、停止中であれば false を返します。

```ruby title="例"
p GC::Profiler.enabled? # => false
GC::Profiler.enable
p GC::Profiler.enabled? # => true
GC::Profiler.disable
p GC::Profiler.enabled? # => false
```

- **SEE** [m:GC::Profiler.enable], [m:GC::Profiler.disable]

### def GC::Profiler.enable -> nil

GC のプロファイラを起動します。

このメソッドを呼び出してから GC が発生すると、
GC についてプロファイル情報を取得します。

```ruby title="例"
GC::Profiler.enable
p GC::Profiler.enabled? # => true
```

- **SEE** [m:GC::Profiler.disable], [m:GC::Profiler.enabled?]

### def GC::Profiler.disable -> nil

GC のプロファイラを停止します。

```ruby title="例"
GC::Profiler.disable
p GC::Profiler.enabled? # => false
```

このメソッドでは、蓄積したプロファイル情報は破棄しません。
破棄したい場合は [m:GC::Profiler.clear] を呼び出してください。

- **SEE** [m:GC::Profiler.enable], [m:GC::Profiler.enabled?]

### def GC::Profiler.clear -> nil

蓄積している GC のプロファイル情報をすべて削除します。

```ruby title="例"
GC::Profiler.enable
GC.start
GC.start
p GC::Profiler.report # => 2 回分の GC のプロファイル情報出力する。
GC::Profiler.clear
GC.start
p GC::Profiler.report # => 1 回分の GC のプロファイル情報出力する。
```

### def GC::Profiler.result -> String

GC のプロファイル情報をフォーマットし、文字列として返します。

プロファイル情報は、GC の発生ごとに集計します。
以下は、5 回 GC が発生した場合の実行例です。

```console
$ ruby -e "GC::Profiler.enable; a = Array.new(100000){ 'aa' }; puts GC::Profiler.result"
GC 5 invokes.
Index    Invoke Time(sec)       Use Size(byte)     Total Size(byte)         Total Object                    GC Time(ms)
    1               0.012               165600               212940                10647         0.00000000000000000000
    2               0.016               343700               360360                18018         0.00000000000000014129
    3               0.024               605620               622440                31122         0.00000000000000008843
    4               0.028              1080280              1097460                54873         0.40010000000000001119
    5               0.044              1931420              1949220                97461         0.40009999999999984466
```

各項目の意味を以下に示します。

- **`GC invokes`**:
  GC の起動回数
- **`Invoke Time`**:
  Ruby が起動してから GC が起動するまでに経過した時間
- **`Use Size`**:
  ヒープ内での使用サイズ
- **`Total Size`**:
  ヒープ全体のサイズ
- **`Total Object`**:
  ヒープ内に存在するオブジェクトの個数
- **`GC Time`**:
  GC の処理時間

- **SEE** [m:GC::Profiler.report]

### def GC::Profiler.report(out = $stdout) -> nil

[m:GC::Profiler.result] の結果を out に出力します。

- **param** `out` -- 結果の出力先を指定します。デフォルトは $stdout です。

```ruby title="例"
GC::Profiler.enable
GC.start
GC::Profiler.report

# => GC 4 invokes.
# Index    Invoke Time(sec)       Use Size(byte)     Total Size(byte)         Total Object                    GC Time(ms)
#     1               0.019               303720              1269840                31746         1.25899999999999967493
```

- **SEE** [m:GC::Profiler.result]

### def GC::Profiler.total_time -> Float

GC のプロファイル情報から GC の総計時間を計算し、msec 単位で返します。

```ruby title="例"
GC::Profiler.enable
GC.start
p GC::Profiler.total_time # => 0.0011530000000000012
```

#%since 4.1
### def GC::Profiler.raw_data(limit: nil, since: nil) -> [Hash, ...] | nil
#%else
### def GC::Profiler.raw_data -> [Hash, ...] | nil
#%end

GC のプロファイル情報を GC の発生ごとに [c:Hash] の配列
(:GC_INVOKE_TIME が早いもの順)で返します。[c:GC::Profiler] が有効になっていない場合は nil を返します。
#%since 4.1

- **param** `limit` -- 返すレコード数の上限を整数で指定します。新しいものから最大この件数を返します。nil の場合は制限しません。
- **param** `since` -- `:GC_SEQUENCE` の値を指定します。`:GC_SEQUENCE` がこの値より大きいレコードだけを返します。時刻ではありません。nil の場合は絞り込みません。
- **raise** `ArgumentError` -- `limit` か `since` に負の整数を指定した場合に発生します。
#%end

```text title="例"
GC::Profiler.enable
GC.start
GC::Profiler.raw_data
# => [
  {
#%since 4.1
     GC_SEQUENCE: 0,
     GC_TIME: 0.0026633840000000186,
     GC_INVOKE_TIME: 0.081058587,
     GC_WALL_TIME: 0.002662668,
     GC_INVOKE_WALL_TIME: 0.60157564,
     GC_PAUSE_TIME: 0.002692845,
     GC_STOP_TIME: 1.182e-06,
     GC_STW_TIME: 0.002691663,
     GC_MARK_WALL_TIME: 0.00249923,
     GC_SWEEP_WALL_TIME: 0.000139292,
     GC_COMPACT_WALL_TIME: 0.0,
     HEAP_USE_SIZE: 891616,
     HEAP_TOTAL_SIZE: 2485456,
     HEAP_TOTAL_OBJECTS: 39368,
     GC_IS_MARKED: true
#%end
#%version 3.4...4.1
     GC_TIME: 1.3000000000000858e-05,
     GC_INVOKE_TIME: 0.010634999999999999,
     HEAP_USE_SIZE: 289640,
     HEAP_TOTAL_SIZE: 588960,
     HEAP_TOTAL_OBJECTS: 14724,
     GC_IS_MARKED: false
#%end
#%until 3.4
     :GC_TIME=>1.3000000000000858e-05,
     :GC_INVOKE_TIME=>0.010634999999999999,
     :HEAP_USE_SIZE=>289640,
     :HEAP_TOTAL_SIZE=>588960,
     :HEAP_TOTAL_OBJECTS=>14724,
     :GC_IS_MARKED=>false
#%end
  },
  # ...
]
```

各項目の意味を以下に示します。

- **`:GC_TIME`**:

  GC の処理時間(秒)

- **`:GC_INVOKE_TIME`**:

  Ruby が起動してから GC が起動するまでに経過した時間(秒)

- **`:HEAP_USE_SIZE`**:

  ヒープ内での使用サイズ(バイト)

- **`:HEAP_TOTAL_SIZE`**:

  ヒープ全体のサイズ(バイト)

- **`:HEAP_TOTAL_OBJECTS`**:

  ヒープ内に存在するオブジェクトの個数

- **`:GC_IS_MARKED`**:

  GC がマークフェイズかどうか

#%since 4.1
Ruby 4.1 では以下のキーが追加されました。`WALL` を含むキーと `:GC_PAUSE_TIME`・`:GC_STOP_TIME`・`:GC_STW_TIME` は、CPU 時間ではなく実時間です。

- **`:GC_SEQUENCE`**:

  プロファイルレコードごとの通し番号。GC のたびに増えます

- **`:GC_WALL_TIME`**:

  `:GC_TIME` に対応する GC の処理時間(秒)

- **`:GC_INVOKE_WALL_TIME`**:

  Ruby が起動してから GC が起動するまでに経過した時間(秒)

- **`:GC_PAUSE_TIME`**:

  この GC によってプログラムの実行が止まっていた時間(秒)。`:GC_STOP_TIME` と `:GC_STW_TIME` の和です

- **`:GC_STOP_TIME`**:

  他の [c:Ractor] を停止させるのにかかった時間(秒)

- **`:GC_STW_TIME`**:

  他の [c:Ractor] が停止してから GC を抜けるまでの時間(秒)

- **`:GC_MARK_WALL_TIME`**:

  マークにかかった時間(秒)

- **`:GC_SWEEP_WALL_TIME`**:

  スイープにかかった時間(秒)。コンパクションの時間は含みません

- **`:GC_COMPACT_WALL_TIME`**:

  コンパクションにかかった時間(秒)。コンパクションをしなかった場合は 0.0 です

#%end
また、GC_PROFILE_MORE_DETAIL を有効にして Ruby をビルドした場合、以下のキーも参照できます。

- :GC_MARK_TIME
- :GC_SWEEP_TIME
- :ALLOCATE_INCREASE
- :ALLOCATE_LIMIT
- :HEAP_USE_SLOTS
- :HEAP_LIVE_OBJECTS
- :HEAP_FREE_OBJECTS
- :HAVE_FINALIZE

#%since 4.1
- **SEE** [m:GC::Profiler.report], [m:GC::Profiler.result], [m:GC::Profiler.configure]
#%else
- **SEE** [m:GC::Profiler.report], [m:GC::Profiler.result]
#%end

#%since 4.1
### def GC::Profiler.configure(max_records: 4096) -> nil

[m:GC::Profiler.raw_data] が保持する生のプロファイルレコードの最大件数を設定します。

プロファイラは `max_records` で指定した件数までのレコードをリング状のバッファに
保持します。バッファが満杯になると、新しい GC のレコードが最も古いレコードを
上書きします。デフォルトの上限は 4096 件です。

`nil` を指定すると、件数を無制限に保持していた従来の挙動に戻ります。

`max_records` を変更すると、既存のプロファイルデータは削除されます。このメソッドは
プロファイラの有効・無効を切り替えません。切り替えには [m:GC::Profiler.enable] と
[m:GC::Profiler.disable] を使ってください。

- **param** `max_records` -- 保持するレコード数の上限を整数または `nil` で指定します。

- **raise** `ArgumentError` -- `max_records` に 0 以下の整数を指定した場合に発生します。

```ruby title="例"
# 保持件数を無制限に戻す(従来の挙動)
GC::Profiler.configure(max_records: nil)
```

- **SEE** [m:GC::Profiler.raw_data]
- **SEE** [m:GC::Profiler.clear]

#%end

