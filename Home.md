# 日本語化の方法
### 1.日本語化ツールをダウンロードします。
http://kwknkwkn.hatenablog.jp/entry/2018/02/18/211604

バージョンはどちらでも構いません。

### 2.zipファイルの内容を、SteamのNorthgardインストールフォルダに解凍します。

例)C:\steam\steamapps\common\Northgard\localize

### 3.res.pakのバックアップ
日本語化ツールでは、SteamのNorthgardインストールフォルダに含まれるres.pakを書き換えます。

そのため、事前にres.pakをコピーし、res.bakと名前を付けてバックアップを保存してください。

例)C:\steam\steamapps\common\Northgard\res.bak

### 4.翻訳ファイルのダウンロード
本GitHubで最新の翻訳ファイルをダウンロードします。

例)20190316_lang.zip

### 5.翻訳ファイルを解凍し、対象ファイルを日本語化ツールのlangフォルダに上書き保存します。
例)C:\Steam\steamapps\common\Northgard\localize\import\extra\lang

・対象ファイル

export_zh.xml

texts_zh.xml

### 6.日本語化ツールの実行
localize.batを実行します。実行が成功すると、res.pakの更新日時が更新されます。

### 7.Northgard起動
Northgardを起動し、Options>Languageから中国語を選んでください。

起動メニューが日本語になっていれば成功です。


以上
