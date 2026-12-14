---
id: science-linkage
title: サイエンス・リンケージ（特許から論文への引用による科学への近さ）
title_en: Science Linkage (Patent-to-Article Citations)
type: 指標
stage: [分析, 解釈]
purpose: [研究開発, 経営戦略, 政策, 投資・提携]
level: 実務
tags: [引用, 研究開発, 統計, データ整備, 価値評価]
origin: 玉田ほか（2004, RIETI）が日本の特許の本文から算出。世界の特許の公開データは Marx・Fuegi（2020・2021）
related: [reliance-on-science, science-driven-novelty, backward-citations, combining-nonpatent-info, non-patent-literature-search, examiner-citations-knowledge-flow]
sources:
  - title: Tamada, Naito, Gemba, Kodama, Suzuki, Goto, Science linkages in technologies patented in Japan, RIETI Discussion Paper 04-E-034（2004）
    url: https://www.rieti.go.jp/jp/publications/dp/04e034.pdf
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
  requires: [reliance-on-science]
  alternative_to: [science-driven-novelty]
  complements: [backward-citations]
method:
  questions: [この技術分野の特許はどれだけ学術論文に頼っているか, どの企業・分野が基礎研究に近いところで発明しているか]
  input:
    required: [特許ごとの非特許文献の引用（論文に突き合わせたもの）, 特許の分類, 出願年]
    optional: [引用が表紙か本文かの区別, 出願人と審査官のどちらが付けたかの区別, 突き合わせの確からしさの点数]
  output: [特許 1 件あたりの論文の引用数, 分類・出願人・年ごとの平均, 引用された論文の分野・機関の一覧]
  suitable_for: [分野ごとの科学への近さを比べる, 産学連携や共同研究の相手の候補になる論文・機関を探す, 基礎研究の成果が発明に使われた跡をたどる]
  unsuitable_for: [1 件の特許の価値の判断, 引用の慣行が違う特許庁の間の単純な比較, 引用されない形での科学の影響の測定]
  quality_checks: [表紙の引用だけか本文の引用も含むかを確かめる, 突き合わせの確からしさの閾値を決めて誤った対応を抜き取りで確かめる, 審査官が付けた引用を分けて数える]
  human_judgment: [どの確からしさ以上の対応を数えるか, 分野の差を科学への近さと読むか引用の慣行の差と読むか]
---
# サイエンス・リンケージ（特許から論文への引用による科学への近さ）

## 定義

特許が学術論文をどれだけ引用しているかを数え、その技術が科学にどれだけ近いかを表す指標である。玉田らは、1994 年以降に発行された日本の特許公報の本文から非特許文献の引用を抜き出し、約 600 の分類に分けた 88 万件余りの特許について数え、これを科学と技術のつながりの強さを示す「サイエンス・リンケージ指数」とした [S1]。

## 何が分かるか

分野ごとの値を並べると、どの技術が研究の成果に直接頼っているかが見える。玉田らの集計では、分類ごとの指数は大きく違い、バイオテクノロジーに関わる技術が群を抜いて科学に近かった [S1]。技術によって新しい技術の生まれ方が違うことを示す結果である。

企業ごと・出願人ごとに集計すれば、基礎研究に近いところで発明している出願人を見分けられる。引用された論文の著者の所属を数えれば、共同研究や技術導入の相手の候補になる大学・研究機関も挙がる。

## 計算のしかた

1. 母集団の特許から非特許文献の引用を取り出す。表紙（書誌）の引用だけでなく、本文中の引用も対象にするかを決める。
2. 引用の文字列を論文のデータベースに突き合わせる。書き方がまちまちなため、突き合わせの確からしさを点数で持つ。Marx・Fuegi は、世界の登録特許の表紙の論文引用を 1800 年以降の論文に突き合わせ、対応ごとに確からしさの点数を付けて公開した [S2]。
3. 特許 1 件あたりの論文の引用数を数え、分類・出願人・年で平均する。

本文中の引用は、表紙の引用と性質が違う。Marx・Fuegi は米国特許庁と欧州特許庁の特許の全文から 1,680 万件の論文引用を取り出し、確かめ用の 5,939 件で、正確さ 99.4% のときに再現率 78%（書き誤りの無い引用では 88%）を得た [S3]。本文の引用は、時期・地域・分野がより多様で、自分の論文の引用が少なく、特許から特許への使い回しも少なかった [S3]。

## 具体例

（架空の例）電池の正極材料の母集団で、出願人 A の特許は 1 件あたり平均 6 本の論文を引用し、出願人 B は 0.5 本だったとする。A は大学の研究成果に近いところで発明していると読める。引用された論文の所属を数えると、ある大学の研究室が繰り返し現れ、共同研究の相手の候補になる。ただし、B が本文中で論文に触れているのに表紙に書いていないだけの可能性もあるため、本文の引用も含めて数え直す。

## 注意点

- 表紙の引用だけを数えると、科学の役割を小さく見積もる。論文引用のうち本文中の引用は半世紀前の 3 分の 2 から今は約 3 分の 1 に減ったが、表紙だけを使った先行研究を本文の引用を加えて追試すると、学術研究と商業の発明の関係が過小に出ていた [S3]。
- 表紙の引用には審査官が付けたものが混ざる。発明者が実際に頼った知識と、審査で見つかった関連の文献は分けて読む（examiner-citations-knowledge-flow を参照）。
- 引用の慣行は特許庁・分野・時期で違う。値の差がそのまま科学への近さの差とは限らない。比べるときは同じ特許庁・同じ年代にそろえる。
- 引用は直接のつながりしか捉えない。論文を引用せずに科学の知識を使った発明は漏れる。この弱点を補う指標に science-driven-novelty がある。

## 関連

データは reliance-on-science、特許から特許への引用は backward-citations、論文・市場の情報と組み合わせる考え方は combining-nonpatent-info、論文を探す調査は non-patent-literature-search を参照。
