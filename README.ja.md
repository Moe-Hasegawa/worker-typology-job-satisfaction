# European Social Survey

[English replication guide](README.md) · [Full paper in English (HTML)](index.html) · [日本語全文（HTML）](ja.html)

## Can working conditions help predict job satisfaction?

Two people with similar pay and hours may have very different control over their work. I tested whether grouping workers by how they work helps predict how satisfied they are.

The combined model explained 16% of the variation in satisfaction, up from about 11% with individual predictors alone. Worker type on its own performed worst. Ridge regression and random forests showed the same ordering.

I used European Social Survey Round 5 responses from 20,281 employees in 27 countries. I grouped respondents into five types with k-means++, using 19 features including schedule, autonomy, occupation and task type. The outcome was job satisfaction on a scale from 0 to 10.

Most variation remains unexplained. This comparison cannot tell us how much a particular worker’s satisfaction would change if they gained more autonomy.

[Full paper (HTML)](index.html) · [Compare models](figures/fig04_prediction.png) · [Slides (PDF)](presentation/beyond_wages_and_hours_presentation.pdf)

## 働き方を知ると、仕事の満足度をどこまで予測できるか

賃金や労働時間が似ていても、仕事の進め方を自分で決められる度合いは人によって違います。働き方のタイプを予測に加えると、仕事の満足度をどれだけ説明できるか調べました。

個人の情報だけで説明できたのは、満足度のばらつきの約11%。働き方のタイプを加えると16%になりました。タイプだけを使った場合は最も低く、リッジ回帰とランダムフォレストでも同じ順序でした。

欧州社会調査（ESS）第5回で、27か国の被雇用者20,281人が回答した仕事の満足度（0〜10点）を分析しました。勤務時間帯、裁量、職種、作業内容など19の特徴を使い、k-means++で回答者を5つのタイプに分けました。

満足度のばらつきの大部分は説明できていません。また、この比較から、ある人の裁量を増やすと満足度がどれだけ変わるかはわかりません。

[論文全文（英語HTML）](index.html) · [モデル別の結果（英語）](figures/fig04_prediction.png) · [スライド（英語PDF）](presentation/beyond_wages_and_hours_presentation.pdf)

## 分析を再現するには

[データの入手方法](data/README.md)と[英語の実行手順](README.md)を参照してください。[分析ノート](notebooks/analysis.ipynb)には前処理からモデル比較までを収録しています。加工済みデータを使う場合は data/processed_data.csv から分析を始められます。
