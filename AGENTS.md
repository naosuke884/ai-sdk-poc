# AGENTS.md

## 作業の進め方

- issue は Linear で管理する(チーム: Hayashi Naoki `HAY`、プロジェクト: AI SDK / AI Gateway PoC)。GitHub Issues は使わない
- 検証の目的・動かし方・結果は `README.md` に書く
- API キーなどの秘密の値は `.env` に置き、commit しない。`.env.example` には名前だけ書く

## dev container

開発環境は `dev-container/` にある。git と gh 以外のコマンドは、コンテナの中で実行する形で書いている(`.git` はコンテナでは読み取り専用)

- `3001` 番を公開している: dev サーバー(0.0.0.0 で listen させる) → `http://localhost:3001/`
- dev サーバーは常駐していない。公開しているのは上の番号だけなので、フレームワークの既定値ではなくこの番号で起動する

## コミット

- commit message は Conventional Commits の形にする(`<type>(<scope>): <要約>`)。要約は日本語で書く
- 1 commit には 1 つの論理的な変更だけを入れる
