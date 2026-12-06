# Abbild ～ 古の迷宮と勇者の魂 ～

**体で遊ぶ、100 階層のダンジョン RPG。**
心拍・振り・傾き・息で戦う自作コントローラーにも、ふつうのキーボード・ゲームパッドにも対応しています。

**▶ ブラウザーで遊ぶ: https://haru-ki417.github.io/Abbild/** 　パソコンはキーボード・ゲームパッド、スマホ・タブレットは画面のボタンで遊べます（インストール不要）。

![タイトル](docs/screenshots/01-title.jpg)

| 戦闘 | ボス |
| --- | --- |
| ![戦闘](docs/screenshots/10-battle-command.jpg) | ![ボス](docs/screenshots/16-boss.jpg) |
| **瞑想（呼吸のガイド）** | **凝視（心拍検知）** |
| ![瞑想](docs/screenshots/15-challenge-meditation.jpg) | ![凝視](docs/screenshots/18-enemy-skill-running.jpg) |

## どんなゲームか

- 地下 1 階から 100 階まで、1 階ごとに 1 戦。10 階ごとにボス、最深部に真・魔王。
- 10 種類のバイオーム（平原・火山・氷河・砂漠・毒の沼・神殿・暗黒の洞窟・神界・魔界・終焉）。場所ごとに効果と弱点の属性がある。
- 敵は 100 種類以上。曜日限定（花金スライム・ブルーマンデー・サンデー・デビル）や、ネタ枠（お母さん・締め切り・開発者の怨念）も出る。
- **体を使うミニゲーム 20 種類**
  - 敵の凝視：心を静めて気配を消す
  - 居合い：合図の瞬間に反応する
  - 心眼：暗闇で光と音を頼りにかわす
  - 宝箱の解錠、吊り橋、釣り、錬金、鍛冶、交渉、第六感、蘇生など
- 最初の能力はキャラ作成時の測定で決まる。
  - 心＝体力：心拍、または鼓動のリズム
  - 技＝素早さ：振った回数
  - 力＝攻撃力：連打した回数
- 難しさは 3 段階。蘇生のチャンスの回数がちがう。

## 操作

| 操作 | キーボード | ゲームパッド | 自作コントローラー |
| --- | --- | --- | --- |
| 選ぶ | ↑↓←→ / WASD | 十字キー・左スティック | 方向ボタン |
| 決定 | Z / Enter / Space | A | 決定ボタン |
| もどる | X / Backspace / Esc | B | もどるボタン |
| メニュー | Esc / Tab | START | － |
| 振る | ← → を交互に押す | スティックを左右にはじく | 本体を振る |
| 傾ける | ← → を押し続ける | スティック | 本体を傾ける |
| 息 | C を押し続ける | Y | 湿度センサーに息を吹きかける |
| 心拍 | 呼吸のガイドに合わせて決定を押す・離す／連打で高ぶる | 同左 | 心拍センサー |
| 画面の切り替え | F11 / Alt+Enter | － | － |

マウスでもメニューを選べます。

## ブラウザー版

https://haru-ki417.github.io/Abbild/ を開いて「はじめる」を押すだけで遊べます。Windows 版と **同じゲームのソース** を、MonoGame 互換の [KNI](https://github.com/kniEngine/kni)（WebGL・WebAudio）と Blazor WebAssembly で動かしています。

![ブラウザー版（スマホ）](docs/screenshots/30-web-phone.jpg)

- **操作**: キーボード・ゲームパッド（ブラウザーの Gamepad API）・マウスは Windows 版と同じ。スマホ・タブレットでは十字キー（斜めも可）と「決定・もどる・息・メニュー」のボタンを画面に出す（右上のボタンで出し入れ）。横向き・全画面にして遊ぶ
- **セーブ**: 冒険の書と設定は、そのブラウザー（localStorage）にだけ残る。ゲームは Windows 版と同じくファイルに書き、変わったものを 1 秒ごとに写す。機種変更や別のブラウザーへは、はじめの画面の「セーブの引き継ぎ」でファイルに書き出し、新しい端末で読み込めば移せる（同じ名前のセーブを上書きするときは確認する）
- **BGM はなし**: OpenTracks の規約で音源を公開の場所に置けないため、ブラウザー版には入れていない（効果音はプログラムで合成しているので鳴る）
- **自作コントローラーは使えない**: ブラウザーからはシリアル通信のポートを開けないため。体の入力は、キーボードなどの代わりの操作（上の「操作」の表）で行う
- 絵とフォントは最初に読み込み、一度読んだらオフラインでも遊べる（Service Worker）

Windows 版との違いは、`src/Abbild.Web/Platform/SerialLink.cs`（シリアル通信の置きかえ）と、`#if BLAZORGL` の 2 か所（画像の透明度のかけ方・終了の処理）、`Engine/PlatformHooks.cs`（画面のボタン・全画面の入口）だけです。

## 自作コントローラー（任意）

`firmware/AbbildController/AbbildController.ino` が対応するスケッチです（部品と配線は [firmware/README.md](firmware/README.md)）。
WinForms 版のころの形式（`pulse,sw,x,y,z,temp,hum`）も読めるので、前のコントローラーもそのまま使えます。
つなぐと自動でポートを探します。値は「せってい → センサーの確認」で見られます。

## 作り（開発者向け）

```
src/Abbild.Core/   ルールだけの部分（画面に依存しない。テスト対象）
  Battle.cs          戦闘のルール（出来事のリストを返す）
  Challenges.cs      ミニゲーム 20 種類（入力 → 判定）
  Body.cs            体の入力の形・キーボード用の心拍シミュレーション
  ControllerProtocol.cs  コントローラーとの通信形式（v1 / v2）
  Enemies.cs / Items.cs / Skills.cs / Hero.cs / Persistence.cs
src/Abbild/        MonoGame（DesktopGL）の画面
  Scenes/            タイトル・キャラ作成・迷宮・ゲームオーバー・エンディング・設定
  Ui/ChallengeView.cs  ミニゲームの表示
  Controller/        シリアル通信・体の入力をまとめる
  Engine/            描画・音（BGM はその場で読み出し、効果音は合成）・入力
src/Abbild.Web/     ブラウザー版（同じゲームのソースを KNI + Blazor WebAssembly で動かす）
tests/Abbild.Tests/ 単体テストと、自動プレイヤーによる難しさの確認
tools/prepare_assets.py  元の素材から画像・音を作る（透過・縮小・Ogg 化）
tools/pack_bgm.py  BGM（Ogg）を Content/bgm.dat にまとめる
firmware/          Arduino のスケッチ
```

> **このリポジトリには BGM が入っていません。** BGM は [OpenTracks（旧 DOVA-SYNDROME）](https://opentracks.com/) の曲で、その規約により音源を公開の場所に置けないためです。BGM なしでもそのまま遊べます。BGM を入れるときは、OpenTracks から曲をダウンロードして Ogg Vorbis にし、`title.ogg` `dungeon.ogg` `ending.ogg` `gameover.ogg` という名前でフォルダーにまとめてから、`python3 tools/pack_bgm.py <そのフォルダー> src/Abbild/Content/bgm.dat` を実行してください（`bgm.dat` は .gitignore 済み）。

```bash
dotnet build Abbild.slnx
dotnet test --solution Abbild.slnx
dotnet run --project src/Abbild                # 遊ぶ
dotnet run --project src/Abbild -- --windowed  # ウィンドウで起動
# ブラウザー版（out/wwwroot をそのまま置けば動く。wasm-tools が必要）
dotnet workload install wasm-tools
dotnet publish src/Abbild.Web -c Release -o out
# 配布用（Windows、.NET のインストール不要）
dotnet publish src/Abbild -c Release -r win-x64 --self-contained -o publish/Abbild
```

動作確認用の起動オプション:

- `--snapshots <フォルダー>`：決まった画面を順に撮影する
- `--autoplay <秒>`：でたらめな操作で遊び続ける（落ちないことの確認）
- `--snapshots <フォルダー> --only fx`：戦闘の演出を種類ごとに撮影する
- `--snapshots <フォルダー> --only challenges`：ミニゲームの画面を種類ごとに撮影する
- `--snapshots <フォルダー> --only motion`：動き（演出）を数フレームおきに撮影する
- `--data <フォルダー>`：セーブの置き場所を変える

難しさは自動プレイヤー（`tests/Abbild.Tests/Bot.cs`）で何百回も遊ばせて調整しています。ミニゲームの成功率が 6 割の人でのクリア率は次のとおりです。

| 難しさ | クリア率 |
| --- | --- |
| やさしい | 約 9 割 |
| ふつう | 約 5 割 |
| きびしい | 1 割未満（成功率 9 割の人で約 5 割） |

セーブ・設定は `%APPDATA%\Abbild` に保存されます。冒険の書は 3 冊（`adventure1.json`〜`adventure3.json`）で、前の版の `adventure.json` は最初に起動したときに 1 冊目へ移ります。

## 素材と権利

[docs/ASSETS.md](docs/ASSETS.md) にまとめています（販売前に確認が必要なものも書いてあります）。

## ライセンス

プログラム © 2026 Haruki Takahashi. All rights reserved.
ソースコードは見てもらうために公開しています。改変・再配布・販売はできません。
使っているライブラリ・フォントは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
