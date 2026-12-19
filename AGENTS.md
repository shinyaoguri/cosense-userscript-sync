# cosense-userscript-sync 開発規約

Cosense の UserScript を GitHub で開発・テストし、UserScript ごとの Cosense ページへ一方向に同期する。方針・構成・使い方の正本は [README.md](README.md)。

<!-- repo-core:begin sha256=db4c0334333a 生成物。直すのは shinyaoguri/claude-plugins の plugins/repo-standards/core/core.md -->
## 共通の核

shinyaoguri のリポジトリに共通する最低限の規約。**食い違うときは、この節の外に書いたリポ固有の規約が優先する。**

1. 変更は Issue から始め、PR 本文の `Closes #N` で閉じる (コミット側に書くと squash で消える)。閉じる Issue が無い例外には `no-issue` ラベルを付ける。CI が紐づけを見ていないリポでは任意
2. main へは PR と CI を通してだけ入れる。直接 push・force push・検査の迂回をしない
3. ブランチは `<type>/<短い説明>`。PR タイトルとコミットは Conventional Commits (`<type>(<scope>): <要約>`。type は feat / fix / docs / refactor / test / chore / ci / perf / build)。squash merge なので、PR タイトルがそのまま履歴になる
4. 1 PR は 1 つの説明で筋が通る範囲にする。途中で見つけた問題は、根本原因が同じなら同じ PR で直し、違えば起票する
5. 着手したら Issue に `status: in progress` を付け、merge か中断で外す
6. プラン・経過・決定は、会話や記憶ではなく Issue / PR に残す。PR 本文には目的・変更点・確認方法を書く
7. 恒久的な設計判断は ADR に書く。置き場は既にある所 (無ければ `docs/decisions/`)、新しい番号はその決定を扱う Issue の番号にする
8. バグ修正は、失敗する再現テストを先に書く
9. 新しいゲート・フック・ラベル・ワークフローは、塞ぐ実害を Issue で示せるときだけ足す
10. 秘密情報・個人情報・実データを、コミットにも投稿にも載せない
11. エージェントの投稿と、新しく作る Issue / PR の本文には、末尾にエージェント名とモデルの署名を付ける
12. PR 本文が揃い、必須チェックがあるリポでは、指示を待たず `gh pr merge --auto --squash` を掛けてよい。人の判断を待つ PR は Draft にして、理由を先頭に書く
<!-- repo-core:end -->

## 検証

```bash
npm ci
npm run check            # lint・型検査・テスト。CI の `check` と同じ
npm run sync -- --dry-run   # Cosense に書かずに差分だけを見る
```

画面での動作は、実際の Cosense でしか確かめられない (手順は README)。

## 非自明なこと

- **説明・使い方の正本は Cosense のページ、コードの正本は GitHub。** 同期するのは設定したコードブロックの本文だけ
- 配布コードはビルドしない。手元のファイルがそのまま Cosense に載って読まれる
- `script.js` は何も `export` しない。ほかのページのコードは `await import("/api/code/...")` で読む (README の「制約」)
- Cosense への配置は `deploy.yml` を人が手で起動する。merge では配られない
