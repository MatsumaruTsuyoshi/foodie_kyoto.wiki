Welcome to the foodie_kyoto wiki!

# 設計思想

## アーキテクチャ
[クリーンアーキテクチャ](https://resocoder.com/2019/08/27/flutter-tdd-clean-architecture-course-1-explanation-project-structure/)

db <- data source <- (model) <- repository <- (entity) <- use case <- (model※) <- controller <- state <- ui

※必要な場合のみ

## デザインパターン
* MVVM
* Result
* シングルトン(entityは　シングルトン + final（変数） にして書き換えをしない)
*  

## ディレクトリ構成
* layer-first
