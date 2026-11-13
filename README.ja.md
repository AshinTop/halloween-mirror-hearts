[English](README.md) | [简体中文](README.zh-CN.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [日本語](README.ja.md)

# 👻 Moonlit Mirrors — ふたりのおばけのハロウィン恋愛パズル

**小さなおばけがふたり。動かす方向はひとつ。一緒に帰れる道を探そう。** Moonlit Mirrors は [Love Game](https://love-game.org/) のために作られた、オリジナルのハロウィンパズルです。青い Luna とピンクの Rose を、対になった部屋から導きます。壁と鏡を利用して足並みをそろえると、やさしい再会が待っています。

**[今すぐ遊ぶ](https://crazy3d.org/halloween-mirror-hearts)** · [ハロウィンゲーム集](https://github.com/AshinTop/halloween-games) · [埋め込みガイド](EMBEDDING.md) · [設計ノート](DESIGN.md)

**README の言語：** English、简体中文、Español、Português (Brasil)、日本語。**ゲーム内の表示は英語と簡体字中国語のみ**です。日本語などの README があっても、ゲームのメニューがその言語に対応しているわけではありません。

![Luna と Rose の部屋、ハートの出口が並ぶ Moonlit Mirrors のハロウィンパズル](docs/images/gameplay.jpg)

## ふたつの心のためのパズル 🎃

- **5×5 の部屋が 12 組**。全問に検証済みの解答と正確な最少手数があります。
- 鏡の動き、共有の鍵、後半で登場する横移動の切り替え。
- 無制限の取り消し、やり直し、部屋選択、現在の状態から解くヒント。
- オリジナル SVG のおばけ、任意の音、ローカル記録、ハグとキスのクリア演出。

## 部屋の仕組み

方向を入力すると、ふたりが同時に動こうとします。鏡モードでは上下は同じ方向、左右は逆方向です。片方が壁にぶつかると、そのおばけだけが止まり、もう片方は動けます。この差を使って位置を合わせましょう。

**ふたりが同時に、それぞれのハートの扉に立つ**とクリアです。鍵のある部屋では先に鍵を取る必要があります。部屋 4 からは鍵の仕掛けが登場し、取った一手が終わってから両側の鍵付きゲートが開きます。鍵を取る途中で、まだ閉じたゲートを通ることはできません。

部屋 7 からの**位相切り替え**では、横方向を鏡の動きと同方向の動きに切り替えます。切り替えにも 1 手を使います。後半の最短ルートには、この操作が含まれます。

正確な最少手数なら星 3 つ、目標の 1.5 倍を切り上げた手数以内なら 2 つ、それ以外のクリアは 1 つです。時間切れや強制的な失敗はありません。ヒントを使っても星は減りません。

## 操作

| 操作 | マウス・タッチ | キーボード |
|---|---|---|
| ふたりを動かす | 方向ボタン、またはおばけの隣のマス | 矢印 / W A S D |
| 取り消し | ボタン | Z |
| 次の解答手順 | ヒント | H |
| 位相切り替え | 解放後のボタン | ボタン外で Space |
| やり直し・部屋選択 | 画面の操作欄 | Tab と Enter |

Rose の隣を押した場合は、彼女が画面上で動く方向に入力を変換します。小さな埋め込み画面では方向ボタンが分かりやすい操作方法です。

ヒントは**現在のふたりの位置、鍵、位相**から、残りの最短ルートを探して次の一手を示します。その状態から解けない場合は、取り消しややり直しを使ってください。

## たどり着いた先の再会

クリアすると、星をつけた Luna とリボンの Rose がふわりと近づき、腕を回してハグ。小さなキスとハートの吹き出しのあと、寄り添う姿で落ち着きます。演出は約 2.8 秒で、次の部屋や閉じるボタンはすぐに使えます。動きを減らす設定では静かなハグの絵になります。ルール、手数、星は変わりません。

最少クリア手数と設定はブラウザーに保存します。再読み込みでは選んだ部屋を最初から始め、途中の位置は復元しません。[部屋 9 のリンク](https://halloween-mirror-hearts.crazy3d.org/#room=9) は開始する部屋を共有するもので、プレイの再生ではありません。

## よくある質問

**オンライン協力プレイですか？** ひとつの端末で遊ぶパズルです。ひとりでも、隣の人と相談しながらでも楽しめます。

**片方だけ動いたのはなぜ？** それぞれの部屋の壁が別々に判定されるためです。

**試行錯誤やヒントで不利になりますか？** 取り消しは無制限で、ヒントによる星の減点もありません。星は完成時の手数で決まります。

## スクリーンショットと動画

![ふたつの部屋と方向ボタンを配置した Moonlit Mirrors のコンパクト画面](docs/images/mobile.jpg)

実際のブラウザーで、小さな iframe 内の画面を撮影しています。画面構成を示す画像であり、実機スマートフォンの性能テストではありません。

[24 秒の紹介動画を見る](https://halloween-mirror-hearts.crazy3d.org/intro.html) · [字幕付き MP4 をダウンロード](docs/media/intro.mp4)。無音の動画は実際のゲーム画面を並べた紹介で、連続したプレイの録画ではありません。画像や動画は撮影時点の画面を記録しており、その後の演出変更が含まれない場合があります。

## 自分のサイトに埋め込む

プレイヤー向けページ：[Crazy3D で遊ぶ](https://crazy3d.org/halloween-mirror-hearts)。埋め込みには Crazy3D の紹介ページではなく、ゲームの直接 URL `https://halloween-mirror-hearts.crazy3d.org/` を使用してください。下の iframe 例ではゲームのサブドメインを使用しています。

```html
<iframe src="https://halloween-mirror-hearts.crazy3d.org/"
  title="Moonlit Mirrors"
  style="display:block;width:100%;height:521px;border:0"
  allow="fullscreen" allowfullscreen></iframe>
```

想定する親サイトの枠は、833×521 のデスクトップ、356×280 と 326×280 の Love Game 小型枠、390×650 の縦長、844×340 の横長です。小さい枠では方向ボタンを使い、余裕があれば高さを増やしてください。小型ダイアログも操作ボタンを保ち、必要に応じて内部をスクロールできます。

公開版は、この GitHub リポジトリと連携して Cloudflare にデプロイされています。iframe に高さを指定し、親サイトのツールバー用の領域も確保してください。全画面ボタンは親サイト側で用意できます。詳細は [EMBEDDING.md](EMBEDDING.md) を参照してください。

## ローカルで実行・確認する

```sh
python3 -m http.server 4173
```

リポジトリのルートでサーバーを起動し、[http://localhost:4173/](http://localhost:4173/) を開きます。静的なゲームなので、ビルドや依存パッケージのインストールは不要です。`file://` では ES モジュールが読み込めない場合があるため、HTTP(S) を使用してください。テストには Node.js が必要です。

```sh
npm test
```

**12 件のテスト**で、正確な探索距離、全問の解答、鏡方向、別々の壁判定、鍵の開く時点、切り替えの手数、状態変更後のヒント、取り消し、星、状態検証を確認します。

ゲームのソースはアカウント、外部 API、広告 SDK、外部素材 CDN を必要としません。記録はブラウザー内に保存され、クラウド同期はありません。Cloudflare が独自のホスティング用スクリプトやリクエストログを追加する場合があります。任意の合成音声はブラウザーの再生許可に従います。

## 月明かりの下でもうひと遊び 🍬

- [Haunted Hearts](https://crazy3d.org/halloween-love-game) · [ソース](https://github.com/AshinTop/halloween-love-game) — 二人のおばけ、仕掛け扉、共有するランタン.
- [Ghost Lanterns 3D](https://crazy3d.org/halloween-3d) · [ソース](https://github.com/AshinTop/halloween-3d) — 連動するランタンの立体 Lights Out.
- [Pumpkin Shift](https://crazy3d.org/halloween-pumpkin-shift) · [ソース](https://github.com/AshinTop/halloween-pumpkin-shift) — Moon Glide を使う数字スライドパズル.
- [Witch’s Potion Match](https://crazy3d.org/halloween-potion-match) · [ソース](https://github.com/AshinTop/halloween-potion-match) — 材料を 3 つそろえてレシピとろうそくを完成.

## 制作クレジットと応援

**AshinTop の Midnight Candy Club** のために、人が方向づける AI との協働で企画、プログラミング、文章、テスト、レビューを行いました。オリジナルの絵と合成音は、このプロジェクト向けに制作しています。[設計ノート](DESIGN.md) もご覧ください。

楽しめたら、**[GitHub で Moonlit Mirrors に Star を付けてください](https://github.com/AshinTop/halloween-mirror-hearts)**。あとで見つけやすくなり、更新を追う目印にもなります。不具合の報告には、ステージやモード、ブラウザー、画面サイズ、再現手順を添えると助かります。[ハロウィンゲームの全コレクション](https://github.com/AshinTop/halloween-games) もどうぞ。
