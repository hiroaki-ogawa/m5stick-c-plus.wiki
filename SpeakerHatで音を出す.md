M5Stickに取り付けたSpeaker Hatで音を出してみましょう。

[詳しく書かれたサイト](https://yamaccu.github.io/tils/20220310-M5stickc-playwav)があるので、基本的にこの手順をなぞります。

スピーカーを取り付ける
---------------------

電源ボタンを3秒以上長押しして電源を切ります

スピーカーを差し込み

電源ボタンを1秒おします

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
以下のプログラムで音がなります。もし音声ファイルを変更した場合は、ohayo.wav の部分の変更をお忘れなく。

![image](https://user-images.githubusercontent.com/4969482/179352346-c5ca7592-4b09-4efa-8a22-8f0bf62266b3.png)

コード部分は以下の通り
```
from machine import I2S
from wav import wave
```

```
wav = wave.open('res/ohayo.wav')
i2s = I2S(mode=I2S.MODE_MASTER | I2S.MODE_TX | I2S.MODE_DAC_BUILT_IN)
i2s.set_dac_mode(i2s.DAC_RIGHT_EN)
i2s.sample_rate(wav.getframerate())
i2s.bits(wav.getsampwidth() * 8)
i2s.nchannels(wav.getnchannels())
i2s.volume(100)
while True:
    data = wav.readframes(256)
    if len(data) > 0:
        i2s.write(data)
    else:
        wav.close()
        i2s.deinit()
        break
```

python は行の先頭の字下げの余白の幅が正しくないと動作しません。字下げまで含めてコピーして使ってください。

これで画面下のRunボタンを押して　Successっぽいメッセージが出たら本体の「M5」と書かれている大きなボタンを押してみましょう。
うまく行けば画面が緑になり、音声が聞こえるはずです。

![image](https://user-images.githubusercontent.com/4969482/179352423-950af93e-56f9-4a7c-9d69-2c4850e0067f.png)
