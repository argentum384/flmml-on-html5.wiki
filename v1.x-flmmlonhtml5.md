# \(Class\) FlMMLonHTML5
* [Constructor](#constructor)
* [Methods](#methods)
    * [`play`](#play)
    * [`stop`](#stop)
    * [`pause`](#pause)
    * [`setMasterVolume`](#setmastervolume)
    * [`isPlaying`](#isplaying)
    * [`isPaused`](#ispaused)
    * [`getWarnings`](#getwarnings)
    * [`getTotalMSec`](#gettotalmsec)
    * [`getTotalTimeStr`](#gettotaltimestr)
    * [`getNowMSec`](#getnowmsec)
    * [`getNowTimeStr`](#getnowtimestr)
    * [`getVoiceCount`](#getvoicecount)
    * [`getMetaTitle`](#getmetatitle)
    * [`getMetaComment`](#getmetacomment)
    * [`getMetaArtist`](#getmetaartist)
    * [`getMetaCoding`](#getmetacoding)
    * [`setInfoInterval`](#setinfointerval)
    * [`syncInfo`](#syncinfo)
    * [`addEventListener`](#addeventlistener)
    * [`removeEventListener`](#removeeventlistener)
* [Events](#events)
    * [`completecompile`](#completecompile)
    * [`buffering`](#buffering)
    * [`complete`](#complete)
    * [`syncinfo`](#syncinfo)

## Constructor
```js
flmml = new FlMMLonHTML5();
flmml = new FlMMLonHTML5(workerURL);
```
##### 引数
* _\[workerURL\]_  
flmmlworker.jsのURLを文字列で指定します。  
flmmlworker.jsが呼び出し元のWebページと異なるディレクトリにある場合に指定します。

## Methods
getやisで始まるメソッドの戻り値はリアルタイムで現状が反映されるわけではなく、特定のタイミングで更新されます。  
詳しくは[setInfoInterval](#setinfointerval)をご覧下さい。
### play
```js
flmml.play(mml);
```
与えられたMML文字列を読み込み、演奏を開始します。
##### 引数

* _mml_  
MML文字列を指定します。

### stop
```js
flmml.stop();
```
演奏を停止します。

### pause
```js
flmml.pause();
```
演奏を一時停止します。

### setMasterVolume
```js
flmml.setMasterVolume(volume);
```
音量を指定します。
##### 引数
* _volume_  
音量を0～127の範囲で指定します。

### isPlaying
```js
result = flmml.isPlaying();
```
演奏中であれば`true`, そうでなければ`false`を返します。

### isPaused
```js
result = flmml.isPaused();
```
一時停止中であれば`true`, そうでなければ`false`を返します。

### getWarnings
```js
warnings = flmml.getWarnings();
```
MMLコンパイラの出した警告を文字列で返します。  
それぞれの警告は改行で区切られます。

### getTotalMSec
```js
msec = flmml.getTotalMSec();
```
曲の長さをミリ秒単位で返します。

### getTotalTimeStr
```js
timestr = flmml.getTotalTimeStr();
```
曲の長さを"分:秒"の形式の文字列で返します。  
\("01:23"など\)

### getNowMSec
```js
msec = flmml.getNowMSec();
```
現在の演奏位置をミリ秒単位で返します。

### getNowTimeStr
```js
timestr = flmml.getNowTimeStr();
```
現在の演奏位置を"分:秒"の形式の文字列で返します。  

### getVoiceCount
```js
count = flmml.getVoiceCount();
```
現在の発音数を返します。  
トラック数とは異なり、発音していないトラックは発音数0とみなし、ポリモードで複数発音しているトラックはその数だけ発音数にカウントされます。

### getMetaTitle
```js
title = flmml.getMetaTitle();
```
タイトル\(`#TITLE`\)を文字列で返します。

### getMetaComment
```js
comment = flmml.getMetaComment();
```
コメント\(`#COMMENT`\)を文字列で返します。

### getMetaArtist
```js
artist = flmml.getMetaArtist();
```
作曲者名\(`#ARTIST`\)を文字列で返します。

### getMetaCoding
```js
coding = flmml.getMetaCoding();
```
作成者名\(`#CODING`\)を文字列で返します。

### setInfoInterval
```js
flmml.setInfoInterval(interval);
```
各情報の自動同期間隔を指定します。  
シーケンサはWorker上で動作し、メインスレッドと変数の共有ができないため、再生時間をリアルタイムに表示したいなどの場合定期的に情報を同期させる必要があります。  
既定では125ms間隔で自動同期が有効になっています。  
なお自動同期を無効にしても、ユーザーからの入力があった時とイベントが発生した時には同期が行われます。
##### 引数
* _interval_  
自動同期の間隔をミリ秒単位で指定します。  
0を指定すると自動同期が無効になります。

### syncInfo
```js
flmml.syncInfo();
```
情報の同期を強制的に行います。

### addEventListener
```js
flmml.addEventListener(type, listener);
```
イベントが発生した際関数を呼び出すよう紐付けます。  
DOMの`addEventListener`と同様です。
##### 引数
* _type_  
[イベント](#events)名の文字列を指定します。
* _listener_  
イベントが発生したときに実行する関数を指定します。

### removeEventListener
```js
flmml.removeEventListener(type, listener);
```
`addEventListener`で設定した紐付けを解除します。  
DOMの`removeEventListener`と同様です。
##### 引数
* _type_  
[イベント](#events)名の文字列を指定します。
* _listener_  
`addEventListener`の`listener`に指定した関数を指定します。

## Events
on《イベント名》のイベントハンドラと、`addEventListener`によるイベントリスナー登録のいずれかの方法でイベントの発生を検知できます。

### compilecomplete
[`play`](#play)を実行してからMMLのコンパイルが終了した時に発生します。

### buffering
バッファリング中に一定の間隔で発生します。
##### イベントオブジェクトのメンバ
* _progress_  
バッファリングの進行度が0～100の範囲で入ります。  
この値は不連続ですが、バッファリング終了時に限り必ず100が入っています。

### complete
曲の最後まで演奏が終了した時に発生します。  
`stop`メソッドで停止させた時には発生しません。

### syncinfo
シーケンサと情報の同期が行われた時に発生します。
