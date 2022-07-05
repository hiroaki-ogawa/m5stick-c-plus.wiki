# 世界一簡単なM5StickCPlusの設定（にしたい）

分かりやすい設定記事
https://zenn.dev/kenken82/articles/d8537fde03e90e

[チュートリアル](https://docs.m5stack.com/en/quick_start/m5stickc_plus/m5stickc_plus_quick_start_with_uiflow)

[UIFlow ドキュメント](https://m5stack.github.io/UIFlow_doc/ja/) を参考

[M5StickC PlusのUI Flow公式ドキュメント](https://docs.m5stack.com/en/quick_start/m5stickc_plus/uiflow)

## 最初の設定

* [（その１）ドライバーのインストール](01-install-driver)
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

デバイスマネージャーは以下のような感じ。繋いだM5SticC Plusは「他のデバイス」に「USB Serial Port」として見えている。

<img src="https://user-images.githubusercontent.com/4969482/177325009-0aac5435-62c9-46a9-9388-b445f913961a.png" width="50%" />

この「USB Serial Port」を右クリックして、メニューから「ドライバの更新」を選択。

<img src="https://user-images.githubusercontent.com/4969482/177325454-27dff7e0-7dff-4f85-b31c-9e64bbd6d177.png" width="50%" />

出てきたメニューから「コンピュータを参照してドライバを検索」を選ぶ。すると、以下のようなウインドウが出てくるので、さっきダウンロードして展開したフォルダを指定

<img src="https://user-images.githubusercontent.com/4969482/177325730-b3091dc1-e52a-4557-a214-768369f739a6.png" width="50%" />

「次へ」を選択して、うまくいくと「ドライバーが正常に更新されました」画面が出てくる

<img src="https://user-images.githubusercontent.com/4969482/177326060-39b3593d-2b46-4759-9b84-9c9a15a4a90a.png" width="50%" />

