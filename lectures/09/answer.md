# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン / Codespaces） / Quri（quri.omnicamp.us）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | Lora について説明してください| ×| 検索を1回しかせず、LoRAと正確な用語にかえて再検索していない |
| 2 | RAGを使う上で、データの与え方にはどのような方法がありますか？| ○ | ベクトル検索などを言えているが、詳細な説明は資料に基づいていない？ |
| 3 | githubのfork元の変更を反映して作業を開始するにはどうすればいいですか | ○ | upstreamやmergeというクエリで資料にたどり着けていた |

- 原因がありそうなところ（一言）：システムプロンプトでクエリの結果有力なものが出なかったとき再検索する指示がない
- 失敗の分類と件数：クエリに失敗したとき再検索をしない-1

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所："If only partial or indirect evidence exists in the materials, hedge your answer "の次の行"and separate the material-grounded part from the general-knowledge supplement.\n" の\nの直前に"Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement."を加えた
- 比べた質問：githubのfork元の変更を反映して作業を開始するにはどうすればいいですか
- 変更前の回答（要点）とトレースの `prompt=`：e8bc154203bc
- 変更後の回答（要点）とトレースの `prompt=`：657aa0594389
- 違い（変わらなかった場合も、そのまま書く）：音声記録から答えをだし、具体的なコマンド説明がなくなった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
