# Prominence3Dランタイムライブラリ（for DirectX9）

Prominence3Dで作成した３Ｄゲームエフェクトを、DirectX9で簡単に表示するためのライブラリです。<br>
現在β版で、再現率は90％程度です。


## 使い方

### ①エフェクトファイルを用意する
Prominence3Dでエフェクトを作成し、メニューの「ファイル」⇒「バイナリ書き出し」を選択します。<br>
「*.p3b」ファイルと、使用している素材ファイルが出力されるので出力されるので、表示したいプログラムのフォルダに移動させてください。<br>

※バイナリ書き出しを行うには行うには、Prominence3Dのバージョンが1.7以上で、シリアルナンバーを購入し<br>
　アクティベートしてある必要があります。<br>
※「*.p3b」ファイルと使用している素材ファイルは同じ場所に置いてください。<br>
※テクスチャのサイズが２の乗数になっていないと２の乗数になっていないと、正しく表示されないことがあります。<br>
<br>
<br>
### ②ライブラリをダウンロード
[https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9](https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9)　へ行き、ライブラリをクローンします。<br>
Githubが分からない人は下図を参考にDownloadボタンを押してダウンロードしてください。<br>
<br>
<br>
### ③ライブラリを配置
「P3DEngine.h」と「P3D_DLL.lib」を表示したいプログラムのフォルダにコピーします。<br>
（もちろん別の場所においてパスを指定してもＯＫ）<br>
<br>
DLLフォルダの中の任意のフォルダ内にある「P3D_DLL.dll」を、表示したいプログラムの実行ファイルがあるフォルダ（DebugとかReleaseとか）にコピーします。<br>
<br>
どのDLLを使うかは、表示したいプログラムのランタイムライブラリの設定によって変わります。<br>
<br>
プロジェクトのプロパティを開いて、「構成プロパティ」⇒「C/C++」⇒「コード生成」⇒「ランタイムライブラリ」<br>
<br>
<br>
### ④プログラム

プログラムのどこかにか次のように書きます。<br>
`#pragma comment(lib,"P3D_DLL.lib")`<br>
もちろん、プロジェクトの設定の方に書いても構いません。
<br>
<br>
<br>
エフェクトを表示したいところでP3DEngine.hをインクルードしインクルードし、どP3DEngine型のポインタを用意します。<br>
`#include "P3DEngine.h"`<br>
<br>
`P3DEngine* pP3D;`<br>
<br>
<br>

初期化用データを用意し、P3DEngineオブジェクトを作成します。<br>
`P3DInitData data;`<br>
`data.pDevice = pDevice;`<br>
`pP3D = new P3DEngine(data);`<br>
P3DInitDataのメンバは他にもありますが、最低限pDeviceにDirect3Dのデバイスオブジェクトを渡してください。<br>
<br>
<br>
使いたいエフェクトファイルをロードします。<br>
pP3D