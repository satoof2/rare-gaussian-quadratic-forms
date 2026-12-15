# How many matrix–vector products determine rare Gaussian quadratic-form probabilities?

[English draft (PDF)](paper.pdf) · [日本語版の草稿（PDF）](paper.ja.pdf) · [日本語の解説](#日本語)

A factory camera photographs a part and subtracts a reference image. An image filter amplifies patterns that might indicate damage, such as a thin line resembling a scratch. The inspection system combines the differences into a score and rejects the part if the score exceeds a cutoff. Occasionally, noise alone makes a good part look scratched.

**What can we learn if every part passes?** Suppose we can choose test images and see every pixel of the filtered output. We can compare two noise patterns of equal strength. In one, neighboring pixels brighten together. In the other, light and dark pixels alternate. Even if both images pass, we can measure which pattern the filter amplifies more. Given a model of how noise arises, such measurements let us estimate the distribution of scores. We can then read off the false rejection probability for many cutoffs.

**How many filter calls do rarer risks require?** Suppose we already study cutoffs where as few as one good part in a million is rejected. How much must we increase the number of filter calls to cover cutoffs where only one in a trillion is rejected? At each cutoff we want the estimate to be within 10% of the true probability. For a risk of one in a trillion, that means an estimate of 0.9 to 1.1 expected rejections per trillion inspections. This is what 10% relative error means.

## Main result

We model the inspection score as a Gaussian quadratic form. Each query supplies a vector of our choice and returns its exact product with the matrix. A single set of queries must support estimates at every threshold where the exceedance probability is at least the chosen minimum.

For real symmetric matrices with eigenvalues in a fixed positive interval bounded away from zero, we prove matching worst-case upper and lower bounds up to constant factors. At fixed relative accuracy and confidence, the required number of queries grows with the logarithm of the reciprocal of the minimum probability, capped at the scale of the matrix dimension.

Going from one in a million to one in a trillion **doubles the logarithmic term** because a trillion is a million squared. The theorem gives a scaling law. The exact query count can vary, and the bounds exclude postprocessing time.

The draft also examines how prior knowledge of the trace or higher spectral moments affects the query count. Section 7 presents the camera experiment using synthetic images.

---

## 日本語

### ガウス二次形式の希少事象確率を求めるには行列ベクトル積が何回必要か

[日本語版の草稿を読む（PDF）](paper.ja.pdf) · [英語版の草稿（PDF）](paper.pdf)

工場でカメラを使って部品を検査するとします。まず、撮影した画像から見本の画像を引きます。次に、傷のように見える細い線などを強調する処理を施します。この処理を「フィルター」と呼びます。強調された違いを点数にまとめ、点数が判定基準を超えた部品を不良品とします。良品でも、撮影時のノイズがたまたま傷のように見えると、誤ってはじかれます。

**誤判定が一度も起きなくても、何が分かるか。** ここでは、こちらで作った試験画像をフィルターに入力し、処理後の画像を全画素について読み取れるとします。例えば、同じ強さのノイズでも、隣り合う画素が一緒に明るくなる場合と、明暗が交互に並ぶ場合とで、どちらが強調されるかを調べられます。どちらの点数も判定基準を下回っていても、この違いは測れます。ノイズの発生の仕方が分かっていれば、こうした測定から点数の分布を推定し、判定基準を変えたときの誤判定率を計算できます。

**どれだけ測定を増やす必要があるか。** いま、誤判定率が100万分の1になる基準まで調べているとします。工場が基準を緩め、1兆分の1になるところまで調べたいとき、フィルターの使用回数はどれだけ増えるでしょうか。どの基準でも、推定値のずれは真の確率の10%以内に抑えたいとします。例えば真の確率が1兆分の1なら、1兆回あたりの予想件数を0.9件から1.1件の間に収めます。これが相対誤差10%の意味です。

### 主結果

検査の点数をガウス二次形式で表します。計算量の単位は、こちらが選んだベクトルに行列を掛け、その結果を正確に受け取る操作（行列ベクトル積）1回です。一度集めた情報を使って、誤判定の確率が指定した下限以上になるすべての判定基準で、相対誤差を所定の範囲に収めることを目指します。

固有値がゼロから離れた固定の正の区間にある実対称行列について、最悪の場合に必要な行列ベクトル積の回数の上界と下界が、定数倍の範囲で一致することを示しました。相対精度と信頼度を固定すると、必要回数は、推定したい最小確率の逆数の対数に比例して増え、行列の次元と同じ規模で頭打ちになります。

冒頭の例では、1兆は100万の2乗なので、**必要回数を決める対数の項は2倍**になります。これは回数の増え方を示す結果で、実際の回数がちょうど2倍になるという保証はありません。行列ベクトル積を得た後の計算時間は評価に含めていません。

本稿では、トレースや高次のスペクトルモーメントが既知の場合に必要回数がどう変わるかも調べています。第7節では、合成画像を使ったカメラ検査の実験を紹介します。
