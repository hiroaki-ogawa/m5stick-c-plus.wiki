# 世界一簡単なM5StickCPlusの設定（にしたい）

分かりやすい設定記事
https://zenn.dev/kenken82/articles/d8537fde03e90e

[チュートリアル](https://docs.m5stack.com/en/quick_start/m5stickc_plus/m5stickc_plus_quick_start_with_uiflow)

[UIFlow ドキュメント](https://m5stack.github.io/UIFlow_doc/ja/) を参考

[M5StickC PlusのUI Flow公式ドキュメント](https://docs.m5stack.com/en/quick_start/m5stickc_plus/uiflow)

## 最初の設定

### Windowsにドライバーをインストールする
このリンク
https://ftdichip.com/drivers/vcp-drivers/
のページを少し下にクロールして、windows 64bit 用のドライバをダウンロードする

<img src="https://user-images.githubusercontent.com/4969482/177316106-dd8d8e81-ec7f-4326-81da-b54b5be1956c.png" width="50%" />

ダウンロードできたら、クリックして開いて、圧縮フォルダ⇒すべて展開で、ファイル展開する。
<img src="https://user-images.githubusercontent.com/4969482/177316510-5ea55ec1-b46e-4725-88af-0986f9612a8e.png" width="50%" />

展開場所を聞いてくるので（覚えておこう）、「展開E」をクリック

<img src="https://user-images.githubusercontent.com/4969482/177317097-8cc8d2f0-1482-41e2-9e6f-0dd75041e2dc.png" width="50%" />

展開されたフォルダが開くので、一旦そのままキープ。

<img src="https://user-images.githubusercontent.com/4969482/177317776-bf3caaa1-5b2c-493a-8d67-77a056e33581.png" width="50%" />

ここで、M5StickC PlusをPCに接続。最初からはいってる３Dの傾き表示のデモ画面が出る。

つづいて、Woindowsのメニュー画面から、コントールるパネルを開く

<img src="https://user-images.githubusercontent.com/4969482/177319814-80a8a810-d642-4180-809a-1bfbe914e862.png" width="50%" />
<img src="https://user-images.githubusercontent.com/4969482/177320031-9dc66352-7245-460a-acbc-f0a17ac4a8d5.png" width="50%" />

開いたら、右上の検索ボックスに「デバイス」といれて、表示されたデバイスマネージャを開く

<img src="https://user-images.githubusercontent.com/4969482/177320305-98c6050c-e886-47a5-8770-b67a32b63504.png" width="50%" />

デバイスマネージャーは以下のような感じ

<img src="https://user-images.githubusercontent.com/4969482/177320923-3218f321-e878-4f06-aefc-24be110274ae.png" width="50%" />

