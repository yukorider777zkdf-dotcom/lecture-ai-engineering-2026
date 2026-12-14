# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 - 合格, STEP 2 - 不合格, STEP 3 - 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：result においてcitation:falseになっている。
- 気づき・疑問：変更をしたらチェックを自動で行わせることで、効率よく品質管理ができるとわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`gemini-3.1-flash-lite` で同一ゲートを3回回した。
- 結果：表に示す。  

    | 値 | 見るところ |
    |---|---|
    | 品質 | `pass_rate`, `citation_rate`, `expected_lecture_rate` はともに1だった。    |
    | 速さ | `latency_sec = 2.71`、`latency_sec_median = 2.8`、`latency_sec_max = 3.18` |
    | 使う量 | `requests_per_question = 2`、`input_tokens = 22958`、`output_tokens = 1995` |
    | 版 | `model_version = gemini-3.1-flash-lite` |

     これを`gemini-3.5-flash-lite`で1回回した場合と比較する。その表を次に示す。
    | 値 | 見るところ |
    |---|---|
    | 品質 | `pass_rate`, `citation_rate`, `expected_lecture_rate` はともに1だった。    |
    | 速さ | `latency_sec = 2.64`、`latency_sec_median = 2.51`、`latency_sec_max = 3.04` |
    | 使う量 | `requests_per_question = 2`、`input_tokens = 8042`、`output_tokens = 513` |
    | 版 | `model_version = gemini-3.5-flash-lite` |

     `gemini-3.1-flash-lite`は`gemini-3.5-flash-lite`に比べ、品質と速さは同等で、厳密には0.1秒程度遅い。使う量について、`output_tokens`が200程度多いが、ツールコールの回数は同じである。よって予備のモデルとして十分な性能があるといえる。
- 気づき・疑問：`gemini-3.1-flash-lite`と古いモデルでも、今回のチャットボットとしてのタスクは十分こなせることを興味深く感じた。今回は与えたFAQをもとに答えるだけだから大した差が生まれなかったのではないかと思うので、例えば量子力学のような高度な科学に関する学習支援チャットボットとして運用する場合は差が生まれるのではないかと感じた。
