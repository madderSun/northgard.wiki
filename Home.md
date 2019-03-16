# 日本語化の方法
### 1.日本語化ツールをダウンロードします。
http://kwknkwkn.hatenablog.jp/entry/2018/02/18/211604<br>
バージョンはどちらでも構いません。<br>
<br>
### 2.zipファイルの内容を、SteamのNorthgardインストールフォルダに解凍します。
例)C:\steam\steamapps\common\Northgard\localize<br>
<br>
### 3.res.pakのバックアップ
日本語化ツールでは、SteamのNorthgardインストールフォルダに含まれるres.pakを書き換えます。<br>
そのため、事前にres.pakをコピーし、res.bakと名前を付けてバックアップを保存してください。<br>
例)C:\steam\steamapps\common\Northgard\res.bak<br>
<br>
### 4.翻訳ファイルのダウンロード
本GitHubのcodeから最新の翻訳ファイルをダウンロードします。<br>
例)20190316_lang.zip<br>
<br>
### 5.翻訳ファイルを解凍し、対象ファイルを日本語化ツールのlangフォルダに上書き保存します。
例)C:\Steam\steamapps\common\Northgard\localize\import\extra\lang<br>
<br>
・対象ファイル<br>
export_zh.xml<br>
texts_zh.xml<br>
<br>
### 6.日本語化ツールの実行
localize.batを実行します。実行が成功すると、res.pakの更新日時が更新されます。<br>
<br>
### 7.Northgard起動
Northgardを起動し、Options>Languageから中国語を選んでください。<br>
起動メニューが日本語になっていれば成功です。<br>
<br>
以上