# How many matrix–vector products determine rare Gaussian quadratic-form probabilities?

[English draft (PDF)](paper.pdf) · [日本語版の草稿（PDF）](paper.ja.pdf) · [日本語の解説](#日本語)

Consider a factory inspection where a camera photographs a part and forms a difference image against a reference template. Inside the system, an **image-processing program (inspection filter)** enhances features such as local brightness differences and summarizes the processed image into a single score. During routine inspection, each part is scored once: if the score exceeds a threshold, the part is rejected as defective; otherwise it passes. Even for a good part, camera noise can push the score over the threshold and trigger a false rejection.

Before operating the line, deciding where to set the threshold requires estimating how often good parts would be falsely rejected at each candidate threshold. Counting pass/fail outcomes directly would require millions of trials before rare false rejections even appeared.

Instead, we run an **offline pre-test** on a computer, feeding synthetic test images (such as random noise images) into the inspection program to probe how it behaves. Even without access to the program's internal formula, each run on a single input image returns not just pass or fail, but the **entire processed image (every pixel value)**. From these data, even test images with low, passing scores reveal which noise patterns the filter tends to amplify, letting us model how scores vary and estimate the false rejection probability across thresholds without waiting for a single false rejection to occur.

Suppose running the program a certain number of times in this pre-test lets us estimate the false rejection probability to a given relative accuracy (for example, within ±10%) across thresholds where that probability is at least one in a million (say, from one in ten down to one in a million). To extend the same relative accuracy and confidence to looser thresholds—where the false rejection probability drops to one in a trillion—**how much must we increase the total number of program runs in this pre-test?**

## What counts as one run?

We assume that the difference image of a good part consists of independent standard Gaussian noise after calibration. The program applies the same linear filter to every image. We know the noise model and the scoring rule. The unknown is the filter. We also assume its matrix is real and symmetric, with all eigenvalues in a known fixed positive interval bounded away from zero.

Write the pixels of a test image as a vector v. One run returns the vector Av. To compute the score, multiply each input pixel by the corresponding output pixel, sum over pixels and divide by two. Keeping the output also lets us feed it back into the program. This second run counts as another query and reveals how much a second pass amplifies the same patterns.

## How can we estimate a risk without observing a rejection?

Imagine a filter that simply multiplies every pixel by the same gain. One nonzero image reveals that gain by comparing input and output. For a good part the score is half the gain times a sum of independent squared standard normals. Once we know the gain, the chi-square distribution gives the risk at any cutoff.

A general symmetric filter amplifies different image patterns by different amounts. We can rotate coordinates to patterns that the filter scales individually. Standard Gaussian noise keeps its distribution under that rotation. The score is therefore half a sum of independent squared standard normals, each weighted by its own gain. These gains are the eigenvalues.

Summing input–output products across pixels gives us a way to estimate the sum of the gains. Summing squared output pixels lets us estimate the sum of squared gains. Even low-scoring images contribute to both measurements. How many such summaries do we need, and how accurately must we measure them to recover small risks? Section 1 explains why the pixel count drops out of the leading cost calculation.

## How much does the pre-test grow?

Start at probability one and count how many times you divide by ten to reach the smallest risk of interest. With no supplied moments and at fixed relative accuracy and confidence, the optimal worst-case number of calls grows **in proportion to that count** until it reaches the scale of the image dimension. Going from one in a million to one in a trillion takes that number from six to twelve. This doubles the logarithmic term in the bound. The theorem determines the cost up to constant factors. A particular program may need a different ratio.

There is a ceiling. For an image with n pixels, n runs suffice to recover the filter by turning on one pixel at a time. We count calls only. Computing probabilities from the responses can take additional time.

The guarantee covers all eligible thresholds together. For example, 90% confidence at 10% relative error means that with probability at least 90% over a fresh pre-test, every required estimate lies within 10% of its true value. Once the pre-test is complete, trying another threshold requires no more calls.

## What happened in the experiment?

Section 7 uses a synthetic 64 × 64 image filter. We ran 512 independent pre-tests at each budget and checked six or twelve thresholds. With 1,024 calls, 480 runs passed all six checks but only 400 passed all twelve. With 2,048 calls, 469 passed all twelve. These were the first tested budgets to exceed 90% success on the respective tasks.

Knowing the mean score of good parts changed the result sharply. With only two calls, 505 runs passed all twelve checks when the exact mean was supplied, compared with 25 when it was unknown. The paper explains why knowing the mean can help even when knowing the largest amplification factor does not change the worst-case rate.

These counts describe one filter and a finite set of thresholds. The proofs cover a whole class of filters and a continuum of thresholds, using a different estimation procedure.

---

## 日本語

### ガウス二次形式の希少事象確率を求めるには行列ベクトル積が何回必要か

[日本語版の草稿を読む（PDF）](paper.ja.pdf) · [英語版の草稿（PDF）](paper.pdf)

工場のカメラで部品を撮影し、見本との「差の画像」を作る検査を考えます。装置の中では、この画像を**画像処理プログラム（検査フィルター）**に通して明暗差などを強調し、処理後の画像から違いの大きさを1つの「点数」として計算します。本番の検査では、部品1個につき1回だけこの点数を出し、判定基準を超えれば不合格（不良品）、以下なら合格（良品）とします。ただし良品でも、撮影時のノイズで点数が基準を超え、誤ってはじかれることがあります。

工場を動かす前に「判定基準を何点に設定するか」を決めるには、基準ごとに良品がどれくらいの確率で誤ってはじかれるかを事前に見積もっておく必要があります。もし部品を何個も流して「不合格になった回数」だけを数えて確率を調べようとすると、まれな誤判定が実際に起きるまで何百万回も試さなければなりません。

そこで、事前にパソコン上でテスト用の画像（ランダムなノイズ画像など）をこの検査プログラムに何通りも入力し、プログラムのクセを調べる**事前テスト**を行います。プログラム内部の数式が直接分からなくても、画像を1枚入力するたびに、合否だけでなく**処理後の画像全体（全画素の値）**を受け取れます。そのデータを集めれば、合格レベルの低い点数しか出ないテスト画像からでも「どんなノイズが強調されやすいか」が分かるため、点数のばらつき方を計算して、誤判定が一度も起きなくても各基準での誤判定確率を推定できます。

いま、この事前テストでプログラムをある回数だけ呼び出してデータを集めることで、誤判定の確率が「100万分の1」以上（たとえば10分の1〜100万分の1）となる判定基準については、それぞれの確率を誤差±10%以内といった相対精度で推定できたとします。では、さらに緩い判定基準――誤判定の確率が「1兆分の1」まで下がる基準――についても同じ相対精度と信頼度で確率を推定できるようにするには、**事前テストでプログラムに画像を通す総回数（データ収集の回数）をどれだけ増やす必要があるでしょうか。**

### 事前テストの1回で何が分かるか

この研究では、良品と見本の差は、各画素に独立に加わる標準正規分布のノイズだけだと仮定します。ノイズの分布と採点方法は分かっています。分からないのは、検査フィルターが画像をどう変換するかです。フィルターは毎回同じ線形処理を行い、それを表す行列は実対称で、固有値はあらかじめ分かっている正の範囲に収まるとします。

入力画像の画素を一列に並べたものを v とすると、処理後の画像は Av と書けます。これを受け取るのが行列ベクトル積1回です。入力と出力の同じ位置の画素を掛けて足し合わせ、2で割った値を点数とします。出力画像を保存しておけば、その画像をもう一度プログラムに通して、同じ模様が繰り返しの処理でどれほど強まるかも調べられます。この場合、元の画像は1枚でも、呼び出しは計2回です。

### なぜ誤判定を一度も観測せずに確率を推定できるのか

例えば、フィルターがすべての画素の値を同じ倍率で増幅するだけなら、0でない試験画像を1枚通せば、入力と出力の比から倍率が分かります。良品の点数は、独立な標準正規変数の二乗和にその倍率の半分を掛けた値です。倍率さえ分かれば、カイ二乗分布を使って、どんな判定基準でも誤判定率を計算できます。

一般のフィルターでは、画像の模様によって増幅率が違います。ここで効くのが、標準ガウスノイズは座標軸を回転しても分布が変わらないという性質です。フィルターが各模様を個別に増幅するように座標軸を選び直すと、点数は、独立な標準正規変数の二乗にそれぞれの増幅率を掛けて足し、2で割った値になります。この増幅率が行列の固有値です。

事前テストでは、入力と出力の積を全画素で足した値や、出力の二乗を全画素で足した値から、増幅率の総和や二乗和を推定できます。点数が低い画像もこの測定に使えます。では、個々の増幅率が分からないまま、こうした集計値を何種類、どれだけ正確に測れば、まれな誤判定まで推定できるのでしょうか。本文の第1節では、画素数が必要回数の式から消える仕組みを説明します。

### 事前テストの回数はどれだけ増えるか

事前情報がなく、相対精度と信頼度を固定した場合、最悪の場合に必要な呼び出し回数は、画素数と同じ規模で頭打ちになるまでは、**確率1から出発して、調べたい最小確率に達するまでに10で割る回数**に比例して増えます。100万分の1なら6回、1兆分の1なら12回です。したがって、回数を決める対数の項は2倍になります。定理では必要回数を定数倍の範囲で求めているので、個々の装置での増加率には幅があります。

回数には上限もあります。例えば4,096画素なら、1画素だけを1にして残りを0にした画像を、位置を変えて4,096回入力すれば、各画素が出力全体にどう影響するかが分かります。これで行列全体が判明します。集めた情報から確率を計算する時間は、今回の評価には含みません。

ここで、相対誤差10%と信頼度90%は別の条件です。事前テストを最初からやり直したとき、**対象の判定基準すべてで同時に**推定値が真の値の90〜110%に収まる確率が90%以上、という意味です。一度テストを終えたら、判定基準を変えるたびに画像を入力し直す必要はありません。

### 合成画像を使った実験ではどうなったか

第7節では64×64画素の画像を使い、事前テストを512回繰り返しました。1回の事前テストでプログラムを1,024回呼び出すと、100万分の1までの6通りの基準で成功したのは480試行、1兆分の1までの12通りすべてで成功したのは400試行でした。呼び出しを2,048回に増やすと、12通りでも469試行が成功しました。試した回数の中で成功率が初めて90%を超えたのが、それぞれ1,024回と2,048回です。

良品の平均点がすでに分かっていると、結果は大きく変わります。呼び出しをわずか2回に固定して比べると、12通りすべてで成功したのは、平均点が未知の場合は25試行、正確な平均点を与えた場合は505試行でした。本文では、フィルターの最大増幅率が分かっても最悪時の回数の増え方は変わらない一方で、平均点が分かると回数を減らせる理由を調べます。

実験は特定のフィルターと有限個の判定基準での結果です。理論では、別の推定手順を使い、仮定を満たすすべてのフィルターについて、連続的に変わる判定基準の全範囲で精度を保証します。
