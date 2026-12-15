# ドパッと射的 / Dopa-tto Shateki
 
[日本語](#日本語) | [English](#english)
 
---
 
<a id="日本語"></a>
 
# 日本語
 
**撃って壊して、強くなる。** ブラウザで遊べる、3D一人称・ローポリの射的ローグライクです。
 
> 企画・原案：hb24a065-ui ／ 制作支援：AI「Claude」（Anthropic）
 
## 遊ぶ
 
- GitHub Pages：https://hb24a065-ui.github.io/Dopa-tto-Shateki/
- claude.ai Artifact：https://claude.ai/artifact/4tDbDQMyuQ3e28DcZ5tPLB
 
インストール不要・無料。PCのブラウザ（マウス操作）向けです。進行データはブラウザの localStorage に保存されます。
 
## 操作
 
| 操作 | 内容 |
|---|---|
| マウス | 照準 |
| 左クリック | 発射 |
| R | リロード |
| 右クリック | ズーム（スナイパー） |
| Q | 必殺技 |
| Esc | 一時停止 |
| Tab | 練習パネル（練習場・チュートリアル） |
 
キー割り当てなどは、ゲーム内の「設定」から変更できます。
 
## ゲームの特徴
 
- **スコアボーダー式**：開始20秒後から25秒おきに判定し、基準スコアに届かないと終了します。基準の2倍を稼げば先取りで次へ進めます。結果は「ボーダーN突破」で表示されます。
- **組み合わせの自由度**：12種類の武器、22種類の必殺技（標準12＋ガチャ専用10）、18種類の強化（属性3種・ボス産のレア強化を含む）。
- **8つのエリア**：縁日／荒野の酒場／トロッコ渓谷／水族館／洋館／遊園地コースター／練習場／チュートリアル。
- **変化の仕掛け**：ボス4種、ランダムイベント8種、ルート分岐3種、洋館の停電。
- **やり込み**：銃の強化、共通強化8種、ガチャ29種、カスタマイズ、記録・ランキング。
- **外部素材なし**：BGM・SEはWebAudioで合成、アイコンはSVG。
 
## 技術
 
- three.js r128（CDNから読み込み）
- 単一の `index.html`（HTML／CSS／JavaScript）
- ビルド不要。`index.html` をブラウザで開くか、簡易サーバーで配信してください。ネット接続（CDN）が必要です。
 
```bash
python3 -m http.server 8000
# http://localhost:8000/ を開く
```
 
## ファイル構成
 
```
index.html   ゲーム本体
README.md    このファイル（日本語・English）
LICENSE      ライセンス・利用条件
```
 
## 現状と既知の点
 
- 数値（ボーダー式、必殺技の強さ、ルート倍率など）は暫定で、調整を続けています。
- 実機での長時間プレイ、3D描画の見た目、BGMの音の出来は、十分に確認できていません。
- AIを使って制作しているため、想定しない表現や不具合が含まれる可能性があります。
 
## ライセンス・利用条件
 
**オープンソースライセンスではありません（All Rights Reserved）。** 詳細は [LICENSE](LICENSE) と、ゲーム内の「利用規約・クレジット」を確認してください。
 
- プレイ配信、動画投稿、スクリーンショットの公開は、連絡不要で自由に行えます。
- ソースコードや素材の複製・転載・再配布、改造・改造版の公開、二次利用はできません。
- 政治利用やテロ・違法行為への利用はできません。
 
> GitHub上での閲覧と、GitHubの利用規約が認めるフォークは、このライセンスの例外として扱います。
 
## クレジット
 
- 企画・原案：hb24a065-ui
- 制作支援：AI「Claude」（Anthropic）
- 3Dライブラリ：[three.js](https://threejs.org/)（MIT License）
 
[↑ English はこの下です](#english)
 
---
 
<a id="english"></a>
 
# English
 
**Shoot, smash, and grow stronger.** A browser-based first-person 3D low-poly shooting-gallery roguelike. The in-game UI is Japanese only.
 
> Concept and original idea: hb24a065-ui / Development support: AI "Claude" (Anthropic)
 
## Play
 
- GitHub Pages: https://hb24a065-ui.github.io/Dopa-tto-Shateki/
- claude.ai Artifact: https://claude.ai/artifact/4tDbDQMyuQ3e28DcZ5tPLB
 
No install, free. Designed for desktop browsers with a mouse. Progress is saved in the browser's localStorage.
 
## Controls
 
| Input | Action |
|---|---|
| Mouse | Aim |
| Left click | Fire |
| R | Reload |
| Right click | Zoom (sniper) |
| Q | Ultimate |
| Esc | Pause |
| Tab | Practice panel (practice range / tutorial) |
 
Key bindings and other options can be changed in the in-game settings.
 
## Features
 
- **Score border system**: A check happens 20 seconds in, then every 25 seconds. If your score is below the border, the run ends. Earn double the border to advance early. Results show how many borders you cleared.
- **Build variety**: 12 weapons, 22 ultimates (12 standard + 10 gacha-only), and 18 upgrades (including 3 elements and boss-drop rare upgrades).
- **8 areas**: Festival, Wild West Saloon, Mine Cart Canyon, Aquarium, Mansion, Amusement Park Coaster, Practice Range, Tutorial.
- **Variety**: 4 boss types, 8 random events, 3 route branches, and a mansion blackout.
- **Long-term play**: gun upgrades, 8 shared upgrades, 29 gacha prizes, customization, records and rankings.
- **No external assets**: BGM and sound effects are synthesized with WebAudio; icons are inline SVG.
 
## Tech
 
- three.js r128 (loaded from a CDN)
- A single `index.html` (HTML / CSS / JavaScript)
- No build step. Open `index.html` in a browser, or serve it locally. An internet connection (for the CDN) is required.
 
```bash
python3 -m http.server 8000
# open http://localhost:8000/
```
 
## Files
 
```
index.html   The game
README.md    This file (Japanese / English)
LICENSE      License and terms of use
```
 
## Status and known issues
 
- Numbers (border formula, ultimate strength, route multipliers, etc.) are provisional and still being tuned.
- Long play sessions, 3D visual quality, and BGM quality have not been fully verified on real devices.
- Because the game was built with AI assistance, it may contain unexpected text or bugs.
 
## License and terms
 
**This is not open-source software (All Rights Reserved).** See [LICENSE](LICENSE) and the in-game terms of use.
 
- Streaming, video posting, and sharing screenshots are free, with no need to ask.
- Copying, reposting, or redistributing the source code or assets, modifying them or publishing modified versions, and any derivative use are not permitted.
- Use for political activity, terrorism, or illegal acts is not permitted.
 
> Viewing on GitHub and forking as allowed by GitHub's Terms of Service are treated as exceptions to this license.
 
## Credits
 
- Concept and original idea: hb24a065-ui
- Development support: AI "Claude" (Anthropic)
- 3D library: [three.js](https://threejs.org/) (MIT License)
 
[↑ 日本語は上です](#日本語)
 
