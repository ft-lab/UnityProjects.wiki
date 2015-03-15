# JapaneseStyleRoomGI (in Unity 5)

[[https://github.com/ft-lab/UnityProjects/tree/master/JapaneseStyleRoomGI]]にプロジェクトをアップロード。

和室をウォークスルーするUnity5のGI機能(enlighten)を使ったデモプロジェクトです。
Unity 5のlightmap実装が大きく変わったので、その検証をかねて作成しました。

![](https://github.com/ft-lab/UnityProjects/blob/master/wiki_images/unity5_jroom_01.jpg)
![](https://github.com/ft-lab/UnityProjects/blob/master/wiki_images/unity5_jroom_02.jpg)
![](https://github.com/ft-lab/UnityProjects/blob/master/wiki_images/unity5_jroom_03.jpg)

## ビルド前に

Unity5の標準Assetを使用しています。メインメニューから

* [Assets]-[Import Package]-[Effects]
* [Assets]-[Import Package]-[Characters]

を選択して、ImageEffectとキャラクタコントローラのAssetをインポートするようにしてください。

## 操作方法

マウスカーソルまたは、キー入力（矢印キー、[W][A][S][D]）、ゲームパッドでウォークスルーできます。

## 使用について

ご自由に利用いただいてOKです（許可不要です）。

## 技術情報

lightmap計算を待つ必要がなくなったので、Unity Editor上でほぼリアルタイムに間接照明が反映されます。
形状をstaticにすると（厳密にはLightmap StaticをOnにする）lightmap計算が走るようでした。

個人的には、よりリアルにするにはAOマップの適用は必須かと感じました。
AOマップを割り当てるShaderを入れてますので、AO値を変化させてどうなるか確認してみてくださいませ。

## その他

モデリングとAOマップ作成は、Shade 3D ver.15（+ UVUtil/AOUtilプラグイン）で行いました。
