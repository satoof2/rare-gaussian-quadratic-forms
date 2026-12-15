# How many matrix–vector products determine rare Gaussian quadratic-form probabilities?

[English draft (PDF)](paper.pdf) · [日本語版の草稿（PDF）](paper.ja.pdf) · [日本語の解説](#日本語)

A factory camera compares each part with a reference image. If the difference exceeds a threshold, the camera rejects the part. Image noise can push even a good part over that threshold.

Suppose we can estimate the probability of a false rejection down to one in a million. The factory wants to evaluate higher thresholds, where as few as one in a trillion good parts may be rejected. **How many more times must we run the inspection filter to estimate these smaller probabilities with the same relative accuracy and confidence?**

In our synthetic experiment, each test image gives us the entire filtered image. Even when the part passes inspection, the output tells us which noise patterns the filter amplifies. We use that information to estimate the false rejection rate without waiting to observe a rejection.

## Main result

We model the inspection score as a Gaussian quadratic form. Each query supplies a vector of our choice and returns its exact product with the matrix. A single set of queries must support estimates at every threshold where the exceedance probability is at least the chosen minimum.

For real symmetric matrices with eigenvalues in a fixed positive interval bounded away from zero, we prove matching worst-case upper and lower bounds up to constant factors. At fixed relative accuracy and confidence, the required number of queries grows with the logarithm of the reciprocal of the minimum probability, capped at the scale of the matrix dimension.

Going from one in a million to one in a trillion **doubles the logarithmic term** because a trillion is a million squared. The theorem gives a scaling law. The exact query count can vary, and the bounds exclude postprocessing time.

The draft also examines how prior knowledge of the trace or higher spectral moments affects the query count. Section 7 presents the camera experiment using synthetic images.

---

## 日本語

### ガウス二次形式の希少事象確率を求めるには行列ベクトル積が何回必要か

[日本語版の草稿を読む（PDF）](paper.ja.pdf) · [英語版の草稿（PDF）](paper.pdf)

工場のカメラが部品の画像を見本と比較し、違いが一定の基準を超えると不良品と判定する検査を考えます。良品でも、撮影時のノイズによって基準を超え、誤ってはじかれることがあります。

いま、良品を誤ってはじく確率が100万分の1程度までなら、その確率を推定できるとします。工場では、判定基準を緩めた場合に、誤判定がどこまで減るかを調べたいと考えています。**誤判定の確率が1兆分の1程度になる場合まで、同じ相対精度と信頼度で推定するには、検査フィルターを何回余分に使う必要があるでしょうか。**

本稿の実験では、試験画像を検査フィルターに通すたびに、処理後の画像全体を取得できます。検査に合格した画像からも、フィルターがどんなノイズを強調するかが分かります。この情報を使えば、実際に誤判定が起きるのを待たずに、その確率を推定できます。

### 主結果

検査の点数をガウス二次形式で表します。計算量の単位は、こちらが選んだベクトルに行列を掛け、その結果を正確に受け取る操作（行列ベクトル積）1回です。一度集めた情報を使って、誤判定の確率が指定した下限以上になるすべての判定基準で、相対誤差を所定の範囲に収めることを目指します。

固有値がゼロから離れた固定の正の区間にある実対称行列について、最悪の場合に必要な行列ベクトル積の回数の上界と下界が、定数倍の範囲で一致することを示しました。相対精度と信頼度を固定すると、必要回数は、推定したい最小確率の逆数の対数に比例して増え、行列の次元と同じ規模で頭打ちになります。

冒頭の例では、1兆は100万の2乗なので、**必要回数を決める対数の項は2倍**になります。これは回数の増え方を示す結果で、実際の回数がちょうど2倍になるという保証はありません。行列ベクトル積を得た後の計算時間は評価に含めていません。

本稿では、トレースや高次のスペクトルモーメントが既知の場合に必要回数がどう変わるかも調べています。第7節では、合成画像を使ったカメラ検査の実験を紹介します。
