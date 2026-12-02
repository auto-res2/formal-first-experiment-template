# formal-first-experiment-template

形式化ファーストの研究の、実験リポジトリのテンプレート。検証機構は [formal-first-verification](https://github.com/auto-res2/formal-first-verification) にあり、ここでは、commit を指定して使う。

## 入っているもの

| 置き場 | 中身 |
|---|---|
| `.github/workflows/run_experiment.yml` | 実行用の workflow。宣言が指定する commit を取り出して実験を実行し、観測したものを、artifact（`run-output`）に入れる |
| `.github/workflows/verify_claims.yml` | 検証用の workflow。検証器から値を取り、Lean で各 claim を判定し、結果を、artifact（`verified-values`）に入れる |
| `.claude/settings.json` | agent の hook の設定。道具を使う前と、応答を終えるときに、ログの増えた分（生ログ）と、ハッシュチェーンの値を、このリポジトリのブランチ `agent-log` に足す |
| `formal/lean/` | Lean のプロジェクトの設定（Lean の版、Mathlib の版） |

検証機構の commit は、2 つの workflow と、hook の設定の、合わせて 3 か所に書いてある。上げるときは、3 か所とも変える。

## 研究ごとに足すもの

| もの | 置き場 |
|---|---|
| 宣言 | `formal/claims.json` |
| 実行の設定 | `formal/execution.json` |
| 実験コードと、その依存 | `src/`、`pyproject.toml`、`uv.lock` |
| LLM の鍵（LLM as a judge を使うとき、実験で LLM を呼ぶとき） | リポジトリの secret（`RIKYU_API_KEY` か `VERCEL_AI_GATEWAY_API_KEY`。実験で呼ぶ鍵は、中継だけが使う） |

## 始め方

agent の最初の道具の呼び出しから、hook が動くようにする。そのために、リポジトリを作って clone するまでは、agent の会話の外で行う。agent のログは、会話の全部が、リポジトリのブランチ `agent-log` に入る。

1. このテンプレートから、リポジトリを作り、clone する。
2. clone したフォルダで、agent を起動する（hook の設定は、そのフォルダの `.claude/settings.json` から読まれる）。
3. agent が、宣言、実験コードを書き、試運転（sanity）、本番（full）、検証の順に、workflow を起動する。
