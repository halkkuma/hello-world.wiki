<img src="https://latex.codecogs.com/gif.latex?N" />はデータのサンプル数、<img src="https://latex.codecogs.com/gif.latex?L" />はクラス数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

* soft label (soft prediction)
  * モデルが出力するサイズLのベクトルのこと。
* hard label (hard prediction)
  * soft label内で最大値をとるクラスLのこと。
  * マルチクラス分類の場合…soft labelのargmaxで分類。
  * バイナリ分類の場合…soft labelを閾値で分類。

* Accuracy
  * 正しく分類されたオブジェクトの割合のこと。
  * Accuracyで最高精度となる場合の定数は？
    * 最も頻度の高いクラス。
    * Ex.猫と犬のデータが1:9の割合で存在する時、全て犬と予測する場合。
  * 問題点
    * ベースラインの精度が非常に高くなり得ること。
      * 猫と犬のデータが1:9の割合で存在する時、全て犬と予測した場合にAccuracyが0.9になる 。
    * soft labelを使わないため、予測における確信の度合い(confidence)が分からないこと。

* Logarithmic loss (logloss)
* ・Binary:
  * <img src="https://latex.codecogs.com/gif.latex?\hat{y}" />は、オブジェクトがクラス1に属する確率であると仮定する。

* ・Multiclass:
  * i番目の<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はサイズLのベクトルであり、その合計は1になる。要素は各クラスに属する確率を示す。
  * 実用上では、LogLossの値は、0<=LogLoss<=1ではなく、0<LogLoss<1となるように式が組まれる。
  * LogLossは完全な間違いに大きいペナルティを与える。小さな間違いは許容するが、間違いが大きくなるになるにつれてよりシビアになる。

* Logarithmic loss で最高精度となる場合の定数は？
  * データセットに含むクラスの割合と同じベクトル。
  * Ex.猫と犬のデータが1:9の割合で存在する時、猫と犬を1:9の割合で予測する場合。

