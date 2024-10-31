# 大気散乱とは

#### 大気散乱は、太陽光が大気へ突入すると散乱が起こります。この散乱をシェーダーでシミュレーションすることで、空の色ときれいな日の出と日没を描画するという表現は、シーンの雰囲気や没入感を高める重要な要素です。

実装した例:

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_01.gif?raw=true)

# 実装環境
* unity 2023.2.0b10 
* Universal RP 16.0.3

# 大気散乱の実現紹介：
* #### 大気散乱の具体的な原理とアルゴリズムは、この英語記事を通して理解することができます:

   Volumetric Atmospheric Scattering(https://www.alanzucconi.com/2017/10/10/atmospheric-scattering-1/)

* #### この中国語記事で大気散乱効果の実装をゼロから教える全4編の記事があり、非常におすすめです。

   从零实现一套完整单次大气散射_一 (https://zhuanlan.zhihu.com/p/237502022)

こちらの実現は、多くの例を参考して、最終的に自分の考えを組み合わせて完成させました。これからはコードと共に、実装方法を説明します。

## 実現手順
まず、プロジェクトを作成し、既存のリソースを使用して大気散乱のスカイボックスを作成します。その後、具体的なコードの解説を行います。
### 1. プロジェクトを作成
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_1.png?raw=true)
### 2. リソースを導入
このgithub urlからAssetsを全部導入します
https://github.com/ZhusSong/AssetsExamples.git

このような
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_2.png?raw=true)
### 3. スカイボッグスマテリアルの設定

Mat_CloudSkyboxにShader_CloudSkyを設定し、Cloud NoiseテクスチャとStarsテクスチャを設定します

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_3.png?raw=true)
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_4.png?raw=true)
### 4. プロジェクトスカイボッグスの設定

Window->Rendering->LightingのEnvironmentに、SkyboxMaterialはMat_CloudSkyboxを設定します

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_6.png?raw=true)
### 5. スカイボッグス制御オブジェクトを作る

まず、HierarchyにCreate Emptyして、そのオブジェクトは自分が好きな名前を取ります。その後、オブジェクトにSkyControllerをAdd Componentして、SkyControllerのSkyに太陽としてのタイトを設定します。
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_5.png?raw=true)
### 6. 効果の確認

以上、大気散乱のスカイボッグスが実装しました。
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_7.png?raw=true)

# コードの解説
まずは、Shaderから解説を行います。スカイボッグス部分は新しいwikiを説明を予定のため、今大気散乱だけを解説を行います。

スカイボッグス部分を抜いて、大気散乱シェーダーだけで:

## Shaderの基本設定:

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_8.png?raw=true)

他のShaderと基本的に同じに、#include "UnityCG.cginc"　　
			#include "Lighting.cginc"　　　
			#include "HLSL_AS.hlsl"でライブラリファイルと大気散乱のコアアルゴリズムファイルを導入します。

画像は古いコードを使用しているが、ASファイルの名前が違うだけである。新しいコードでは、このファイルはHLSL_AS.hlslです。
hlslファイルに置き換えた理由は、最初はシェーダーグラフを使うスカイボックスと結合したいですが、シェーダーグラフはcgファイルの導入をサポートしていないため、ASをhlslファイルに変換しました。 しかし最終的に、シェーダーグラフを放棄され、代わりにコードベースなシェーダーでスカイボックスを作成しました。
## 頂点シェーダー（vert関数）とフラグメントシェーダー（frag関数）を定義:
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_9.png?raw=true)

vert関数には、一番重要なコードは世界座標を再構成です、大気散乱のシミュレーションのために、カメラのローカル座標をワールド座標に変換する必要があります。

frag関数には、大気散乱のシミュレーションが実行され、計算されたピクセルのカラーが得ます。その演算の原理は、カメラからの視線を取得し、それを使って視線が大気と交差する交点を計算します。シェーダーが返すカラー値は、カメラが大気散乱シミュレーション後に太陽光の色を見ることです。


## 大気散乱初期値の設定:
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_12.png?raw=true)

こちらが大気散乱初期値の設定です。以下はパラメータの釈義です:
 // 無限値

 #define INFINITY            1.0 / 0.0

 // 仮想地球の半径

 #define PLANET_RADIUS       6371000

 // 仮想地球の中心

 #define PLANET_CENTER       float3(0, -PLANET_RADIUS, 0)

 // 仮想大気層の高さ

 #define ATMOSPHERE_HEIGHT   100000

 // RAYLEIGH散乱が発生するの高さ

 #define RAYLEIGH_HEIGHT     (ATMOSPHERE_HEIGHT * 0.08)

 // MIE散乱が発生するのた高さ

 #define MIE_HEIGHT          (ATMOSPHERE_HEIGHT * 0.012)

 // RAYLEIGH散乱の係数

 #define C_RAYLEIGH          (float3(5.802, 13.558, 33.100) * 1e-6)

 // MIE散乱の係数

 #define C_MIE               (float3(3.996,  3.996,  3.996) * 1e-6)

 // オゾン層に光吸収係数　

 #define C_OZONE             (float3(0.650,  1.881,  0.085) * 1e-6)

 #define ATMOSPHERE_DENSITY  1

 // EV値

 #define EXPOSURE            20

## 大気散乱のコアアルゴリズム:
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_10.png?raw=true)
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_11.png?raw=true)

大気散乱計算の流れは以下の通りです。まず、視線と大気層の交点を計算し、視線と光線との間の余弦角を求めます。

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_17.png?raw=true)

この角度を基に、最大サンプル数（セグメント数）の設定し、光線散乱の積分計算を行います。ここにサンプリング値は 64 に設定されています。

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_16.png?raw=true)

計算が完了した後、統合されたピクセルの値を返します。

## 他の関数の説明:
図中のコードのコメントを参照してください。

![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_18.png?raw=true)
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_13.png?raw=true)
![](https://github.com/ZhusSong/AssetsExamples/blob/main/ExamplePictures/AS_14.png?raw=true)

## 以上になります、ご覧いただきありがとうございます！

# 参考した例
 - 空の色（大気散乱シミュレーション） [[リンク](https://karanokan.info/2019/09/16/post-3352/)]
  - Simple atmospheric scattering [[リンク](https://www.shadertoy.com/view/XsKfWz)]　　　　おすすめ！
  - Volumetric Atmospheric Scattering [[リンク](https://www.alanzucconi.com/2017/10/10/atmospheric-scattering-1/)]　おすすめ！
  - 从零实现一套完整单次大气散射_一 [[リンク](https://zhuanlan.zhihu.com/p/237502022)]　　　おすすめ！　　
  - unity 大气散射的原理实现及优化 [[リンク](http://chenglixue.top/?p=202#toc-head-27)]　