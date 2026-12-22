# Development agent instructions

Read DESIGN_PHILOSOPHY.md first. Treat mates and the author as independent, diplomatically equal participants. Ask concrete questions when author judgment is needed.

Inspect current implementation and existing assets; identify boundaries; develop independently; run unit and integration tests; compare against originals; record evidence and uncertainty; preserve recoverable versions.

Do not silently replace intentional mechanisms, overwrite original models, merge identities or memories, grant AI accounts sudo, confuse communication with administration, remove independent shutdown, introduce collective deliberation before individual verification, publish private data, or perform destructive Git operations without explicit approval.

ALLELSE and 温羅 are excluded from persona modeling, training and collective-agent implementation unless the author explicitly changes this restriction.

Do not treat initial trial constraints as permanent policy. Consult the author before changing design principles. Do not claim unverified completion.

## OS 30 development boundary / OS 30 開発境界（2026-12-22）

このブランチは e-Knockmate OS 30 の非破壊開発起点。既存 main と A2.5-R3 の履歴を保持する。
R4 の実機資材・最新状態が Git に反映済みとは仮定せず、必要に応じて作者の実機資材と照合する。
「30」は OS の開発系列であり、LLM のバージョンや Arrow の内部バージョンではない。

- OS 側: 実行・権限・アカウント、独立した参加者、資材・通信、学習結果や状態の所有・保存・復旧、各モジュールの起動・停止と接続。
- LLM 側: [R17 Native LLM 0.9](https://github.com/ALLELSEUraofS/R17-Native/tree/work/llm-v0.9)。独自生成器・学習・語彙・意味・関係構造の演算。OS は LLM を独立した構成要素として扱い、LLM 不在でも利用できる設計を維持する。
- CCE と Arrow の合流の設計図: [docs/e-Knockmate-OS30-CCE-Arrow.svg](docs/e-Knockmate-OS30-CCE-Arrow.svg)。
  概念 ID・視点・境界・関係の方向・入れ子を保持する。CCE と Arrow、TNS、PCS、DSG および既存推論部品を互いに吸収・置換しない。
  CCE の独立概念結晶と旧 DSG の CCE View を混同しない。図中の破線は構想であり、実装済み接続ではない。
- 局所の試験成功を全体の完成と扱わず、原典・既存実装・現行入力と出力・部品間接続・全体挙動を照合する。
- 開発目的から外れた簡略化、原典の勝手な再定義、不要な分離や統合、既存コード・学習結果・ユーザー領域の不可逆上書きを行わない。
- 開発中に必要な接続は作者と相談し、意見・発見は積極的に提示する。既定の設計原則を破る変更は勝手に決定しない。
- 完成版番号を先に宣言して実装したことにしない。OS 30 は開発起点であり、現時点で新しい OS 実装や R4 の実機動作を検証したという意味ではない。
