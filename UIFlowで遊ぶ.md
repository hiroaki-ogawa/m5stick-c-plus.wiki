ここでは、

https://docs.m5stack.com/en/quick_start/m5stickc_plus/uiflow
のTurn on the LED lightを解説します。

## LEDを１秒つけて消す

UIFlowの画面が出ていると思うので、プログラムを動かして見ましょう

まず中央のメニューの「ハードウエアー＞LED」の中からLED ONを選んで、右側の "Setup"の下に置きます。
![スクリーンショット 2022-07-06 082226](https://user-images.githubusercontent.com/4969482/177432847-0f55bd10-52e2-40ef-84a4-6d8710e0de74.png)

次に、中央メニューの下の方「タイマー」から「１秒停止」をその下におきます。置いたあとで秒数は変更できます。私は３秒にしてみました。

![スクリーンショット 2022-07-06 082754](https://user-images.githubusercontent.com/4969482/177433418-819913f2-ddee-4359-94fd-2b026842554c.png)

最後にLEDを消します。LEDメニューからLED OFFを置きます

![スクリーンショット 2022-07-06 082941](https://user-images.githubusercontent.com/4969482/177433356-6f29d38f-18e0-459b-bd5b-48d027f6d911.png)

では実行してみましょう。画面右下の Run　ボタンを押します
![スクリーンショット 2022-07-06 083231](https://user-images.githubusercontent.com/4969482/177433593-68f65526-c1fd-4927-a2d2-e0308c04089e.png)

するとM5SticC PlusのLEDが３秒光りました！
![IMG_6977](https://user-images.githubusercontent.com/4969482/177433801-f3dc2ca1-01bc-49dd-9876-915fc6c28035.jpeg)

## 本体だけで動作

さて、いまの状態だと作ったプログラムは UIFlowのサイト (flow.m5stack.com)がないと動作しません。

ここではプログラムをM5SticC Plus本体内に転送して、本体のスイッチを入れると自動的にプログラムが走り出すようにします。
画面右下のDownloadをクリックすると、ダウンロードが成功すると右上にメッセージが一瞬出ます。

![スクリーンショット 2022-07-06 083231](https://user-images.githubusercontent.com/4969482/177435002-d1ea4ee4-89e2-45b9-92fa-910284dddfe0.png)

本体をUSBケーブルから外し、スイッチを押すとLEDが光ります！

![IMG_6979](https://user-images.githubusercontent.com/4969482/177435349-30adc81a-1808-4430-9b0b-3c8c84f0553b.jpeg)

![IMG_6980](https://user-images.githubusercontent.com/4969482/177435362-77186653-1b47-42a8-8f4b-97afa0accf77.jpeg)

## 再びプログラムするには

一旦本体にプログラムをダウンロードすると、UIFlowで再びプログラム＆Runができなくなります。

プログラムを変更するためには、M5 Burner で設定を変更します。

まず、再びM5SticC PlusをUSBケーブルにつなぎ
![IMG_6981](https://user-images.githubusercontent.com/4969482/177436039-654c60ee-f9e9-4328-80a0-a64ff83e356a.jpeg)

M5BurnerのConfiguration (前にも使いましたよね！）を選択します
![スクリーンショット 2022-07-06 090141](https://user-images.githubusercontent.com/4969482/177436208-d768a8ee-3de2-46ad-be2f-9812d8dfc266.jpeg)

ここでStart ModeをInternet Modeに変更して、Save をクリックします。クリック後「XXXXはデフォルトで良いか？」みたいな質問が出ることがあります、OKと答えておけば大丈夫です。
![スクリーンショット 2022-07-06 090128](https://user-images.githubusercontent.com/4969482/177436243-f2af5266-85f9-47f1-b400-846b1e6ebc50.jpeg)

書き込みに成功すると、Successfully と表示がでます。

![image](https://user-images.githubusercontent.com/4969482/177436531-fbbc06ad-7d7c-4e74-9c4a-64783ae52ed5.png)

これでUI Flowで好きなプログラムをつくって、Runでテストを繰り返すことができます。満足なものができたら Download して本体だけで試すことも出来るようになりました。
お疲れ様でした！
