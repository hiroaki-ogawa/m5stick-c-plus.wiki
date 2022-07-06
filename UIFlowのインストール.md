## まず最初に！

WiFiの SSID (WiFiのネットワークにについている名前。WindowsのWiFi画面なんかで見えるあれです）と、パスワードを用意しておきましょう。

## Burning toolのインストール

M5StickC Proにプログラムを「焼き込む」ためのツール "burning tool"をインストールします。
このリンク
https://docs.m5stack.com/en/quick_start/m5stickc_plus/uiflow
の先頭から少し下のあたりにある　Windows用M5 Burnerをクリック

<img src="https://user-images.githubusercontent.com/4969482/177330012-d244d0a7-61c1-4ad4-992d-efe940467b51.png" width="100%" />

ダウンロードできたらファイルを開いて、「圧縮フォルダツール」から「すべて展開」して開いたフォルダのM5Burner.exeを開く

<img src="https://user-images.githubusercontent.com/4969482/177331040-34a8e08d-db18-42d6-b28d-115d41d29344.png" width="100%" />

最初の実行で以下のような画面が出たら、「この機能をダウンロードしてインストールする」を選択。

<img src="https://user-images.githubusercontent.com/4969482/177331878-41bdf27d-5aa5-4246-a59e-2c95b6041387.png" width="100%" />

終わってもう一度、M5Burner.exeを実行するとツールが起動

<img src="https://user-images.githubusercontent.com/4969482/177332449-12984e44-0111-4ad5-9dca-1cbd03399df6.png" width="100%" />

## UIFlowのインストール

左のメニューからStickCを選び、UIFlow(StickC Plus)のDownloadをクリック
<img src="https://user-images.githubusercontent.com/4969482/177332938-820d49f9-428b-4963-9577-04212f08de2d.png" width="100%" />

ダウンロードが終わるとBurnが可能になります。もし、この後の処理でBurnが失敗したら右上の７５００００を、１１５２００に変更してみると良いらしいです。今は７５００００のまま進みましょう。

<img src="https://user-images.githubusercontent.com/4969482/177342797-14966391-e49d-4e93-afb1-968635814534.png" width="100%" />

Burnをクリックすると、WiFiの設定を聞いてきます。最初に調べた内容を入れましょう。

<img src="https://user-images.githubusercontent.com/4969482/177342660-be8a2667-492e-4274-8fa1-7a384e45410d.png" width="100%" />

すると、書き込みが始まります。書き込みが成功すると、Burn Successfullyが出ます。右下の赤いCloseを押して書き込み終了です。ここで、失敗したら上に戻って、115200でやり直してみましょう。

<img src="https://user-images.githubusercontent.com/4969482/177343795-9955cf4f-3231-49a2-9c15-b9a31cf3c97b.png" width="100%" />

## API Keyの確認

お使いのM5StickC Plusの固有の番号 API Keyを取得します。

先程のBurnボタンの左にあるConfigrationボタンをクリックして、API Keyを表示させます
<img src="https://user-images.githubusercontent.com/4969482/177346732-01fd37ab-ecca-4851-a00a-a6e1afdf3898.png" width="100%" />
<img src="https://user-images.githubusercontent.com/4969482/177346753-60390a36-4d98-4568-97a3-5a51cad855ae.png" width="100%" />

APIKeyは何処かにメモしておきましょう。また、その下の Start Modeが、Internet Modeになっていることを確認してください。
この状態で、M5StickC Plusの本体をみると、ここにもAPI KEYが表示されてました。

![IMG_6976](https://user-images.githubusercontent.com/4969482/177348548-27db6489-c77a-488a-8855-5c3cc23eb6e9.jpeg)

## flow.m5stack.com
では!\[.*]\((.*.png)\)
https://flow.m5stack.com/
にアクセスします。
以下の画面が出てくるので以下の項目を設定します。
* 先程取得したAPI Keyを設定する。
* 言語もお好みで選択する。
* M5SticC Plusを選択する。 (スティックは２種類ありますが、右側のオレンジ色の方ですね）


このメニュー下の方にも色々あるみたいですが、今のところはこれでOKをクリック。

<img src="https://user-images.githubusercontent.com/4969482/177349769-81f08b24-b419-4f4f-8ad7-8b9d9804fe0c.png" width="100%" />

これで、UIFlowが使えるようになりました！
![スクリーンショット 2022-07-05 232341](https://user-images.githubusercontent.com/4969482/177350749-b82e6adc-cc75-486f-96cd-9383897ffd05.png)

