# Prominence3Dランタイムライブラリ（for DirectX9）
Copyright©  藤宮翔流 All Rights Reserved.
<br><br>
## 概要
[Prominence3D](http://game-hikidashi.com/prominence3d/)で作成した３Ｄゲームエフェクトを、DirectX9で簡単に表示するためのライブラリです。<br>
[ＤＸライブラリ](http://dxlibsub.o.oo7.jp/)でも使用できます。（DXライブラリで使う場合は[こちら](http://game-hikidashi.com/blog/create/3252/)を参考にしてください。）<br><br>
![スクリーンショット](http://game-hikidashi.com/wp-content/uploads/2016/12/prm3D_RuntimeSample.png)<br>
<br><br>
## バージョン
Ver.1.0.0<br>
Prominence3D Ver1.7.3以降で作成したエフェクトファイルに対応<br>
<br><br>
## 使用手順

### ①エフェクトファイルを用意する
Prominence3Dでエフェクトを作成し、メニューの「ファイル」⇒「バイナリ書き出し」を選択します。<br>
「*.p3b」ファイルと、使用している素材ファイルが出力されるので、表示したいプログラムのフォルダに移動させてください。<br>
（または、②でダウンロードするデータ内のサンプルプログラムのAssetsフォルダにサンプルデータが4つあるので、そちらを使って動作検証することができます。）<br>

※バイナリ書き出しを行うには行うには、Prominence3Dのバージョンが1.7.3以上で、<br>
　シリアルナンバーを購入してアクティベートしてある必要があります。<br>
　　<br>
※「*.p3b」ファイルと使用している素材ファイルは、同じ場所に置いてください。<br><br>
※テクスチャのサイズが２の乗数になっていないと、正しく表示されないことがあります。<br>
<br>
<br>
### ②ライブラリをダウンロード
[https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9](https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9)へ行き、<br>必要なファイルをダウンロードします。<br>
※VisualStudio2013や2015をお使いの場合はブランチを切り替えてください。<br>
![ダウンロード](http://game-hikidashi.com/wp-content/uploads/2017/05/ss_download-1.png)<br>
<br>
<br>
### ③ライブラリを配置
ダウンロードしたZipファイルを解凍し、<br>
**　「P3DEngine.h」「P3DEngine.lib」「P3DEngineD.lib」「P3DEngine.cfx」**を、<br>
表示したいプログラムのフォルダにコピーします。<br>
<br>
<br>
### ④ランタイムライブラリの設定
VisualStudioでプロジェクトのプロパティを開いて、<br>「構成プロパティ」⇒「C/C++」⇒「コード生成」⇒「ランタイムライブラリ」の項目を<br>
デバッグの場合は**マルチスレッドデバッグ(/MTd)**、リリースの場合は**マルチスレッド(/MT)**に設定してください。<br>
![ランタイム設定](http://game-hikidashi.com/wp-content/uploads/2016/12/rtl.png)<br>

<br>
<br>
### ⑤プログラム

プログラムのどこかに次のように書きます。<br>
`#if _DEBUG`<br>
`#pragma comment(lib, "P3DEngineD.lib")`<br>
`#else`<br>
`#pragma comment(lib, "P3DEngine.lib")`<br>
`#endif`<br>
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
`pP3D->Play("爆発.p3b", D3DXVECTOR3(0, 0, 0),　FALSE);`<br>
第一引数はファイル名、第二引数はエフェクトを出したい位置、第三引数はループフラグです。<br>
たき火や煙突の煙のように、常に出し続けたい場合はループフラグをTRUEにしてください。<br>
ループフラグは省略可能です。（省略時はFALSE）<br>
<br>
<br>
<br>
表示中のエフェクトを移動、回転、拡大縮小したい場合は次のとおり。<br>
<br>
まず、Play関数の戻り値をP3DEffect型のポインタで受け取ります。<br>
`P3DEffect*  pEffect = NULL;`<br>
`pEffect = pP3D->Play("爆発.p3b", D3DXVECTOR3(0, 0, 0));`<br>
<br>
その後、次の記述で変形できます。<br>
`pP3D->SetTranslation(pEffect, D3DXVECTOR3(5, 0, 0));   //(5,0,0)の位置に移動`<br>
`pP3D->SetRotation(pEffect, D3DXVECTOR3(0, 3.14f, 0));  //Y軸で3.14ラジアン回転`<br>
`pP3D->SetScaling(pEffect, D3DXVECTOR3(2, 2, 2));       //全方向に2倍`<br>
<br>
これらの処理は、すでに再生が終わっているエフェクトに関しては無効となります。<br>
エフェクトが再生中かどうかは次の記述で確認できます。<br>
<br>
`pP3D->IsPlayng(pEffect)`<br>
戻り値がTRUEなら再生中、FALSEならまだ再生されてないか、再生が終わったことを意味します。<br><br>
<br>
## リファレンス
詳細な使用方法は、P3DEngine.hのコメントおよび、サンプルプログラムをご覧ください。<br>
<br>
<br>
## サンプルプログラム
ダウンロードしたファイル内に、サンプルのプロジェクトが含まれています。<br>
<br>
<br>
## お問い合わせ
Issuesページに投稿してください。<br>
[https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9/issues](https://github.com/KakeruFujimiya/Prominence3D_Runtime_DX9/issues)<br>
（※投稿するにはGithubアカウントが必要です）<br>
<br>
人に見られたくない情報がある場合は作者サイトのお問い合わせフォームからご連絡ください。<br>
藤宮翔流のひきだし[http://game-hikidashi.com](http://game-hikidashi.com)<br>
<br>
