# Game Rebuild Kit

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

**ビジョン：あらゆるゲームをワンクリックで分析し、実装全体を再構築する。**

- **分析：** ゲームの挙動を支えるアルゴリズム、データ関係、実行フローを追跡する。
- **再構築：** 得られた根拠に基づき、ロジック、アニメーション、物理、レンダリングなどのゲームシステムを再現する。

このリリースに含まれるのは、エージェント用スキルと実例です。あらゆるゲームに対応するワンクリックでの自動化と完全な再構築は、引き続きプロジェクトの目標です。

## ケース紹介

動画で成果を確認し、ワークベンチを操作できます。動画は収録時の一例で、デモは更新される場合があります。

### 注目のデモ · リアルタイムレンダーパイプライン

https://github.com/user-attachments/assets/f7a09f37-7677-445d-859e-5addb5d745da

26.5 秒 · 4K · 25 fps · 無音 · 静止キャラクター／衣装 13 種

### レンダリングと画質

<table>
<tr>
<td width="50%" valign="top"><a href="https://promilia-character-study.pages.dev/?character=skin-1010101"><img src="media/showcase/promilia.webp" alt="Azur Promilia" width="100%"></a><br><strong>Azur Promilia</strong><br>再構築した描画段階を切り替え、カメラ操作中のバッファを確認。<br><a href="https://promilia-character-study.pages.dev/?character=skin-1010101">デモを開く</a></td>
<td width="50%" valign="top"><a href="https://remielle-motion-study.pages.dev/"><img src="media/character-debug.webp" alt="Remielle / ZZZ" width="100%"></a><br><strong>Remielle / ZZZ</strong><br>MRT0／MRT3 や Bloom の5つの同期表示。パラメータはフィッティング値で、ネイティブとの同等性は未検証。<br><a href="https://remielle-motion-study.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/character-debug-1080p.mp4">MP4をダウンロード</a></td>
</tr>
</table>

<details>
<summary><strong>Remielle / ZZZ · デモ動画</strong> · 16 s · 1080p · 30 fps</summary>

https://github.com/user-attachments/assets/8cbf6070-7972-499e-b3ca-66c94ba9ff7f

</details>

### キャラクターとアクション

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-b.pages.dev/"><img src="media/showcase/case-b.webp" alt="Case B · MH xx" width="100%"></a><br><strong>Case B · MH xx</strong><br>Unreal の動作、武器アタッチメント、状態と描画パイプライン。<br><a href="https://game-rebuild-study-b.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-b.mp4">MP4をダウンロード</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-c.pages.dev/"><img src="media/showcase/case-c.webp" alt="Case C · 燕云 xx" width="100%"></a><br><strong>Case C · 燕云 xx</strong><br>独自エンジンの戦闘、武器切り替え、衣装、移動と状態表示。<br><a href="https://game-rebuild-study-c.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-c.mp4">MP4をダウンロード</a></td>
</tr>
<tr><td width="50%" valign="top"><a href="https://game-rebuild-study-e.pages.dev/"><img src="media/showcase/case-e.webp" alt="Case E · DL xx" width="100%"></a></td><td width="50%" valign="top"><strong>Case E · DL xx</strong><br>Source 2 / AnimGraph2、キャラクターのオンデマンド読込と射撃・状態表示。<br>キャラクターを切り替え、アニメーション状態とマテリアルを確認。<br><a href="https://game-rebuild-study-e.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-e.mp4">MP4をダウンロード</a></td></tr>
</table>

### シーンとインタラクション

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-a.pages.dev/"><img src="media/showcase/case-a.webp" alt="Case A · 棕尘 xx" width="100%"></a><br><strong>Case A · 棕尘 xx</strong><br>Unity SpriteAtlas シーン、Spine インタラクション、リグを検査。<br><a href="https://game-rebuild-study-a.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-a.mp4">MP4をダウンロード</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-d.pages.dev/"><img src="media/showcase/case-d.webp" alt="Case D · jiao力xx" width="100%"></a><br><strong>Case D · jiao力xx</strong><br>ボクセル破壊、建造とマテリアルを検査。<br><a href="https://game-rebuild-study-d.pages.dev/">デモを開く</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-d.mp4">MP4をダウンロード</a></td>
</tr>
</table>

Case A–E は独立した非公式の学習・技術研究デモです。第三者コンテンツの権利は各権利者に帰属し、商用利用の許諾や元のゲームとの完全な同等性を示すものではありません。

## 得られる成果物

このスキルは、依頼した成果物をエージェントが作成するための指針です。利用できる対象リソース、ツール、証拠に応じて、次のような結果を提供できます。

| 成果物 | 確認・利用できる内容 |
|---|---|
| 証拠に基づく分析 | リソースと挙動の関係、アルゴリズム、パラメータの出所、未解決の問い。証拠の参照先と再現可能な確認手順を含む |
| 操作可能な再構築プレビュー | カメラ操作、マテリアルとポストプロセス、対応済みキャラクター／衣装の切り替えを備えた HTML／ビューワー。アニメーションや二次モーションは、依頼範囲と復元できたデータに応じて提供 |
| アニメーションと挙動の検証環境 | 操作できるインタラクション段階やキャラクター動作と、クリップ・バインド・制約・アタッチメントの確認。必要に応じて、実行状態から入力処理、状態遷移、時刻に依存するイベントを表示 |
| リアルタイムのレンダーパイプライン検査 | レンダラーの実行記録から生成するステージ一覧と、出力を選ぶスライダーや選択欄。利用可能なカラー、深度、ノーマル、ポストプロセスのバッファに加え、入出力、寸法、形式、関連する描画状態を表示 |
| 品質とバリエーションの検証 | 選択したメッシュ、スキニング、テクスチャ、必要なパスを確認。同条件の比較で、アセットの細部、アンチエイリアシング、アルファ合成、出力解像度の影響を区別 |
| 単独で起動できる納品パッケージ | 明示した実行時依存リソースと起動手順を含む。パッケージの整合性と、納品物だけを使った起動を別々に検証 |

レンダリングの依頼では、ページを開き、カメラを動かし、対応済みのバリエーションを切り替え、中間バッファから最終画像までをステージごとに確認できます。検査画面が示すのは再構築したレンダラーの実行であり、キャッシュ入力と表示変換を明記します。静止ポーズ、アニメーション対応、復元できた元ゲームの挙動は区別して報告します。

アニメーションの依頼では、段階や動作を選び、長押し・解除・中断を試しながら、姿勢、移動、アタッチメントの変化を追跡できます。復元データ、調整したタイミング、デバッグによる上書きを区別し、最初のフレームだけでなく時間に沿った挙動を検証します。

これらは依頼ごとにエージェントが構築・検証する成果物です。このリポジトリにビューワーの実行環境は含まれません。必要な成果物を選択でき、限定的な分析に全機能を実装する必要はありません。詳細は[レンダリング](skills/game-analysis/references/field-guide.md#diagnose-the-final-image)と[アニメーション／インタラクション](skills/game-analysis/references/field-guide.md#animation-and-interaction-reconstruction)のガイドを参照してください。

## クイックスタート

1. エージェントに [SKILL.md](skills/game-analysis/SKILL.md) を読ませます。
2. ゲームのビルドまたはサンプル、知りたい問い、必要な結果を伝えます。

> game-analysis を使って、このゲームの挙動を調査してください。問いを明確にし、必要な証拠を最小限の手順で集めてください。何が確認でき、どのような証拠があれば結論が変わるかを説明してください。

ビューワーの納品を依頼する場合：

> このサンプルから操作可能なキャラクター HTML を作成し、リアルタイムの描画ステージ検査と単独で起動できるパッケージを提供してください。選択したアセットの品質を検証し、実際の描画・出力寸法を表示し、対応する操作と元ゲームとの未解決の差分を説明してください。

アニメーションや動作の挙動を再構築する場合：

> このサンプルから代表的なインタラクションや動作シーケンスを一つ再構築してください。アニメーションのバインドと状態遷移を追跡し、関連する実行状態を表示してください。通常経路と中断経路を検証してから、契約が一致するバリエーションへ展開し、調整した挙動と不足部分を明記してください。

再利用する場合は、`skills/game-analysis/` ディレクトリ全体を、エージェントがサポートするスキルディレクトリへコピーします。ツールの選定、チェックの設計、結果の報告時には [フィールドガイド](skills/game-analysis/references/field-guide.md) を読み込みます。

なお、SKILL.md とフィールドガイドは現在、英語で整備されています。

## 範囲と要件

| 項目 | 範囲 |
|---|---|
| 対象 | ゲームロジック、アニメーション、物理、レンダリング、再構築結果の検証 |
| 要件 | スキル自体にランタイム依存なし。分析ツールは対象と問いに依存 |
| 含まれるもの | 1つのスキル、1つのフィールドガイド、匿名化した4つの事例記録、代表的なメディア |
| 含まれないもの | 抽出済みゲームアセット、フォーマットデコーダー、ビューワーランタイム、自動再構築システム |
| 現在の証拠 | Unity/Spine、Unreal、独自エンジン、Source 2 の事例。反復改善や他事例からの移行を含み、一般的な有効性は今後評価が必要 |

サンプルとタスク固有のスクリプトは、ローカルのケースディレクトリに置きます。必要に応じて既存ツールを選び、繰り返し利用するだけの理由がある場合に限り共有コードを追加します。

## 手法の事例

必要に応じて、匿名化した以下の記録を参照してください。判断と検証範囲を説明するもので、非公開の証拠やゲームアセットは配布していません。独立したコールドスタート試験ではありません。

- [Unity / Spine のインタラクション](skills/game-analysis/references/cases/unity-2d-interaction.md)：フレームとテクスチャページの対応、段階的な操作。
- [Unreal のキャラクター動作](skills/game-analysis/references/cases/unreal-character-actions.md)：アニメーションの対応付けとアタッチメント切り替え。
- [独自エンジンの戦闘](skills/game-analysis/references/cases/custom-engine-combat.md)：入力バッファ、ルートモーション、共通リグのバリエーション。
- [Source 2 シューターアニメーショングラフ](skills/game-analysis/references/cases/source2-shooter-animgraph.md)：多層ステートグラフ、二次クロス物理、クロスレイヤー漏れ監査、大規模ロスター展開。

## 方法

1. 各結論の適用範囲を定義する。
2. 入力を計算と下流での利用を経て結果まで追跡する。
3. 根拠のある挙動仕様を記述し、不明点を明示する。
4. 独立した参照と照合する。
5. 観測、推論、フィッティング値を区別する。
6. 不確実性を解消するチェックを選び、依頼された目標を満たしたら停止する。

ゲーム固有の焦点は、リソース参照、時間経過に伴う状態、計算結果の下流での利用です。

## 帰属表示

[leanrea](https://github.com/aicodeking/leanrea) の直接CLI方式に着想を得ており、コミット `09ba4aa` を確認しています。上流のベンチマーク結果は、このリポジトリの性能を示すものではありません。

スキル本文は [MIT ライセンス](LICENSE) です。メディアに表示される第三者のゲームコンテンツと外部ツールには、それぞれの権利およびライセンスが適用されます。
