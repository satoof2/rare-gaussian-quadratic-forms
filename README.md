# How many matrix–vector products determine rare Gaussian quadratic-form probabilities?

[English draft (PDF)](paper.pdf) · [日本語版の草稿（PDF）](paper.ja.pdf) · [日本語の解説](#日本語)

Consider a factory inspection where a camera photographs a part and forms a difference image against a reference template. Inside the system, an **image-processing program (inspection filter)** enhances features such as local brightness differences and summarizes the processed image into a single score. During routine inspection, each part is scored once: if the score exceeds a threshold, the part is rejected as defective; otherwise it passes. Even for a good part, camera noise can push the score over the threshold and trigger a false rejection.

Before operating the line, deciding where to set the threshold requires estimating how often good parts would be falsely rejected at each candidate threshold. Counting pass/fail outcomes directly would require millions of trials before rare false rejections even appeared.

Instead, we run an **offline pre-test** on a computer, feeding synthetic test images (such as random noise images) into the inspection program to probe how it behaves. Even without access to the program's internal formula, each run on a single input image returns not just pass or fail, but the **entire processed image (every pixel value)**. From these data, even test images with low, passing scores reveal which noise patterns the filter tends to amplify, letting us model how scores vary and estimate the false rejection probability across thresholds without waiting for a single false rejection to occur.

Suppose running the program a certain number of times in this pre-test lets us estimate the false rejection probability to a given relative accuracy (for example, within ±10%) across thresholds where that probability is at least one in a million (say, from one in ten down to one in a million). To extend the same relative accuracy and confidence to looser thresholds—where the false rejection probability drops to one in a trillion—**how much must we increase the total number of program runs in this pre-test?**

## Main result

We model the inspection score as a Gaussian quadratic form. Each query supplies a vector of our choice and returns its exact product with the matrix. A single set of queries must support estimates at every threshold where the exceedance probability is at least the chosen minimum.

For real symmetric matrices with eigenvalues in a fixed positive interval bounded away from zero, we prove matching worst-case upper and lower bounds up to constant factors. At fixed relative accuracy and confidence, the required number of queries grows with the logarithm of the reciprocal of the minimum probability, capped at the scale of the matrix dimension.

Going from one in a million to one in a trillion **doubles the logarithmic term** because a trillion is a million squared. The theorem gives a scaling law. The exact query count can vary, and the bounds exclude postprocessing time.

The draft also examines how prior knowledge of the trace or higher spectral moments affects the query count. Section 7 presents the camera experiment using synthetic images.

---

## 日本語

### ガウス二次形式の希少事象確率を求めるには行列ベクトル積が何回必要か

[日本語版の草稿を読む（PDF）](paper.ja.pdf) · [英語版の草稿（PDF）](paper.pdf)

工場のカメラで部品を撮影し、見本との「差の画像」を作る検査を考えます。装置の中では、この画像を**画像処理プログラム（検査フィルター）**に通して明暗差などを強調し、処理後の画像から違いの大きさを1つの「点数」として計算します。本番の検査では、部品1個につき1回だけこの点数を出し、判定基準を超えれば不合格（不良品）、以下なら合格（良品）とします。ただし良品でも、撮影時のノイズで点数が基準を超え、誤ってはじかれることがあります。

工場を動かす前に「判定基準を何点に設定するか」を決めるには、基準ごとに良品がどれくらいの確率で誤ってはじかれるかを事前に見積もっておく必要があります。もし部品を何個も流して「不合格になった回数」だけを数えて確率を調べようとすると、まれな誤判定が実際に起きるまで何百万回も試さなければなりません。

そこで、事前にパソコン上でテスト用の画像（ランダムなノイズ画像など）をこの検査プログラムに何通りも入力し、プログラムのクセを調べる**事前テスト**を行います。プログラム内部の数式が直接分からなくても、画像を1枚入力するたびに、合否だけでなく**処理後の画像全体（全画素の値）**を受け取れます。そのデータを集めれば、合格レベルの低い点数しか出ないテスト画像からでも「どんなノイズが強調されやすいか」が分かるため、点数のばらつき方を計算して、誤判定が一度も起きなくても各基準での誤判定確率を推定できます。

いま、この事前テストでプログラムをある回数だけ呼び出してデータを集めることで、誤判定の確率が「100万分の1」以上（たとえば10分の1〜100万分の1）となる判定基準については、それぞれの確率を誤差±10%以内といった相対精度で推定できたとします。では、さらに緩い判定基準――誤判定の確率が「1兆分の1」まで下がる基準――についても同じ相対精度と信頼度で確率を推定できるようにするには、**事前テストでプログラムに画像を通す総回数（データ収集の回数）をどれだけ増やす必要があるでしょうか。**

### 主結果

検査の点数をガウス二次形式で表します。計算量の単位は、こちらが選んだベクトルに行列を掛け、その結果を正確に受け取る操作（行列ベクトル積）1回です。一度集めた情報を使って、誤判定の確率が指定した下限以上になるすべての判定基準で、相対誤差を所定の範囲に収めることを目指します。

固有値がゼロから離れた固定の正の区間にある実対称行列について、最悪の場合に必要な行列ベクトル積の回数の上界と下界が、定数倍の範囲で一致することを示しました。相対精度と信頼度を固定すると、必要回数は、推定したい最小確率の逆数の対数に比例して増え、行列の次元と同じ規模で頭打ちになります。

冒頭の例では、1兆は100万の2乗なので、**必要回数を決める対数の項は2倍**になります。これは回数の増え方を示す結果で、実際の回数がちょうど2倍になるという保証はありません。行列ベクトル積を得た後の計算時間は評価に含めていません。

本稿では、トレースや高次のスペクトルモーメントが既知の場合に必要回数がどう変わるかも調べています。第7節では、合成画像を使ったカメラ検査の実験を紹介します。
