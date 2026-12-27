# TraceMate[AniMusica-Ⅱ]

Maya 向けアニメーション学習ヘルパー（Windows）。  
製品名: **TraceMate[AniMusica-Ⅱ]**（旧称 Trace Mate）

ソースコードは非公開です。配布物はコンパイル済みの `.pyc` とインストーラのみです。

![Step UI 全体](docs/images/03_overview_steps.png)

## 解説ビデオ

- **[コンテ撮ビデオの作成](https://youtu.be/apx12oGeUKw)**（YouTube）
- 内容の時間付き解説: **[コンテ撮ビデオの作成 — 解説](docs/conte_video_guide.md)**（初期セットアップ〜尺調整・カメラパン・シーン分割・書き出し）

## 新規機能_v0.1.7

**更新日:** 2026-12-26

### 修正・改善

- **v0.1.6 の不具合修正**（Install `016b`／Maya 2025・2026・2027）
- 配布パッケージを差し替え。ダウンロードは最新 Release の年別 zip を使ってください

Release: [v0.1.7](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.7)

---

## 前回: 新規機能_v0.1.6


**更新日:** 2026-12-25

### 新機能・変更

- **TAG 編集の拡張** … タグを **通常 / カメラA / カメラB / コンテ** の4種類に分類し、色分け。Shift で複数選択。同一フレームに異なる種類のタグを置ける。種類ごとに移動・削除できる
- **ローカルダイナミックペアレント** … 従来のロケーターに加え、箱型コントローラー・寸法調整・回転リング・子の固定・ピボット編集／アニメを追加
- **ベイクの拡張** … 少数キーベイク、フルベイク、解除時ベイク。不要キー判定の改善、再確認・再試行、問題フレームの表示
- **終了ボタン（×）** … 言語切替の右。タイマー・監視の停止、Tab / S の復元、一時キャッシュ消去など
- **起動時のシーン情報復元** … カメラ・タグ・RIG・キー・ダイナミックペアレントの親子関係を可能な限り復元
- **メニュー名称の変更**（並び順は維持）
  - 0) シーン設定 → **シーンセットアップ**
  - 1) セットアップ → **REFカメラセットアップ**
  - 4) ダイナミックペアレント → **ローカルダイナミックペアレント**
- 配布パッケージ更新（Install `016`／Maya 2025・2026・2027）

![タグ種類の切替](docs/images/28_tag_types.png)

![メニューと終了ボタン](docs/images/02_step_list.png)

![ローカルダイナミックペアレント](docs/images/29_local_dynparent.png)

### 修正・改善

- **カメラタグが表示されない不具合**を修正
- **カメラタグの識別処理**を改善
- Tab 操作後の追従処理を改善
- アニメーションカーブの評価停止

### 廃止

- **ツイン機能**（同じリグにロケーターを2つ）
- **親オブジェクトの自動入れ替え**

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) に TAG 種類、ローカルダイナミックペアレント、ベイク、終了、起動時復元、メニュー名称を反映

Release: [v0.1.6](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.6)

---

## 前回: 新規機能_v0.1.5

**更新日:** 2026-12-18

### 新機能・変更

- **コンテレイヤー周りの操作性を調整** … 通常タグ／コンテタグの切り替え、隣のタグへの移動、コンテコマ固定・追加削除を整理
- 配布パッケージ更新（Install `015`／Maya 2025・2026・2027）

![コンテレイヤー操作](docs/images/27_conte_layer_ui.png)

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) にコンテレイヤー操作（通常／コンテ切替・隣タグ移動など）を追記

Release: [v0.1.5](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.5)

---

## 前回: 新規機能_v0.1.4

**更新日:** 2026-12-17

### 新機能・変更

- **コンテタグ周りの改善** … カットタグの扱いを整理・安定化
- **＋コンテタグ / －コンテタグ** … ダッシュボード（タグモード）にコンテ専用の追加・削除ボタンを追加  
  - **＋コンテタグ** … 今のフレームにコンテタグを追加し、コンテカメラ（絵の切り替え）にもキーを打つ  
  - **－コンテタグ** … 選んだコンテタグだけを消す（キーは残す。通常タグには効かない）
- 配布パッケージ更新（Install `014`／Maya 2025・2026・2027）

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) にコンテタグ追加・削除ボタンの説明を追加

Release: [v0.1.4](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.4)

---

## 前回: 新規機能_v0.1.3

**更新日:** 2026-12-11

### 新機能・変更

- **シーン設定の強化** … 0) シーン設定まわりの使い勝手を向上
- **コンテ撮作成の強化** … カット尺の指定を容易化（取り込み後の尺調整を含む）
- 配布パッケージ更新（Install `013`／Maya 2025・2026・2027）

### 修正・改善

- **カメラ機能の安定化**

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) に v0.1.3 の内容を反映
- 解説ビデオ **[コンテ撮ビデオの作成](https://youtu.be/apx12oGeUKw)** へのリンクを追加（README・マニュアル）

Release: [v0.1.3](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.3)

---

## 前回: 新規機能_v0.1.2

**更新日:** 2026-12-08

### 新機能・変更

- **製品名を TraceMate[AniMusica-Ⅱ] に変更**（UI 表示名・ドキュメントを統一）
- **タイミング調整のタグ選択を強化** … 記録に使うタグ／外すタグをタイムライン上で選びやすくした  
  - **Shift** … 選択を追加  
  - **Alt** … 選択を解除  
  - 外したタグは前後に合わせて割合で動き、Shift+クリックで戻せる  
- 配布パッケージ更新（Install `012`／Maya 2025・2026・2027）

### 修正・改善

- **カメラ周りのバグ修正**
- 本体ビルドの更新（v0.1.1 以降の修正を含む最新 `.pyc`）

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) の製品名表記を **TraceMate[AniMusica-Ⅱ]** に更新
- タイミング設計に **タグ選択（Shift / Alt）** の説明と画像を追加

Release: [v0.1.2](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.2)

---

## 前回: 新規機能_v0.1.1

**更新日:** 2026-12-06

### 新機能

- **0) シーン設定** … プロジェクト／フレームレート／レンダリングサイズ／スタートフレームをまとめて確定
- **Cam A / Cam B** … リファレンス用トレースカメラを最大2台
- **Conte Cam（コンテ撮ビデオ）** … 絵コンテの取り込み（1カット1秒）、コンテ撮ビデオの書き出し、カットごとのシーン分割、カットタグのタイミング調整
- **ダッシュボード CAM** … CAM / Conte / A / B の切り替えミニパネル
- **ダイナミックペアレント・ツイン** … 同じリグにロケーターを最大2つまで

### 修正・改善

- **install.mel** … スペース入りパスでも壊れないよう修正（インストール先パスの取り違え防止）
- タグ削除ボタンの整理（「タグだけ消す」「タグとキーを消す」）
- プレビュー再生中のキー移動まわりの改善

### マニュアルの追記

- [使い方マニュアル](docs/manual.md) に上記を反映（4.0 シーン設定、4.1 セットアップ／コンテ撮ビデオ、4.4 ツイン、CAM 説明など）

Release: [v0.1.1](https://github.com/matu1004-ctrl/TraceMate/releases/tag/v0.1.1)

## マニュアル

👉 **[使い方マニュアル](docs/manual.md)**

## ダウンロード（必須）

> **緑の Code → Download ZIP は使わないでください。**  
> あれは説明用リポジトリの一式で、Maya 年号別の本体ではありません。  
> **必ず [Releases](https://github.com/matu1004-ctrl/TraceMate/releases/latest) から、自分の Maya 年の zip を取ってください。**

| Maya | ダウンロード |
|------|----------------|
| 2025 | [TraceMate_Maya2025_Windows.zip](https://github.com/matu1004-ctrl/TraceMate/releases/latest/download/TraceMate_Maya2025_Windows.zip) |
| 2026 | [TraceMate_Maya2026_Windows.zip](https://github.com/matu1004-ctrl/TraceMate/releases/latest/download/TraceMate_Maya2026_Windows.zip) |
| 2027 | [TraceMate_Maya2027_Windows.zip](https://github.com/matu1004-ctrl/TraceMate/releases/latest/download/TraceMate_Maya2027_Windows.zip) |

`.pyc` はバージョン専用です。違う年の zip では `bad magic number` などで動きません。

Maya の年が分からないときは、Script Editor（Python）で次を実行してください。

```python
import sys
print(sys.version)
```

- `3.11...` → 2025 または 2026  
- `3.13...` → 2027  

## インストール

1. 上記の **年別 zip** を解凍する  
2. フォルダ内の **`install.mel` を Maya のビューポートへドラッグ＆ドロップ**  
3. シェルフに **TM** ボタンが追加される  
4. ボタンを押して起動  

![シェルフの TM](docs/images/01_shelf_tm.png)

コピー先の例:

`Documents\maya\<バージョン>\ja_JP\scripts\TraceMate\`

## 注意

- 改変したものを再配布しないでください（[LICENSE](LICENSE) 参照）  
- アンインストール: 上記 `TraceMate` フォルダを削除し、シェルフの TM ボタンを削除  

## ライセンス

[LICENSE](LICENSE) を参照してください。個人・商用の利用は可。ソースの公開・改変版の配布は不可です。
