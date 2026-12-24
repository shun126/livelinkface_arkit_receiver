<div align="center">
<h1>LiveLinkFace ARKit Receiver for Blender</h1>

[English](README.md) | 日本語
</div>

[![license](https://img.shields.io/github/license/shun126/livelinkface_arkit_receiver)](https://github.com/shun126/livelinkface_arkit_receiver/blob/main/LICENSE)
[![release](https://img.shields.io/github/v/release/shun126/livelinkface_arkit_receiver)](https://github.com/shun126/livelinkface_arkit_receiver/releases)
[![downloads](https://img.shields.io/github/downloads/shun126/livelinkface_arkit_receiver/total)](https://github.com/shun126/livelinkface_arkit_receiver/releases)
[![stars](https://img.shields.io/github/stars/shun126/livelinkface_arkit_receiver?style=social)](https://github.com/shun126/livelinkface_arkit_receiver/stargazers)
[![Blender Add-on Tests](https://github.com/shun126/livelinkface_arkit_receiver/actions/workflows/blender-tests.yml/badge.svg)](https://github.com/shun126/livelinkface_arkit_receiver/actions/workflows/blender-tests.yml)

![livelinkface_arkit_receiver](https://github.com/shun126/livelinkface_arkit_receiver/wiki/livelinkface_arkit_receiver.gif)

**LiveLinkFace ARKit Receiver** は、iPhone の **Live Link Face** アプリから送信されるフェイシャルトラッキングデータを **Blender** で受信し、モデルのシェイプキーとボーンへリアルタイムに適用するアドオンです。

> 🎨 アーティストが「自分の顔でモデルを動かす」ためのシンプルなツールです。

# 🚀 主な特徴

- iPhone Live Link Face から **ARKit ブレンドシェイプ** を UDP で受信
- シェイプキーへ **リアルタイム** に反映（毎秒約60回更新）
- **複数のターゲットオブジェクト** を同時に駆動（顔・まつ毛・歯など）
- 左右のブレンドシェイプ値を入れ替える **Mirror Left/Right** オプション
- ARKit シェイプキーをすべて 0 に戻す **Clear Shape Key Values** ボタン
- 受信した回転で **目・首・頭のボーン** を駆動
- 頭と目の回転をドライバー用の **カスタムプロパティ** へ書き出し
- **タイムラプス記録** と、表情キーの記録・削除・クリーンアップ
- **Perfect Sync 対応モデルの検証** に最適
- Blender **4.5** / **5.1** に対応
- ARKit プロトコルのみ対応（MetaHuman Animator モードには非対応）

# 🧩 インストール方法

1. [Releases](https://github.com/shun126/livelinkface_arkit_receiver/releases) ページから `livelinkface_arkit_receiver-<バージョン>.zip` をダウンロードします。
1. Blender を開き、ダウンロードした .zip ファイルを Blender のウィンドウにドラッグアンドドロップします。
   （**編集 > プリファレンス > アドオン > ディスクからインストール...** からもインストールできます）
1. **LiveLinkFace ARKit Receiver** が有効になっていることを確認します。

# 📡 使用方法

## 1. iPhone 側の設定

* iPhone と PC を同じネットワークに接続します。
* **Live Link Face** アプリを起動し、**Live Link (ARKit)** モードを選択します。
* アプリの Live Link 設定でターゲットを追加します。
  * **IP アドレス**：Blender を実行している PC のローカル IP（例：`192.168.0.10`）
  * **ポート**：`11111`（デフォルト）
* 首と頭を回転させる場合は、[アプリの設定](https://dev.epicgames.com/documentation/en-us/unreal-engine/recording-face-animation-on-ios-device-in-unreal-engine)で **Stream Head Rotation** をオンにします。
  オフの間は、頭の回転が送信されません。

## 2. Blender 側の設定

1. 3D ビューポートでサイドバー（`N` キー）を開き、**LiveLinkFace** タブを選択します。
1. **IP** と **Port** を確認します。
   * **IP**：待ち受けるアドレス。通常は `0.0.0.0`（すべてのインターフェース）のままで構いません。
   * **Port**：iPhone アプリで設定したポート番号と同じにします（デフォルト `11111`）。
1. **Target Object** の `+` をクリックし、ARKit 名のシェイプキーを持つメッシュオブジェクトを指定します。
   必要な数だけ追加でき、`-` で選択中の項目を削除できます。
1. **Start LiveLinkFace** をクリックします。

表情を動かすと、Blender 上のモデルにもリアルタイムで反映されます。
受信を止めるには **Stop LiveLinkFace** をクリックします。

## 3. ボーンの設定（目・首・頭）

シェイプキーだけでは首と頭は回転しません。モデルの目・首・頭をボーンで回転させる場合に設定してください。
設定はすべて LiveLinkFace パネルの **Bones** グループにあり、受信中でも変更できます。

### ボーンの選び方

Pose Mode でボーンを手で回してみて、眼球・首・頭が一緒に動けば、それが指定するボーンです。

Rigify や Auto-Rig Pro のようにコントロール用のボーンがあるリグでは、変形用ではなく **コントロール用のボーン** を選びます。
コンストレイントでコントロール用ボーンに追従している変形用ボーンは、回転を書き込んでも動きません。

ボーンの `rotation_mode` は変更しません。Quaternion / Euler / Axis Angle のいずれのリグでも使えます。

### 眼球の設定

1. **Armature** に対象のアーマチュアを指定します。
1. **Drive Eye Bones** を有効にします（既定は無効）。
1. **Left Eye Bone** と **Right Eye Bone** を指定します。既定は `eye.L` と `eye.R` なので、ボーン名が違う場合は変更します。
1. **Start LiveLinkFace** をクリックし、上下左右を見ます。動きが大きすぎる・小さすぎる場合は **Eye Scale** で調整します。

`eyeLook...` のシェイプキーも同時に反映されます。シェイプキーとボーンの両方で眼球が動くモデルでは動きが二重になるので、**Drive Eye Bones** を無効にしてください。

### 首と頭の設定

1. iPhone アプリで **Stream Head Rotation** をオンにし、iPhone を顔の正面に固定します。回転は iPhone を基準に測定されます。
1. **Armature** に対象のアーマチュアを指定します。
1. **Drive Neck/Head Bones** を有効にします（既定は無効）。
1. **Neck Bone** と **Head Bone** を指定します（既定はどちらも空欄）。
1. **Start LiveLinkFace** をクリックし、頭を動かします。首と頭の配分は **Neck Weight**、動きの大きさは **Head Scale** で調整します。

| 指定したボーン | 回転の反映 |
| --- | --- |
| 首と頭 | 首に **Neck Weight** の割合（既定 0.4）、頭に残り（0.6）を配分 |
| 頭だけ | 頭にすべての回転を反映 |
| 首だけ | 首にすべての回転を反映 |

### 軸マッピング

Blender のボーンはローカル Y がボーンの向きなので、正しい軸はボーンの向きによって変わります。
Pitch / Yaw / Roll ごとに、ローカル軸（X / Y / Z）と符号反転を設定できます。

| 対象 | Pitch | Yaw | Roll | 想定するボーンの向き |
| --- | --- | --- | --- | --- |
| 目 | X | Z | Y | 前向き |
| 首・頭 | X | Y | Z | 上向き |

受信中に 1 種類ずつ動かして、項目ごとに確認します。

| 自分の動き | 項目 |
| --- | --- |
| 上下を見る・うなずく | Pitch |
| 左右を見る・振り向く | Yaw |
| 首をかしげる | Roll |

動きの向きが逆の場合は符号反転を、別の方向に回る場合は軸を変更してください。
ボーンのローカル軸は、アーマチュアの **オブジェクトデータプロパティ > ビューポート表示** で **Axes**（座標軸の表示）を有効にすると確認できます。

受信を停止したり別のボーンに変更したりしても、ボーンには最後の回転が残ります。戻すには、Pose Mode でボーンを選択して `Alt+R` を押します。

### カスタムプロパティ（ドライバー用）

**Write Custom Properties** を有効にすると、ターゲットオブジェクトに次の 9 個のカスタムプロパティを書き出します。
シェイプキーと違い負の値も保持されるので、ドライバーの入力に使えます。

`headYaw` `headPitch` `headRoll` `leftEyeYaw` `leftEyePitch` `leftEyeRoll` `rightEyeYaw` `rightEyePitch` `rightEyeRoll`

値は受信値そのものです（ミラーは反映され、Scale は反映されません）。

### 首や頭が回転しないとき

頭の回転が Blender に届いているかを確認します。

1. **Armature** に対象のアーマチュアを指定し、**Write Custom Properties** を有効にします。
1. そのアーマチュアを選択し、**オブジェクトプロパティ > カスタムプロパティ** を開きます。
1. 受信中に頭を左右に振り、`headYaw` を確認します。表示は自動では更新されないことがあるので、**パネルの上でマウスを動かして** 現在の値を表示させてください。

* 表情は動くのに `headYaw` が 0 のまま：iPhone から回転が送信されていません。アプリの設定で **Stream Head Rotation** をオンにします。
* `headYaw` が変化する：**Drive Neck/Head Bones** が有効か、ボーン名が正しいか、コントロール用のボーンを選んでいるかを確認します。

## パネルの項目

| 項目 | 説明 |
| --- | --- |
| IP / Port | 待ち受けるアドレスと UDP ポート |
| Target Object | シェイプキーを駆動するオブジェクトのリスト |
| Clear Shape Key Values | ターゲットオブジェクトの ARKit シェイプキーをすべて 0 に戻します。リストが空の場合はアクティブオブジェクトが対象です。停止中のみ実行できます。 |
| Start / Stop LiveLinkFace | 受信の開始・停止 |
| Mirror Left/Right | 左右のブレンドシェイプ値を入れ替えます（例：`eyeBlinkLeft` ⇔ `eyeBlinkRight`）。頭と目の回転にも適用されます。受信中も切り替え可能です。 |
| Timelapse（見出しのチェックボックス） / Interval | 受信中、指定したフレーム間隔でキーを挿入します。チェックボックスはグループを閉じていても表示されます。 |
| Record Facial Pose | 現在フレームに、前回キーから変化した値のキーを挿入します |
| Clear Facial Animation Keys | 現在フレームのシェイプキーと有効なボーンのキーを削除します |
| Clear ALL Facial Keys | シェイプキーと有効なボーンのキーをすべて削除します |
| Cleanup Facial Animation Keys | 値がほとんど変わらない冗長なキーを削除します |
| Bones | アーマチュア、ボーン、配分、倍率、軸マッピング、カスタムプロパティ |

# 🧰 シェイプキー対応（ARKit 52 キー）

このアドオンは Apple ARKit の 52 ブレンドシェイプ名と **完全に一致する**（大文字・小文字を区別）名前のシェイプキーを駆動します。
それ以外の名前のシェイプキーには影響しないため、Perfect Sync 対応モデルであればそのまま動作します。

| グループ | シェイプキー名 |
| --- | --- |
| 目（左） | `eyeBlinkLeft` `eyeLookDownLeft` `eyeLookInLeft` `eyeLookOutLeft` `eyeLookUpLeft` `eyeSquintLeft` `eyeWideLeft` |
| 目（右） | `eyeBlinkRight` `eyeLookDownRight` `eyeLookInRight` `eyeLookOutRight` `eyeLookUpRight` `eyeSquintRight` `eyeWideRight` |
| 顎 | `jawForward` `jawLeft` `jawRight` `jawOpen` |
| 口 | `mouthClose` `mouthFunnel` `mouthPucker` `mouthLeft` `mouthRight` `mouthSmileLeft` `mouthSmileRight` `mouthFrownLeft` `mouthFrownRight` `mouthDimpleLeft` `mouthDimpleRight` `mouthStretchLeft` `mouthStretchRight` `mouthRollLower` `mouthRollUpper` `mouthShrugLower` `mouthShrugUpper` `mouthPressLeft` `mouthPressRight` `mouthLowerDownLeft` `mouthLowerDownRight` `mouthUpperUpLeft` `mouthUpperUpRight` |
| 眉 | `browDownLeft` `browDownRight` `browInnerUp` `browOuterUpLeft` `browOuterUpRight` |
| 頬 | `cheekPuff` `cheekSquintLeft` `cheekSquintRight` |
| 鼻 | `noseSneerLeft` `noseSneerRight` |
| 舌 | `tongueOut` |

各ブレンドシェイプの詳細は [Apple の ARKit ドキュメント](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation) を参照してください。

# 💡 トラブルシューティング

| 症状 | 原因 | 対処法 |
| --- | --- | --- |
| モデルが動かない | IP 設定の誤り / ネットワークが異なる | iPhone アプリの IP 設定と、iPhone と PC が同じネットワークにいるかを確認 |
| モデルが動かない | ファイアウォールによるブロック | Blender に対してポート（デフォルト `11111`）の UDP 受信を許可 |
| モデルが動かない | オブジェクトが未登録 | **Target Object** にオブジェクトを追加 |
| 一部のキーが動かない | シェイプキー名の不一致 | シェイプキー名を ARKit 名と完全一致（大文字・小文字を区別）させる |
| 動きが途切れる | 通信遅延 | 有線 LAN または 5GHz 帯の Wi-Fi を推奨 |
| 左右が逆になる | モデルの向き | **Mirror Left/Right** を有効にする |
| 首と頭が回転しない | iPhone から頭の回転が送信されていない | アプリの設定で **Stream Head Rotation** をオンにする |
| 目・首・頭のボーンが回転しない | 機能が無効、またはボーンが未指定 | **Drive Eye Bones** / **Drive Neck/Head Bones** を有効にし、ボーンを指定 |
| ボーンを指定してもモデルが動かない | コンストレイントで制御された変形用ボーンを選んでいる | コントロール用のボーンを選ぶ |
| 目が動きすぎる | `eyeLook...` のシェイプキーとボーンの両方で眼球が動いている | **Drive Eye Bones** を無効にする |
| ボーンが違う向きに回る | 軸マッピングがボーンと合っていない | **Bones** グループで軸または符号反転を変更 |
| 「Cannot clear while running」と表示される | 受信中 | **Stop LiveLinkFace** で停止してからクリア |

受信ログ（`[LiveLinkFace] Listening on ...` など）は Blender のシステムコンソールに出力されます。

# 🧑‍🎨 想定ユーザー

* フェイシャルリグ・シェイプキーを作成するアーティスト
* Blender で表情アニメーションを検証したい方
* Perfect Sync 対応モデルを開発・調整している方

# 🛠️ 開発者向け

統合テストは Blender のバックグラウンドモードで実行します。

```sh
blender --background --factory-startup --python-exit-code 1 --python tests/test_addon.py
```

同じテストが、プルリクエストと `main` への push で GitHub Actions 上の Blender 4.5 LTS と 5.2 LTS により自動実行されます。

## リリース手順

1. `__init__.py` の `bl_info` の `version` を更新します。
1. `CHANGELOG.md` に `## YYYYMMDD-<バージョン>` のセクションを追加します。
1. その見出しと完全に同じ名前のタグを push します。

   ```sh
   git tag YYYYMMDD-<バージョン>
   git push origin YYYYMMDD-<バージョン>
   ```

**Release** ワークフローがテストを実行したあと、そのタグのリリースを作成します。タグが `bl_info` のバージョンに対応する CHANGELOG の見出しと一致しない場合は失敗します。
そのセクションをリリースノートに使い、`__init__.py`、`CHANGELOG.md`、`LICENSE` を含む `livelinkface_arkit_receiver-<バージョン>.zip` を添付します。

# ⚖️ ライセンス

このアドオンは GNU General Public License v3 (GPL-3.0) のもとで公開されています。
自由に改変・再配布が可能ですが、同様のライセンスを継承してください。

# 🙏 作者より

本アドオンは「アーティストが自分の表情で作品を動かす喜び」を支援する目的で作成しました。
もし改善点や不具合を見つけた場合は、ぜひ [Discussions](https://github.com/shun126/livelinkface_arkit_receiver/discussions) または [Issues](https://github.com/shun126/livelinkface_arkit_receiver/issues) からお知らせください。

* Shun Moriya ([X.com](https://x.com/monjiro1972))
* のんびり ([X.com](https://x.com/happy_game_dev) / [YouTube](https://www.youtube.com/channel/UCkLXe57GpUyaOoj2ycREU1Q))

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M4M413XDXB)
