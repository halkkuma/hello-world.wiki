* 
* 

* soft label (soft prediction)
  * モデルが出力したサイズL(クラス数)のベクトルのこと
* hard label (hard prediction)
  * soft label内の最大値のクラスLのこと
  * マルチクラス分類の場合…soft labelのargmaxで分類
  * バイナリ分類の場合…soft labelを閾値で分類

* Accuracy
  * 正しく分類されたオブジェクトの割合のこと
  * Accuracyで最高精度となる場合の定数
    * 最も頻度の高いクラスのみを予測する場合
  * 問題は、ベースラインの精度が非常に高くなりうること
    * 猫と犬のデータが1:9の割合で存在する時、全て犬と予測した場合にAccuracyが0.9になる。   
  * soft labelを使わないため、予測における確信の度合い(confidence)が分からない。

* Logarithmic loss (logloss)
* ・Binary:
* 要するに、

* ・Multiclass:
* 要するに、
