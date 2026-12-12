# ONE STROKE JAPAN — 都道府県を一筆で描く

見ないで、一筆で。今日の都道府県を記憶だけで描いて、一致率%で採点されます。

- **デイリー**: 日付シードで毎日1県（全員同じ）、1日1回、ストリーク記録
- **練習モード**: ランダムな都道府県で何度でも
- **採点**: 位置・大きさを正規化し、本物のシルエットとの重なり（IoU）で%表示、S/A/B/C/Dランク
- **共有**: スコアカードPNG＋ネタバレなし絵文字グリッドでXへ
- 47都道府県の簡易シルエット内蔵、単一HTML・依存ゼロ

遊ぶ: https://kurimob-cmd.github.io/OneStrokeJapan/

都道府県の形は、国土地理院「[地球地図日本](https://www.gsi.go.jp/kankyochiri/gm_jpn.html)」を [dataofjapan/land](https://github.com/dataofjapan/land) 経由で簡略化したものです（各県の最大陸地部分）。
