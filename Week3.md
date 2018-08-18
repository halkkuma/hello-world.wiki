<img src="https://latex.codecogs.com/gif.latex?N" />はデータのサンプル数、<img src="https://latex.codecogs.com/gif.latex?L" />はクラス数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

* soft label (soft prediction)
  * モデルが出力するサイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトルのこと。
* hard label (hard prediction)
  * soft label内で最大値をとるクラス<img src="https://latex.codecogs.com/gif.latex?L" />のこと。
  * マルチクラス分類の場合…soft labelのargmaxで分類。
  * バイナリ分類の場合…soft labelを閾値で分類。

### Accuracy
  * 正しく分類されたオブジェクトの割合のこと。
  * Accuracyで最高精度となる場合の定数は？
    * 最も頻度の高いクラス。
    * Ex.猫と犬のデータが1:9の割合で存在する時、全て犬と予測する場合。
  * 問題点
    * ベースラインの精度が非常に高くなり得ること。
      * 猫と犬のデータが1:9の割合で存在する時、全て犬と予測した場合にAccuracyが0.9になる 。
    * soft labelを使わないため、予測における確信の度合い(confidence)が分からないこと。

### Logarithmic loss (logloss)
* ・Binary:
  * <img src="https://latex.codecogs.com/gif.latex?\hat{y}" />は、オブジェクトがクラス1に属する確率であると仮定する。
* ・Multiclass:
  * i番目の<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はサイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトルであり、その合計は1になる。要素は各クラスに属する確率を示す。
  * 実用上では、LogLossの値は、0<=LogLoss<=1ではなく、0<LogLoss<1となるように式が組まれる。
  * LogLossは完全な間違いに大きいペナルティを与える。小さな間違いは許容するが、間違いが大きくなるになるにつれてよりシビアになる。
* Logarithmic loss で最高精度となる場合の定数は？
  * データセットに含むクラスの割合と同じベクトル。
  * Ex.猫と犬のデータが1:9の割合で存在する時、猫と犬を1:9の割合で予測する場合。

### Area Under Curve(AUC ROC)
  * バイナリ分類のみ使用可
  * 予測値の順序のみに依存する
  * 2種類の解釈の仕方
    * Area Under Curve
      * 図
    * ペアの順序
      * 図
  * 最高精度となる場合の定数は？
    * ランダムな予測をした場合に、約0.5になる。（ベースラインが不変）
### Cohen's Kappa
* Cohen's Kappa の動機付け
  * Accuracyが1の時に1になり、Accuracyがベースラインの時に0になるメトリクスを考える。Accuracyの正規化と言える。
  * 式
* Cohen's Kappa
  * 上記式の分母を少し変更したもの。
  * 式
  * pe…予測値の順序をシャッフルしたもので計算したAccuracyの平均値。
  * その他サイトの分かりやすい説明
    * 実測値と予測値の一致が偶然生じる確率を考慮し、それを除外して、さらに厳しく判断結果の信頼性を問うというものである。
    * http://www.ipc.hokusei.ac.jp/~z00105/wiki_res/wiki.cgi?%A5%B3%A1%BC%A5%A8%A5%F3%A4%CE%A5%AB%A5%C3%A5%D1%A1%CA%B7%B8%BF%F4%A1%CB
  * 別の式
* Weighted Cohen's Kappa
  * 式
  * Error weighted matrixを用意し、Confusion matrixと要素同士で加重和を取る。
  * 間違ってほしくない予測値と実測値の組み合わせに対して、ウェイトを大きくできる。
  * 多くのケースではError weighted matrixは下記のシンプルな方法で表現される。
  * 図
* Quqdratic weighted kappa
  * Kaggleのいくつかのコンペで使われた。
  * Inter-rater agreement coefficientと表記されたりする。

## Classification metrics optimization I
### LogLoss
* LogLossを使える手法
* Tree-based
  * XGBoost, LightGBM
* Linear models
  * Logistic Regression
  * SGDClassifier
  * Vowpal Wabbit
* Neural nets
  * PyTorch, Keras, TF, etc...
* RFは精度良くないが、向上させる方法はあるらしい？
* 予測値のキャリブレーション
  * 予測値をキャリブレーションすることでLogLOSSが減少する
* Platt scaling
  * 予測値にロジスティック回帰を適用する。
* Isotanic regression
  * 予測値にIsotanic回帰を適用する。
* Stacking

### Accuracy

## Classification metrics optimization II

### AUC


### Cohen's Kappa
