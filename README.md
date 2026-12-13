# OCEAN ZONE — Godot 4 Edition

日本の多様な海の生態系を、**Godot 4.8 の物理ベース3DCG（PBR）と実生態に基づく運動力学**で体験するインタラクティブ・ダイブプロジェクトです。

## 特徴
- **デュアル描画アーキテクチャ**：
  - **デスクトップ（`Forward+`）**：Volumetric Fog・SSAO・ACES Filmic・実影・SSS を活用したドキュメンタリー級の深海表現
  - **Web（`GL Compatibility` / WebGL 2）**：ブラウザ向けに深度指数フォグ＋薄明光柱へ自動切替し、同一の Blender 3D モデルと実生態モーションを軽快に再生
- **Blender 造形 PBR 3D 生物モデル & 実生態モーション**（Vol.04 駿河湾・全11種実装済み）：
  - リュウグウノツカイ（直立ホバリング＋24ボーン背鰭アミア型波状推進）
  - タカアシガニ（前方/斜めメタクロナル8脚IK歩行）
  - メンダコ（31ボーン軟体スキニング：着底休息・傘膜離底・耳鰭遊泳・パラシュート降下）
  - オオグソクムシ（7背板屈曲歩行＋180°仰向け腹肢遊泳バースト）
  - サクラエビ・キンメダイ・ハダカイワシ・サクラダイ・ラブカ・チョウチンアンコウ・発光クシクラゲ
- **潜水艇 ROV カメラ・スポットライト・生物クローズアップ追尾・テレメトリ HUD**

## 収録海域ロードマップ
- [x] **Vol.04 駿河湾** (`res://scenes/suruga_v2.tscn`) — 公開中
- [ ] Vol.01 玄界灘
- [ ] Vol.02 慶良間諸島
- [ ] Vol.03 知床・羅臼
- [ ] Vol.05 小笠原諸島
- [ ] Vol.06 瀬戸内海

## ローカル起動（Godot 4.8）
```bash
# デスクトップ最高画質 (Forward+)
godot --path .

# Web 互換モードのローカル確認 (GL Compatibility)
godot --path . --rendering-method gl_compatibility
```

## Web 書き出し & Netlify デプロイ
1. Godot エディタの「エディター → エクスポートテンプレートを管理」から `4.8.stable` テンプレートを取得
2. `build/web/` へ Web プリセットでエクスポート（`godot --headless --export-release "Web" build/web/index.html`）
3. `netlify.toml` に沿って `build/web` を Netlify へデプロイ
