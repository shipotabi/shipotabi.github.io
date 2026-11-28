# しぽたび（公開ページ） — エージェントのルール

- 上はしぽ（business-hub の取りまとめ役）。仕事は GitHub Issue（agent:ready）で来る。全事業共通のルールは business-hub/AGENTS.md。
- 本人の決定は docs/decisions/（とこのファイル）。過去の決定に反することはしない。
- モデルと回数の上限は business-hub/50-runbooks/model-routing.md に従う（直しは 2 回まで、会話は 20 万トークンで区切る）。

## このリポジトリ
- GitHub Pages（shipotabi.github.io）で公開している 1 枚のページ `index.html`。分析用ツール「Shipotabi YouTube Analytics」の説明とプライバシーの案内（Google の確認に使う）。
- **main に push するとそのまま公開される。** 変更は PR で出し、マージ（＝公開）は本人が決める。
- 分析ツールの本体は ~/Projects/shipotabi-ai（GitHub 未接続）。ここにコードや認証情報を置かない。

## 止まるとき
- ページの文言（とくにプライバシーの説明）を変えるときは、事実が分からなければ agent:needs-human で止まる。
