# \(Class\) FlMMLPlayer
* [Constructor](#constructor)
    * [`options`](#options)
        * [`mml`](#mml)
        * [`mmlURL`](#mmlURL)
        * [`workerURL`](#workerURL)
        * [`volume`](#volume)

## Constructor
```js
player = new FlMMLPlayer(options);
```
##### 引数
* _options_  
プレイヤーUIに指定するオプションをプロパティとするオブジェクトを指定します。  
\(`{ mml: "CEGFD>B<C2.", volume: 127 }`など\)

## options
### mml
演奏するMMLを文字列で指定します。  
[`mmlURL`](#mmlURL)を指定しない場合は必須です。  
[`mmlURL`](#mmlURL)が指定されている場合無視されます。

### mmlURL
演奏するMMLが記述されたファイルのURLを指定します。  
[`mml`](#mml)を指定しない場合は必須です。  
[`mml`](#mml)が指定されている場合も、ここで指定されたファイルを演奏します。

### workerURL
[FlMMLonHTML5のコンストラクタ](flmmlonhtml5#constructor)の引数に渡す文字列を指定します。

### volume
音量の初期値を指定します。  
デフォルトは100です。
