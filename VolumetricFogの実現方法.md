# VolumetricFogとは
#### 大気中には塵、埃、水分など（ミディアム）が漂っていて、照明の一部はそれらミディアムに吸収され、残りは散乱します。例えば、暗い場所で照明の光があたった部分が白く、量感を持って見えたりしますが、それがまさに光がミディアムに吸収されたり、散乱したりしている状態です。そのような表現を可能とするのがVolumetric Scatteringになります。

実装した例:

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VolF_GIF.gif?raw=true)


# VolumetricFogの実現紹介：
* #### VolumetricFogの原理とアルゴリズムは、この3つの記事を通して理解することができます:
   Volumetric Fogの実装概要を知る(https://zenn.dev/inpro/articles/73bc866b0d5d15)

  Unity でオブジェクトスペースの Raymarching をフォワードレンダリングでやってみた(https://tips.hecomi.com/entry/2018/12/31/211448)

   Shader魔法学笔记.RayMarching体积云URP实现.上 (https://zhuanlan.zhihu.com/p/237502022)

こちらの実現は、多くの例を参考して、最終的に自分の考えを組み合わせて完成させました。これからはコードと共に、実装方法を説明します。

# 実装環境
* unity 2023.2.0b10 
* Universal RP 16.0.3

## 実現手順
初期化、インポートとVolumeを設定するの部分はbloomのwikiとほとんど同じなので、ここでは具体的な説明はしないが、コードとノイズテクスチャはこのgitリンクから導入します。
https://github.com/ZhusSong/AssetsExamples/tree/main/VolFog_Assets

###  効果の確認
すべての導入と設定した後は、VolumetricFogの効果は確認できます：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/vf_1.png?raw=true)

###  パラメータの釈義

  baseColor:ボリュメトリックフォグの色

  densityNoise:フォグ本体のノイズのテクスチャ

  noiseScale:ノイズの形、この数は小さくなると、フォグが大きくなります

  densityNoiseOffset:ノイズテクスチャの偏差値

  densityScale:フォグの濃度、この数は大きくなると、フォグの色が黒くなります

  densityErodeNoise:フォグの縁に侵食するノイズのテクスチャ

  erodeNoiseScale:フォグの縁に侵食するノイズの形、この数は大きくなると、フォグを侵食される程度が深くなります

  densityErodeNoiseOffset:侵食するノイズのテクスチャの偏差値

  densityErode:侵食するノイズの大きさ

  fogPosition:フォグの位置 

  boundsMax:A点 フォグボックスXYZ座標の最大点

  boundsMin:B点 フォグボックスXYZ座標の最小点

  edgeSoftnessX:ボックスの縁から内側への減衰の程度(XZ) 

  edgeSoftnessY:ボックスの縁から内側への減衰の程度(Y) 

  absorption:モル減衰係数、この数は大きくなると、フォグの色が黒くなります 

  lightAbsorption:光の追加モル減衰係数、光のエフェクトをよりスムーズになります

  lightPower:フォグで反射する光の強さ(普通に言えば、フォグの自発光程度)

  moveSpeed:フォグの移動スピード

# コードの解説
まずは、Shaderから解説を行います。

Shaderの基本設定はほとんど同じなので、アルゴリズムからを説明します。

VolumetricFogのコアアルゴリズムは、RayMarchingというアルゴリズムです、RayMarchingは、ある点がフォグの範囲内にある場合、その点からカメラに到達するまでの経路を取得し、この経路上のサンプルポイントは光を吸収した後のサンプル値を計算して、最終的に得られる結果が、その点がカメラに表示される際の色になります。

#### 原理の画像：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_12.png?raw=true)

画像からわかるように、サンプルポイントの最終色は濃度や光の減衰係数などの自身の属性だけでなく、環境光（メインライト）に照射で得られる光の強さという値も含める必要があります。したがって、一回のサンプリング計算の公式を次のように記述できます：

#### サンプルポイントの色=濃度x吸光度+光の強さx光の減衰係数　

こちらの吸光度と光の減衰係数は、パラメータにある absorption　と lightAbsorptionです。

そのサンプルポイントの濃度は、3Dノイズをサンプリング計算を行い、濃度が0のときは表示せず、濃度が大きくなるほど霧の表現が濃くなります。画像に示す関数を使用して計算できます。

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_13.png?raw=true)

以上、コードを書くことができます：
![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_14.png?raw=true)

#### 原理図から、一回のサンプリング計算はフォグの範囲にある始点からカメラまでの経路であることがわかります。そのため、ループですべてのサンプリングポイントの色を計算し、その値を加算して始点の最終色が取得できます。

ループにあるsampleDensity関数は、サンプリング点の濃度を計算する関数です、densityNoiseをサンプリングして、サンプリングポイントの濃度を取得できます。最初にその点からカメラまでの距離を取得します。その目的は、距離フォグ効果を作成するが、最終版ではこの機能を削除しました。この機能を追加したい場合は、距離変数を追加し、positionパラメータを使用してカメラとの距離を判定し、lerp関数でスムーズに処理して実現できます。

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_3.png?raw=true)

#### 濃度を取得する際、二枚の3Dノイズテクスチャを使用しました。1枚目はフォグ主体部分で、2枚目はそれを侵食するノイズテクスチャです。

侵食しないのフォグ主体：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_15.png?raw=true)


侵食したのフォグ主体：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/vf_16.png?raw=true)

画像から見て、侵食後のフォグ主体が不規則になり、実際のフォグや雲の効果により近づいていることができます。

#### ループにある LightPathDensity 関数は、サンプリングポイントの光強度を計算する関数です。このアルゴリズムの原理は、サンプリングポイントと光源の距離を計算し、その中でフォグ範囲内の経路を取得し、その経路上にあるサンプリング計算を行うことで、最終的にそのサンプリングポイントの光強度を得ることです。原理図はこういう感じで：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_17.png?raw=true)

総サンプリング距離を設定したサンプリング数で割ることで、stepSizeを得ます。これを進行方向(dirToLight)のベクトルに乗算することで、ステップ長さであるstepVecが取得できます。この長さを使用して、次のサンプリングポイントの座標を取得できます。

#### 以下はそのコードです：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/vf_4.png?raw=true)

このコードにあるrayBoxDst()関数は、物体がフォグの影響範囲内にあるかどうかを判定する範囲ボックスのアルゴリズムです。カメラから指定した点へのレイを計算し、カメラから範囲ボックスの端までの距離（dstToBox）と、そのレイが範囲ボックス内にある距離（dstInsideBox）を取得できます。この2つの値を用いて、範囲ボックス内に物体が存在するかを確認し、サンプリング経路を計算して、正確な遮蔽関係を処理することができます。
Nvidaが開発したこのアルゴリズムの詳細については、次のリンクをご覧ください：https://jcgt.org/published/0007/03/04/
![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_2.png?raw=true)

原理図はこういう感じで：

![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_18.png?raw=true)
![](https://github.com/ZhusSong/AssetsExamples/blob/main/Example_VolFog/VF_19.png?raw=true)

#### 以上がボリュームフォグのコアなアルゴリズムです。scriptの部分は、基本的にはUnity公式の方法を再実装したもので、Unity公式の解説を参照してください。

https://docs.unity3d.com/ja/Packages/com.unity.render-pipelines.universal@14.0/api/UnityEngine.Rendering.Universal.ScriptableRenderer.html


## 以上になります、ご覧いただきありがとうございます！

# 参考した例
　- Volumetric Fogの実装概要を知る [[リンク](https://zenn.dev/inpro/articles/73bc866b0d5d15)
  - Unity でオブジェクトスペースの Raymarching をフォワードレンダリングでやってみた[[リンク](https://tips.hecomi.com/entry/2018/12/31/211448)]　おすすめ！
  - Shader魔法学笔记.RayMarching体积云URP实现.上 [[リンク](https://zhuanlan.zhihu.com/p/237502022)]　　　おすすめ！　　　
  - A Ray-Box Intersection Algorithm and Efficient Dynamic Voxel Rendering [[リンク](https://jcgt.org/published/0007/03/04/)]　 おすすめ！
  - Real-time dreamy Cloudscapes with Volumetric Raymarching [[リンク](https://www.alanzucconi.com/2017/10/10/atmospheric-scattering-1/)]　おすすめ！
