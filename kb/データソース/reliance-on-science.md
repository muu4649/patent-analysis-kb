---
id: reliance-on-science
title: Reliance on Science（特許から論文への引用の公開データ）
title_en: Reliance on Science
type: データソース
stage: [母集団作成, 前処理, 分析]
purpose: [研究開発, 政策, 経営戦略, 投資・提携]
level: 応用
tags: [引用, データ整備, 統計, 研究開発, 米国]
origin: Marx・Fuegi（2019 年に公開、2020・2021 年の論文で説明。アルフレッド・P・スローン財団の助成）
related: [science-linkage, science-driven-novelty, patentsview, lens-org, patstat]
sources:
  - title: Marx, Fuegi, Reliance on Science（Zenodo のデータセット。2025 年までの特許から論文への引用）
    url: https://zenodo.org/record/7894136
    accessed: 2026-12-15
  - title: Marx, Fuegi, Reliance on science - Worldwide front-page patent citations to scientific articles, Strategic Management Journal 41(9)（2020）
    url: https://doi.org/10.1002/smj.3145
    accessed: 2026-12-15
  - title: Marx, Fuegi, Reliance on science by inventors - Hybrid extraction of in-text patent-to-article citations, Journal of Economics & Management Strategy（2021 年オンライン公開）
    url: https://doi.org/10.1111/jems.12455
    accessed: 2026-12-15
verification: 確認済み
status: 現行
next_review: 2027-12-15
updated: 2026-12-15
relations:
  complements: [patentsview, lens-org]
---
# Reliance on Science（特許から論文への引用の公開データ）

## 概要

特許が引用した学術論文を、論文のデータベースの 1 件ごとに突き合わせて公開しているデータセットである。特許の引用欄の論文は書き方がまちまちで、そのままでは論文の書誌と結べない。この突き合わせの手間を省き、科学への近さ（science-linkage）を大きな母集団で測れるようにする。最初の版は、世界の登録特許の表紙に載った引用を 1800 年以降の論文に結んだもので、対応ごとに確からしさの点数が付いている [S2]。

## 収録内容

Zenodo の最新の版は、2025 年までの特許から論文への引用と、同じ発明を特許と論文の両方で出した組（特許・論文の対）を含む [S1]。

- 引用のファイル（pcs_oa_uspto.csv）: 引用ごとに、出願人と審査官のどちらが付けたかの印、確からしさの点数（1〜10）、表紙だけ・本文だけ・両方のどこに出たかの区別を持つ [S1]
- 以前の版と違い、このファイルは米国特許庁の特許だけになった [S1]
- 特許・論文の対のファイル（finalpppsadjusted.csv）: 米国特許庁の特許で 2021 年まで [S1]

本文中の引用は、米国特許庁と欧州特許庁の特許の全文から、手で調整した規則と機械学習の部品を組み合わせて取り出した。確かめ用の 5,939 件で、正確さ 99.4% のとき再現率は 78%（書き誤りの無い引用では 88%）だった [S3]。

## 使い方

1. 分析する特許の番号の一覧を作る（PatentsView などで米国特許の母集団を作る）。
2. 引用のファイルを特許番号で結合し、確からしさの点数の閾値を決めて残す。
3. 出願人の付けた引用と審査官の付けた引用を分け、表紙と本文の区別も残したまま、特許 1 件あたりの論文の引用数を数える。
4. 引用された論文の分野・所属を論文のデータベースで引き、分野ごと・機関ごとに集計する。

（架空の例）米国の電池の特許 5,000 件を結合し、点数 5 以上の引用だけを残すと、1 件あたり平均 3 本の論文を引用していた。引用された論文の所属を数えると上位 10 機関が引用の 4 割を占め、共同研究の候補の一覧ができる。

## 注意点

- 利用条件は非営利に限る（クリエイティブ・コモンズの表示・非営利）。商用の利用は作成者に問い合わせる必要がある [S1]。社内の業務で使う前に条件を確かめる。
- 最新の引用のファイルは米国特許だけである。欧州や日本の特許を扱うときは、以前の版の範囲と更新の時期を確かめる [S1]。
- 対応は確率的で、誤った対応も漏れも残る。点数の閾値で結果が変わるため、閾値を変えて結論が動かないかを確かめる。
- 審査官が付けた引用を発明者の知識の流れとして数えない。印を使って分ける。

## 関連

これを使う指標は science-linkage、引用に頼らない科学の影響の測り方は science-driven-novelty。米国特許の書誌は patentsview、論文と特許を一緒に探せる無料の検索は lens-org、世界の書誌の統計は patstat を参照。
