# \(Class\) FlMMLPlayer
* [Constructor](#constructor)
    * [`options`](#options)
        * [`mml`](#mml)
        * [`mmlURL`](#mmlURL)
        * [`volume`](#volume)
        * [`logVolume`](#logVolume)
        * [`height`](#height)
        * [`hue`](#hue)
        * [`workerURL`](#workerURL)
        * [`underground`](#underground)
* [Methods](#methods)
    * [`getElement`](#getElement)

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

### volume
音量の初期値を指定します。  
既定値は100です。

### logVolume
trueを指定すると音量変化が対数的になります。  
既定では線形の音量変化をします。

### height
プレイヤーの高さを指定します。  
CSSの長さの単位\(em,pxなど\)が使えます。  
既定値は1.5emです。

### hue
プレイヤーの色合いを0～360の範囲で指定します。  
既定値は200\(青っぽい水色\)です。

### workerURL
[FlMMLonHTML5のコンストラクタ](flmmlonhtml5#constructor)の引数に渡す文字列を指定します。

### underground
trueを指定した場合プレイヤーを文章に追加しません。  
動的にプレイヤーを生成する場合などに用います。  
その場合[`getElement`](#getElement)メソッドでDOM要素を取得し任意のタイミングで文章に追加してください。

## Methods
### getElement
```js
element = player.getElement();
```
プレイヤーのDOM要素を返します。  
`<svg>`要素\(`SVGSVGElement`\)が返ります。