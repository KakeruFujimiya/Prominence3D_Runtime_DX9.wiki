# Prominence3Dランタイムライブラリ（for DirectX9）

Prominence3Dで作成した３Ｄゲームエフェクトを、DirectX9で簡単に表示するためのライブラリです。<br>
現在β版で、再現率は90％程度です。


## 使い方

### ①エフェクトファイルを用意する
Prominence3Dでエフェクトを作成し、メニューの「ファイル」⇒「バイナリ書き出し」を選択します。<br>
「*.p3b」ファイルと、使用している素材ファイルが出力されるので、表示したいプログラムのフォルダに移動させてください。<br>

※バイナリ書き出しを行うには行うには、Prominence3Dのバージョンが1.7以上で、シリアルナンバーを購入し<br>
　アクティベートしてある必要があります。<br>
※「*.p3b」ファイルと使用している素材ファイルは、同じ場所に置いてください。<br>
※テクスチャのサイズが２の乗数になっていないと、正しく表示されないことがあります。<br>
<br>
<br>
### ②ライブラリをダウンロード
[https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9](https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9)　へ行き、必要なファイルをダウンロードします。<br>
![ダウンロード](http://game-hikidashi.com/wp-content/uploads/2016/12/ss_download-1.png)<br>
<br>
<br>
### ③ライブラリを配置
ダウンロードしたZipファイルを解凍し、**「P3DEngine.h」「P3DEngine.lib」「P3DEngine.cfx」**を、<br>
表示したいプログラムのフォルダにコピーします。<br>
<br>
DLLフォルダの中の任意のフォルダ内にある**「P3DEngine.dll」**を、<br>
表示したいプログラムの**実行ファイルがあるフォルダ**（DebugとかReleaseとか）にコピーします。<br>
<br>
どのDLLを使うかは、表示したいプログラムのランタイムライブラリの設定によって変わります。<br>
<br>
プロジェクトのプロパティを開いて、「構成プロパティ」⇒「C/C++」⇒「コード生成」⇒「ランタイムライブラリ」<br>
<br>
<br>
### ④プログラム

プログラムのどこかに次のように書きます。<br>
`#pragma comment(lib,"P3DEngine.lib")`<br>
もちろん、プロジェクトの設定の方に書いても構いません。
<br>
<br>
<br>
エフェクトを表示したいところでP3DEngine.hをインクルードし、P3DEngine型のポインタを用意します。<br>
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
`pP3D->Load("炎.p3b");`<br>
`pP3D->Load("爆発.p3b");`<br>
`pP3D->Load("魔法.p3b");`<br>
エフェクトは何個でもロードできます。<br>
<br>
<br>
描画処理の中に次の一文を追加してください。<br>
`pP3D->Draw();`<br>
これで、発生中のすべてのエフェクトが描画されます。<br>
なおエフェクトの描画は、なるべく一番最後になるようにしてください。<br>
<br>
<br>
あとは、任意のタイミングでエフェクトを発生させます。<br>
`pP3D->Add("爆発.p3b", D3DXVECTOR3(0, 0, 0));`<br>
第一引数はファイル名、第二引数はエフェクトを出したい位置です。<br>
<br>
また、向きやサイズを変えたい場合は、第二引数を行列にすることもできます。<br>
`D3DXMATRIX m, mT, mR;`<br>
`D3DXMatrixTranslation(&mT, 5, 0, 0);`<br>
`D3DXMatrixRotationY(&mR, D3DXToRadian(45));`<br>
`m = mR * mT;`<br>
`pP3D->Add("魔法.p3b", m);`<br>