M5Stickに取り付けたSpeaker Hatで音を出してみましょう。

[詳しく書かれたサイト](https://yamaccu.github.io/tils/20220310-M5stickc-playwav)があるので、基本的にこの手順をなぞります。

UIFlowの変更
-----------
実は今まで使っていたUIFlow のバージョンではSpeaker Hatで音をだすことができません。
でも大丈夫。ちょっと古いバージョンのUIFlowに変更すると、音をだすことができます。


早速 M5Burnerを再び起動してバージョン1.7.5のUIFlowをインストールしましょう。
まずバージョンをあわせて、ダウンロードをクリック（下の写真では右下が Burn になってますが、初回は Download になっているはず）
![image](https://user-images.githubusercontent.com/4969482/179350368-04e92fc7-b8bd-45a4-ad55-bf280a239498.png)
そのあとBurnをクリック
![image](https://user-images.githubusercontent.com/4969482/179350398-ebb6da12-e8bf-4eab-835e-467a552a6088.png)

wavファイルのアップロード
-----------------------
続いて、鳴らす音をM5StickCにアップロードします。

とりあえずサンプル音声を置いておきました

[ohayo.wav](https://github.com/hiroaki-ogawa/m5stick-c-plus/blob/main/ohayo.wav)

まずはご自分のパソコンへダウンロードしてください。なお、この音声は以下のサイトで作成しました。OpenJtalkという古い音声合成を使っています。音質はいまいちですが手軽でライセンスフリーなのがいいですね。

[note.cman.jp](https://note.cman.jp/other/voice/)

M5StickC PlusへのアップロードもUI Flow経由で行います。ただし、M5StickC Plus用のUI Flowではアップロード出来るファイルサイズが50キロバイトに制限されているので、M5Stack用のUI Flowを使います。右上隅のメニューから設定を選択して、

![image](https://user-images.githubusercontent.com/4969482/179351251-8142b25b-9a45-408b-a124-6b27ba894b66.png)

core2を選択してOKをクリックします

![image](https://user-images.githubusercontent.com/4969482/179351272-757899dc-e7b2-4a1d-86ae-1abebc4438e9.png)

画面左の絵がM5StickC Plusから四角いM5Stackに変わったことを確認して、画面中央上のManagerを開きます。

![image](https://user-images.githubusercontent.com/4969482/179351311-97eca621-f773-46f7-8aa2-21b042608eca.png)

Managerではwavを選択してAdd WAVをクリック

![image](https://user-images.githubusercontent.com/4969482/179351424-c6e4f3ed-e137-466d-99c7-a976553fb84c.png)

ここで、先程ダウンロードしておいた ohayo.wav を選択します

※好きな音楽ファイルを設定できますが、wav形式であること、サイズは100キロバイト以下である必要があります。

![image](https://user-images.githubusercontent.com/4969482/179351417-4ccf66bd-e36b-4744-a473-15f2c720f3aa.png)
![image](https://user-images.githubusercontent.com/4969482/179351968-96a57af1-121d-416e-a2b4-71a57150bb06.png)

ファイルのダウンロードが終わったら、キャンセルで元の画面に戻ります

![image](https://user-images.githubusercontent.com/4969482/179351992-b42d87e4-5d38-4942-8c31-50a8f64fb875.png)

再び設定でM5StickC Plusに戻します

![image](https://user-images.githubusercontent.com/4969482/179352017-2fd2f3d8-410d-4c1a-bf76-39ae8e41b323.png)

![image](https://user-images.githubusercontent.com/4969482/179352034-f93aabb6-42d8-4862-8667-b0d67da6231e.png)

音を鳴らす
---------

