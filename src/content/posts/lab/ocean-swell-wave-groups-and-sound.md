---
id: 3067
type: lab
slug: "ocean-swell-wave-groups-and-sound"
title: "風の強さで波の配分を変え、寄せる波に合わせて波音を鳴らす海 -『WebGPU』"
date: 2026-12-22T13:10:19+09:00
excerpt: "12 本の正弦波を重ねた海面を、画素ごとに視線を進めて WebGPU で描き、同じ波の水位から Web Audio で波音を合成します。風速から波ごとの振幅を決める方法、視線と水面の交点の探し方、一画素より細かい波を照り返しの広がりに置き換える方法、波の峰が通ったときに崩れる音を鳴らす方法を書きます。"
primaryTag: "WebGPU"
terms:
  - { id: 368, name: "WebGPU", slug: "webgpu" }
  - { id: 369, name: "WGSL", slug: "wgsl" }
  - { id: 331, name: "noise", slug: "noise" }
demoUrl: https://labobal.dev/ocean-swell/
draft: false
---

水面のすぐ上から、沖から寄せてくる波を眺める海です。左上で朝・昼・夜を選び、スライダーを凪からしけへ動かすと、高い波が何本かまとまって寄せたあと、しばらく海が静まります。右上のスピーカーを押すと波音が鳴ります。しけでは、左右で波の崩れる音が、寄せる波に合わせて重なります。

<p><iframe src="https://labobal.dev/ocean-swell/" width="100%" height="500" loading="lazy" title="海のうねり（デモ）" allow="fullscreen"></iframe></p>

[別のタブで開く](https://labobal.dev/ocean-swell/) / [コードを見る（GitHub）](https://github.com/uto-usui/laboobal-dev/tree/master/src/demos/ocean-swell)

WebGPU が使えるブラウザで動きます。

初期値は、時間帯が朝、風の強さが 0.5 です。音声はオフです。URL の `sky`（`morning`、`noon`、`night`）と `sea`（0〜1）で、開いたときの時間帯と風の強さを決められます。たとえば [`?sky=night&sea=0`](https://labobal.dev/ocean-swell/?sky=night&sea=0) は夜の凪です。

## しくみ

海面は 12 本の正弦波を重ねた高さで、3D のモデルは持っていません。次の 4 つでできています。

1. 風の強さから、12 本の波それぞれの振幅を決める（`waves.ts`）
2. 画素ごとに視線をすこしずつ進めて、水面に当たる点を探す（`ocean.wgsl`）
3. 当たった点の傾きから、空の反射と水の色を混ぜる（`ocean.wgsl`）
4. 同じ波の水位を視点の左右 2 点で求め、峰が通ったときに崩れる音を鳴らす（`sound.ts`）

1 の振幅と位相は、描画と音の両方が同じ関数から受け取ります。画面で高い波が寄せたときに音も大きくなるのは、どちらも同じ時刻の同じ波を見ているためです。

### 12 本の波

波は、波数（1 m 進むごとに変わる位相、rad/m）、沖の向き（`z`）から測った角度（度）、初期位相で決めています。座標は、右が x、沖が z で、単位は m です。

```ts
// 波数（rad/m）、奥行き方向からの角度（度）、初期位相（rad）
export const waves = [
  [0.255, 18, 0.17],
  [0.309, -11, 1.33],
  [0.36, 6, 1.38],
  [0.392, -21, 0.37],
  [0.507, 14, 2.21],
  [0.619, -28, 1.19],
  [0.793, 35, 0.25],
  [1.037, -9, -2.21],
  [1.416, 48, -2.47],
  [1.921, -41, 1.02],
  [2.716, 23, 2.34],
  [3.82, -59, 0.24],
].map(([k, degrees, phase]) => {
  const angle = (degrees * Math.PI) / 180
  return {
    k,
    // 波数を x（右）と z（沖）の成分に分ける
    x: k * Math.sin(angle),
    z: k * Math.cos(angle),
    // 深い海の分散関係。角周波数は √(gk)
    omega: Math.sqrt(9.81 * k),
    phase,
  }
})
```

1 本の波の形は `sin(x成分 × x + z成分 × z + omega × 時刻 + phase)` です。時刻の項が正なので、峰は時間とともに z の小さい側、つまり手前へ進みます。

角周波数は、深い海の分散関係から波数だけで決まります。波長の長い波ほど速く進みます。周期の近い波を重ねると、峰どうしがそろって高くなるところと、峰と谷が打ち消し合って低くなるところができ、高い波が何本かまとまった波群が移動します。1 か所で見ていると、大きな波群が戻ってくる間隔は、角周波数の差で決まります。長い 4 本の角周波数の差がそろうと、同じ間隔で大きな波群が戻ってくるので、波数を 0.255、0.309、0.36、0.392 とし、角周波数の差を約 0.16、0.14、0.08 rad/s とずらしています。

12 本は長いほうから 4 本ずつ、長い波・中くらいの波・短い波の 3 つの帯域に分けて扱います。帯域ごとに峰の尖らせ方を変え、音でも帯域ごとに峰を調べます。WGSL では 4 本を `vec4f` 1 つに入れて一度に計算します。

### 風速から波の配分を決める

スライダーの値（0〜1）を 18 倍して、海面上 10 m の風速（m/s）とみなします。風が同じ向きに吹き渡る距離は 10 km と仮定し、風速ごとの JONSWAP スペクトル（風で発達する波の、周期ごとのエネルギーの分布）を、12 本の波の角周波数の区間ごとに積分しておきます。結果は、風速 0〜18 m/s を 2.25 m/s 刻みにした 9 行の表 `energy`（水位の分散、mm²）として `waves.ts` に書いてあります。表は `scripts/ocean-swell-spectrum.ts` で計算し直せます。

表で決めているのは、どの周期の波にエネルギーを配るかです。合計の波高は、風速 4.5 m/s 未満では JONSWAP の式から求めた波高を、十分に発達した波の波高で頭打ちにし、4.5 m/s 以上では画面の手前の起伏が読める高さに合わせて決めています。波高の目安（水位の標準偏差の 4 倍）は、風の強さ 0.5 で約 0.81 m、しけで約 1.71 m です。風速 9 m/s の風浪の波高はこの条件で約 0.47 m なので、それより高くして、手前の起伏が見えるようにしています。

描画は毎フレーム、音は 50 ミリ秒ごとに、次の `waveState()` から振幅と位相を受け取ります。`time` はデモを開いてからの秒数、`sea` は風の強さ（0〜1）です。

```ts
export function waveState(time: number, sea: number) {
  const wind = Math.min(1, Math.max(0, sea))
  const speed = 18 * wind // 風速（m/s）
  // 表の何行目と何行目の間か
  const row = speed / 2.25
  const index = Math.min(Math.floor(row), energy.length - 2)
  const fraction = row - index
  // 角周波数は風で変えないので、風を変えても位相は飛ばない
  const phase = waves.map((w) => (time * w.omega + w.phase) % (2 * Math.PI))
  // 帯域ごとの峰の尖らせ方。短い波ほど弱くする
  const sharpness = [0.05 + 0.38 * wind, 0.05 + 0.32 * wind, 0.03 + 0.13 * wind]
  const amplitude = waves.map((_, i) => {
    const c = sharpness[Math.floor(i / 4)]
    // 表の 2 行を補間した分散（mm²）
    const variance =
      energy[index][i] * (1 - fraction) + energy[index + 1][i] * fraction
    // 無風でも残るうねりの波高 15 cm を、長い 4 本に分ける
    const swell = i < 4 ? (0.15 / 4) ** 2 / 4 : 0
    // 分散を振幅に戻す。峰を尖らせた分の分散を含めて割る
    return Math.sqrt((swell + variance * 1e-6) / (0.5 + (c * c) / 8))
  })
  return { speed, phase, amplitude, sharpness }
}
```

峰は、正弦波 `s` に `c × (s² − 0.5)` を足して尖らせています。`s²` の項は波長が半分の波（二次調波）にあたり、峰を高く細く、谷を浅く広くします。時間や場所で平均すると、`a × (s + c × (s² − 0.5))` の分散は `a² × (1/2 + c²/8)` になるので、表の分散をこれで割って振幅に戻しています。尖らせても、表のとおりの分散になります。

スライダーを動かしたときは、風の強さを目標の値へ、1 フレームごとに、差に `1 − e^(−6 × 前のフレームからの秒数)` を掛けた分だけ近づけます（約 0.17 秒で差が 1/e になる）。角周波数は風で変わらないので、振幅と峰の尖り方だけがなめらかに変わり、波は途切れずに大きくなります。

### 水面の高さ

シェーダーでは、水平の位置 `p`（x と z）から、12 本を足した高さを返します。`L`、`M` は長い 4 本の波数の x と z の成分、`X`、`Z` は中くらいの 4 本、`U`、`W` は短い 4 本で、風で変わらないので、`main.ts` がシェーダーの定数として書き込みます。`v` は毎フレーム送る uniform です。

```wgsl
// 4 本の波の位相をまとめて求める
fn phase(p: vec2f, x: vec4f, z: vec4f, offset: vec4f) -> vec4f {
  return p.x * x + p.y * z + offset;
}

// 峰を尖らせる
fn crest(s: vec4f, c: f32) -> vec4f {
  return s + c * (s * s - .5);
}

fn height(p: vec2f) -> f32 {
  // a は中くらい、b は短い、c は長い波の正弦
  let a = sin(phase(p, X, Z, v.phase1));
  let b = sin(phase(p, U, W, v.phase2));
  // 視点から 14〜65 m で 1 から 0 へ落とす（しけでは距離を 1.32 倍まで延ばす）
  let f = fade(p);
  let c = sin(phase(p, L, M, v.phase0));
  let sharp = v.sharpnessByBand;
  // 短い波は fade を 2 回掛けて、長い波より先に消す
  return f * (dot(v.amplitude0, crest(c, sharp.x)) + dot(v.amplitude1, crest(a, sharp.y))
    + f * dot(v.amplitude2, crest(b, sharp.z)));
}
```

沖では一画素にいくつもの波が重なるので、高さは視点から 65 m までで消しています。法線を求めるときは、長い波と中くらいの波の傾きを `fade()` を掛けずにつかい、波を消しきった沖ではノイズで作った傾きに置き換えます（後述）。

### 視線と水面の交点を探す

画素ごとに、視点から視線をすこしずつ進め、視線の高さが水面の高さを下回ったところを交点にします。高さ場のレイマーチングです。

次の `trace()` は、視点 `eye` と視線の向き `d` を受け取り、交点までの距離を返します。水面に当たらなければ -1 です。`edge` は、水平の距離で 65 m（しけでは最大 1.32 倍）に達するまでの視線の長さで、`fade()` が波を消しきる距離です。

```wgsl
fn trace(eye: vec3f, d: vec3f) -> f32 {
  // 全部の波の峰が重なったときの高さ。これより上に水面はない
  let limit = dot(v.amplitude0 + v.amplitude1 + v.amplitude2, vec4f(1.)) * (1. + .5 * v.sharpnessByBand.x) + .01;
  // 視点が最高点より高く、視線が上を向いていれば当たらない
  if (d.y >= 0. && eye.y >= limit) { return -1.; }
  // 最高点の高さまでは一気に進める
  var t = max(0., (eye.y - limit) / max(-d.y, .000001));
  var lo = t;
  let edge = 65. * distanceScale() / length(d.xz);
  for (var i=0; i<384; i++) {
    let p = eye + d * t;
    // 波を消しきった先は平らな水面（高さ 0）として交点を出す
    if (t >= edge && p.y > 0.) {
      if (d.y >= 0.) { return -1.; }
      return eye.y / -d.y;
    }
    // 上向きの視線が峰の最高点を越えたら、もう当たらない
    if (d.y >= 0. && p.y >= limit * fade(p.xz)) { return -1.; }
    let gap = p.y - height(p.xz);
    // 水面より下に入ったら抜ける
    if (gap <= 0.) { break; }
    lo = t;
    // 水面との高さの差に比例して進む
    let step = gap / (.48 + .8 * storm() + max(0., -d.y));
    // 水面すれすれを浅い角度で進むときは、進む距離の下限を小さくする
    let grazing = abs(d.y) < .14 && gap < .42;
    let stride = select(min(.85, t * t * .00025), min(.18, t * t * .00007), grazing);
    t += max(.008 + stride, step);
  }
  // 最初の 1 歩で水面の下にいたときと、384 歩で水面に入らなかったときは当たらない
  if (t == lo || eye.y + d.y * t > height(eye.xz + d.xz * t)) { return -1.; }
  // 水面の上（lo）と下（t）の間を 4 回半分に分けて狭める
  for (var i=0; i<4; i++) {
    let mid = (lo + t) * .5;
    let p = eye + d * mid;
    if (p.y > height(p.xz)) { lo = mid; } else { t = mid; }
  }
  // 両端の高さの差から、交点を直線で補間する
  let a = eye + d * lo;
  let b = eye + d * t;
  let da = a.y - height(a.xz);
  let db = b.y - height(b.xz);
  return mix(lo, t, clamp(da / max(.00001, da - db), 0., 1.));
}
```

高さの差 `gap` に比例して進むと、水面から遠いところでは大きく、近づくと小さく進みます。ただ、遠くを浅い角度で見る視線は、高さの差が小さいまま長い距離を進むので、1 歩ごとの距離に下限（`stride`）を付けています。下限が大きいと手前の細い峰を飛び越し、奥の波に当たってしまいます。そこで、視線の上下の成分が 0.14 未満で水面に近い（0.42 m 未満）ときだけ、下限を小さくしています。

視点の高さは 1.12 m を中心に ±3.5 cm ほど上下します。風の強さが 0.5 を超えると基準を最大 1.28 m まで上げ、長い波に合わせて上下させます。どの風でも、足元の水面より 0.26 m 以上高く保ちます。視点より高い波もあり得るので、上向きの視線でも、峰の最高点を越えるまでは水面を探します。

### 細波を傾きだけで足す

交点が決まったら、その点の傾きから法線を求めます。12 本の波だけでは水面がなめらかすぎるので、傾きにだけ 36 本の細波を足します。高さには足していないので、交点の探索は重くなりません。

次は法線を求める `normal()` の前半です。`p` は交点の水平の位置、`f` はその位置の `fade()` の値です。`gradient()` は長い波と中くらいの波の傾き（`fade()` を掛けない）、`slope()` は 4 本ぶんの傾きを返します。`footprint` は、その交点で一画素が水面上に占める幅（メートル）で、視点からの距離に比例し、浅い角度で見るほど広くなります（視線の下向きの成分が 0.22 を下回ると、それ以上は広げない）。

```wgsl
// 12 本の波の傾き（短い波は遠くで消す）
var g = gradient(p) + f * slope(phase(p, U, W, v.phase2), v.amplitude2, U, W, v.sharpnessByBand.z);
// 細波の傾きの振幅。風が強いほど大きい
let b = .001 + v.wind * .07;
var lost = 0.; // 一画素に収まらず消した割合
var k = 5.3;   // 細波の波数。1 本ごとに 1.127 倍する
for (var i=0; i<36; i++) {
  let angle = sin(f32(i) * 2.41) * 1.24;
  let dir = vec2f(sin(angle), cos(angle));
  let q = k * dot(p, dir) + sqrt(9.81 * k) * v.time + f32(i) * 17.43;
  // 一画素の幅に対して波長が短い波ほど弱める
  let weight = (1. - smoothstep(.55, 2.8, k * footprint));
  lost += 1. - weight * weight;
  g += dir * (weight * b * cos(q) * (1. + .4 * sin(q)));
  k *= 1.127;
}
```

36 本の波数は 5.3 から 1.127 倍ずつ大きくなり、最後の 1 本は約 350 rad/m（波長約 1.8 cm）です。朝や夜の凪で、低い太陽や月が水面に映るときだけ、さらに 4 本の細波を足して、映り込みを横に細く割ります。

### 一画素より細かい波を、照り返しの広がりに置き換える

遠くの交点では、細波の多くは `weight` が 0 になって消えます。消えた波の傾きをそのまま捨てると、水平線の下に平らな帯が残ります。そこで、消した細波の傾きの分散を、`normal()` の戻り値の 4 つ目（`variance`）に入れて返します。正弦波 1 本の傾きの分散は振幅の 2 乗の半分なので、消した分の分散は `0.5 × b² × lost` です。波を消しきった沖（`f` が 0 のところ）では、12 本の波と細波の傾きの代わりにノイズで作った傾きをつかい、細波 36 本の分散をまるごと足します。凪で足す 4 本の細波も、消した分を同じように足します。

```wgsl
// 細波の消えた分の傾きの分散。沖では 36 本ぶんをまるごと足す
let removed = .5 * b * b * (lost * f * f + 36. * (1. - f * f));
```

太陽の照り返しは、反射の向き `r` が太陽の向き `sun` に近いほど明るくする式で描いています。その式に、この分散（`surface.w`）を入れます。`unresolved` は波を消した割合（`1 - f`）で、`nearby` は昼の照り返しを視点から約 7 m 以内に限る値、`calm` は昼の凪で太陽のまわりの照り返しを弱く鋭くする値です。

```wgsl
// 波を描き切れない沖ほど、分散を大きく効かせる
let variance = surface.w * mix(.012, .29, unresolved);
let diff = r - sun;
// …（時間帯と風の強さから、照り返しの鋭さ sharp を決める）
let spreadLight = 1. + sharp * variance;
// 沖ほど左右の差を大きく見て（最大 2.4 倍）、照り返しを横に細くする
let offset = diff * vec3f(1. + unresolved * 1.4, 1., 1.);
// 分散が大きいほど照り返しは広がり、中心は暗くなる
let sparkle = nearby * mix(1., .12, calm) * exp(-sharp * dot(offset, offset) / spreadLight) / sqrt(spreadLight);
```

照り返しは `exp(-sharp × 反射の向きと太陽の向きの差の 2 乗)` の形で、`sharp` が大きいほど鋭くなります。傾きにばらつきがあるときは、鋭さを `1 + sharp × variance` で割って広げ、そのぶん中心を暗くします。描けない細かな傾きを、照り返しの広がりで表しています。

### 水の色

交点の色は、空の反射と水の中から来る光を、フレネル反射率で混ぜて決めます。

| 何を | どう計算するか |
|---|---|
| フレネル反射率 | Schlick の近似。真上から見たときの反射率を 0.0204（水の屈折率 1.333 から）にし、浅い角度で見るほど空の反射を強くする |
| 水の中の色 | 屈折した視線の向きと、交点が波のどの高さにあるかから水の中を通る距離を見積もり、赤・緑・青ごとに違う割合で減らす |
| 逆光で透ける峰 | 太陽が低く、視線が太陽の向きに近く、交点が波の高いところにあって斜面が太陽の向きへ上っているときに、青緑の光を足す。細波で点滅しないよう、斜面の向きは 12 本の波のうち長い 8 本だけで見る |
| 反射の先の波 | 水平に近い向き（上下の成分が 0.15 未満）へ反射した視線を最大 8 歩たどり、ほかの波に当たったら、その波の色を混ぜる。視点から 6 m を超えると弱め、25 m で 0 にする |
| 遠くのかすみ | 視点からの距離に応じて、空の色へ近づける |

時間帯は、空の色、太陽や月の向き、水の色などを 1 つのまとまりにした 3 組の値で決めています。ボタンを押すと、今の値から選んだ組の値へ、2 秒かけて補間します。

### 波が崩れるときを決める

ここから音です。波音は、海の録音や音声ファイルをつかわず、Web Audio で合成しています。

波が崩れる音を鳴らすかは、視点から沖へ 3 m、左右にそれぞれ 1.5 m の 2 点で、描画と同じ時刻と風の強さから波を調べて決めます。`sampleWaves()` は、その点での水位を、長い波・中くらいの波・短い波の 3 つの帯域ごとに返します。

```ts
export function sampleWaves(time: number, sea: number, x = 0, z = 3) {
  const { amplitude, phase, sharpness } = waveState(time, sea)
  let height = 0
  const bands = sharpness.map((c, band) => {
    let sin = 0
    let cos = 0
    let power = 0
    let weightedK = 0
    for (let i = band * 4; i < band * 4 + 4; i++) {
      const wave = waves[i]
      const a = amplitude[i]
      const q = wave.x * x + wave.z * z + phase[i]
      const s = Math.sin(q)
      sin += a * s
      cos += a * Math.cos(q)
      // 全体の水位には峰を尖らせる項も入れる
      height += a * (s + c * (s * s - 0.5))
      power += a * a
      weightedK += wave.k * a * a
    }
    return {
      height: sin, // 帯域の水位（尖らせる前）
      envelope: Math.hypot(sin, cos), // 波群の大きさ
      k: power ? weightedK / power : 0, // 振幅の 2 乗で重み付けした平均の波数
    }
  })
  return { height, bands }
}
```

`envelope` は、振幅を掛けた 4 本の正弦の和と余弦の和を、直角をはさむ 2 辺とみなした斜辺の長さです。1 本 1 本の峰と谷が通るたびに上下する水位と違い、波群が来ると大きくなり、過ぎると小さくなる値になります。

次の `wavePoint()` は左右の点ごとに関数を 1 つ返し、その関数が 50 ミリ秒ごとに呼ばれて、崩れる音を鳴らすか（`hit`）と、その時点の音の大きさを返します。`t` は描画と同じ、開いてからの秒数、`w` は風の強さ、`at` は AudioContext の時刻、`ready` は鳴らしてよいか（前の崩れから 0.4 秒たっていて、右の点では同じ回に左で鳴っていないこと）です。

```ts
function wavePoint(x: number) {
  const previous = [NaN, NaN, NaN] // 帯域ごとの前回の水位
  const rising = [false, false, false] // 帯域ごとに、水位が上がっていたか
  let start = -Infinity // 最後に崩れた時刻
  let strength = 0
  let duration = 1
  return (t: number, w: number, at: number, ready: boolean) => {
    const { bands } = sampleWaves(t, w, x, 3)
    const long = bands[0]
    let steep = 0
    for (const [i, { height, k, envelope }] of bands.entries()) {
      // 平均面より上で、上がっていた水位が下がり始めた = 峰が通った
      if (rising[i] && previous[i] > 0 && height < previous[i]) {
        // 波数 × 波群の大きさを急さの目安にする。短い波は通る回数が多いので重みを下げる
        steep = Math.max(steep, k * envelope * [1.2, 1, 0.7][i])
      }
      if (height !== previous[i]) rising[i] = height > previous[i]
      previous[i] = height
    }
    // 長い波に乗っているほど崩れやすくする
    const weight = steep + 0.25 * long.k * long.envelope
    const hit =
      ready &&
      steep > 0 &&
      weight > 0.12 &&
      Math.random() < 1.55 * Math.sqrt(w) * (weight - 0.12)
    if (hit) {
      start = at
      strength = Math.min(1, 0.43 + 1.5 * weight)
      duration = 0.65 + 1.1 * strength // 強い波ほど余韻を長くする
    }
    const age = at - start
    // 崩れてから delay 秒後に 0.11 秒で立ち上がり、duration 秒かけて消える
    function pulse(delay: number) {
      const s = Math.max(0, age - delay)
      return (
        strength * Math.min(1, s / 0.11) * Math.max(0, 1 - s / duration) ** 2
      )
    }
    // 中音はすぐ、高い飛沫は 0.18 秒遅らせる
    return { hit, mid: pulse(0), spray: pulse(0.18), swell: long.height }
  }
}
```

波数と振幅の積は、波の傾きの大きさにあたります。峰が通ったときの、その帯域の波群の傾きが大きいほど、崩れる音を鳴らしやすくしています。流体の速さから波が実際に崩れるかを判定しているのではなく、波群の来るタイミングに音を合わせるための目安です。

鳴らすかは乱数で決めるので、同じ波群でも鳴ったり鳴らなかったりします。確率に風の強さ `w` の平方根を掛けているので、凪に近いほど鳴りにくく、風が 0 では鳴りません。左で鳴った回は右では鳴らさず、どちらかで鳴ったら左右とも 0.4 秒は鳴らしません。

### 白色雑音を 5 本の音源に分ける

4 秒分の白色雑音を一度だけ作り、再生の速さと読み始める位置をずらして、5 本の音源で繰り返し鳴らします。それぞれをバンドパスフィルターに通して、受け持つ周波数の帯を分けます。

| 音源 | 中心の周波数 | 左右の位置 | 受け持つ音 |
|---|---|---|---|
| `deep` | 105〜160 Hz | 中央 | 低い波音。左右の長い波が持ち上がるとすこし大きくする |
| `foam` | 660 Hz 前後で、波が崩れると上がる | 崩れた側へ寄せる | 絶えず寄せる波の音と、波が崩れる音 |
| `air` | 約 430〜620 Hz | すこし右 | 風。1.2〜4.3 秒ごとに強さを変える |
| `left`、`right` | 約 2700〜3600 Hz | 左、右 | 高い水音と、崩れたあとの飛沫 |

音量・中心の周波数・左右の位置（`foam` だけ）は、50 ミリ秒ごと（毎秒 20 回）に `setTargetAtTime()` で目標の値へ近づけます。5 本の音源は鳴らしたままにして、これらの値だけを動かします。最後に、重なってもピークが -3 dBFS を超えないよう、`WaveShaperNode` で大きいところだけを丸めています。

しけでは、ふだん鳴っている高音を下げています。波が崩れたときの飛沫の音と、崩れていないときとの差を大きくするためです。夜は高音を弱め、低い波音を残します。

`wavePoint()` の `mid` は `foam` の音量と周波数に、`spray` は同じ側の `left` か `right` の音量と周波数に足します。中音が立ち上がってから 0.18 秒遅れて高い音が重なるので、波が崩れてから飛沫が散る順に聞こえます。

### 凪の「ちゃぷ」

崩れる音とは別に、ときどき手前で小さな水音を鳴らします。1.35〜4.05 秒ごとに鳴らすかを決め、崩れる音が鳴っている間は鳴らさず、風が強いほど間引くので、凪でいちばんよく聞こえます。

1 回の水音は、0.32 秒のバッファに 2〜4 粒の音を書いて作ります。最初の粒は、雑音を共振させた短い音です。後の粒には、鳴っている間に音程が上がる正弦波を混ぜます。基準の音程は 440〜900 Hz の間から毎回選び、粒の間隔と左右の位置も毎回変えます。

### 音を鳴らし始めるとき

ページを開いただけで音が鳴らないよう、AudioContext はスピーカーをはじめて押したときに作ります。合成の処理（`sound.ts`）もそのときに読み込みます。`sound` はスピーカーのボタン、`root` はデモ全体の要素、`current` は補間中の時間帯の値です。

```ts
sound.onclick = async () => {
  sound.disabled = true
  let ctx: AudioContext | undefined
  try {
    ctx = new AudioContext()
    // iOS では、読み込みを待つ前に、押した操作の中で音を 1 つ再生しておく
    const unlock = ctx.createBufferSource()
    unlock.buffer = ctx.createBuffer(1, 1, ctx.sampleRate)
    unlock.connect(ctx.destination)
    unlock.start()
    const [, { mountSound }] = await Promise.all([
      ctx.resume(),
      import('./sound'),
    ])
    // 読み込んでいる間に描画が失敗していたら、音も作らない
    if (root.classList.contains('is-unsupported')) return void ctx.close()
    // 音は、50 ミリ秒ごとにこの関数で、描画中の時刻・風の強さ・時間帯（光の高さと夜の割合）を読む
    disposeSound = mountSound(ctx, sound, () => ({
      time,
      wind,
      light: current.light,
    }))
  } catch {
    void ctx?.close()
    sound.ariaPressed = 'false'
    sound.disabled = true
  }
}
```

`time` と `wind` は描画のループが進めている秒数と風の強さです。音では値を書き換えず、同じ値を読みます。もう一度押すと音量を下げてから AudioContext を止めます。タブが裏に回ったときや、埋め込んだ iframe が画面の外に出たときも止め、音がオンのまま戻ったときだけ再開します。

動きを減らす設定（`prefers-reduced-motion`）のときは、絵を 1 枚で止めます。音をオンにすると、音だけ時刻を進めるので、止まった絵のまま、波音の強弱は聞こえます。

### 描く画素数

Apple M5 Max の Chrome で測ると、1 フレームの描画用の JavaScript は平均約 0.11 ms、GPU の描画は約 0.94〜2.06 ms です。交点の探索と反射の計算は GPU で動いているので、JavaScript を WebAssembly に移しても GPU の時間は減りません。

GPU の時間は、描く画素数でほぼ決まります。しけで音を切り、画面を 1440×900 から 1024×640 に縮めると、1.60〜1.75 ms が 1.08 ms になります。探索の歩数の上限や細波の本数を減らしても、ほとんど変わりません。そこで内部の解像度は、デバイスピクセル比を 1.5 までにし、全体で約 120 万画素を超えないように抑えています。

## 参考にしたもの

- [Measurements of Wind-Wave Growth and Swell Decay during the Joint North Sea Wave Project (JONSWAP)](https://repository.tudelft.nl/record/uuid%3Af204e188-13b9-49d8-a6dc-4fb7c20562fc)
- [Ocean-Wave Spectra（Introduction to Physical Oceanography）](https://geo.libretexts.org/Bookshelves/Oceanography/Introduction_to_Physical_Oceanography_%28Stewart%29/16%3A_Ocean_Waves/16.4%3A_Ocean-Wave_Spectra)
- [Effective Water Simulation from Physical Models（GPU Gems）](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models)
- [Real-time Realistic Ocean Lighting using Seamless Transitions from Geometry to BRDF](https://doi.org/10.1111/j.1467-8659.2009.01618.x)
- [LEAN Mapping](https://userpages.cs.umbc.edu/olano/papers/lean/)
- [Multiscale Measurements of Ocean Wave Breaking Probability](https://digitalcommons.uri.edu/gsofacpubs/1332/)
- [Observed Variation in the Decay Time of Oceanic Whitecap Foam](https://doi.org/10.1029/2012JC008147)
- [Physically-Based Models for Liquid Sounds](https://persianney.com/kvdoelcsubc/publications/prep04.pdf)
