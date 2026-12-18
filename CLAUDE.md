# CLAUDE.md

## 編集前に必ず: anti-slop UI ルール

anti-slop のルールは GitHub で公開されている。

- リポジトリ: https://github.com/miqdadbadjuber/anti-slop

UI、ウェブページ、見た目、コピー、コードコメントを編集する前に、まず自分でこのリポジトリを確認し、インストール方法（README の手順、`npx antislop-ai`、`npx skills add`、プラグイン、git clone など）を調べて、anti-slop を使える状態にすること。インストール方法を推測で決めつけず、リポジトリの記述に合わせる。

導入したら次のスキルを読んでから編集する:

1. `antislop`（コア）
2. `antislop-ui`（UI・ビジュアル）
3. このリポジトリの `DESIGN.md`（デザインの方向性。向きを変えるときは `DESIGN.md` も更新する）

### 進め方

- モードの確認: このセッションで `during` / `after` の指定がまだ無ければ、どちらで進めるかユーザーに確認する。`during` は作業しながら適用、`after` は先に監査して承認された項目だけ直す。
- 編集: Hard Gate（R-02, R-03, R-17, R-18, R-23〜R-28, R-32〜R-40）を守る。Purpose-Gate の手法を使うときは理由を `DESIGN.md` に書く。
- 納品前: `antislop` の Delivery Gate を PASS / FAIL と根拠付きで報告する。FAIL が残ったら直してから出す。
- 確認: 実際にレンダリングして文字サイズ・はみ出し・コントラスト・リンクの動作を検証する。計測していない数値は書かない。

詳細な手順は `AGENTS.md` と同じ。
