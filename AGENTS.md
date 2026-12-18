# AGENTS.md

## UI・ウェブ・文言を編集する前に（必須）

anti-slop のルールは GitHub で公開されている。

- リポジトリ: https://github.com/miqdadbadjuber/anti-slop

作業を始める前に、まず自分でこのリポジトリを確認し、インストール方法（README の手順、`npx antislop-ai`、`npx skills add`、プラグイン、git clone など）を調べて、anti-slop を使える状態にすること。インストール方法を推測で決めつけず、リポジトリの記述に合わせる。

導入したら次のスキルを読んでから編集する:

1. `antislop`（コア）
2. `antislop-ui`（UI・ビジュアル）
3. このリポジトリの `DESIGN.md`（デザインの方向性。向きを変えるときは `DESIGN.md` も更新する）

対象は UI、ウェブページ、見た目、コピー、コードコメントの編集。

### 手順

- モードの確認: このセッションで `during` / `after` の指定がまだ無ければ、どちらで進めるかユーザーに確認する。`during` は作業しながらルールを適用、`after` は先に監査して承認された項目だけ直す。
- 編集: Hard Gate（R-02, R-03, R-17, R-18, R-23〜R-28, R-32〜R-40）を守る。Purpose-Gate の手法を使うときは理由を `DESIGN.md` に書く。
- 納品前: `antislop` の Delivery Gate を実行し、PASS / FAIL を根拠付きで報告する。FAIL が残る状態で納品しない。
- 検証: 実際にレンダリングして文字サイズ・はみ出し・コントラスト・リンクの動作を確認する。計測していない数値は報告しない。
