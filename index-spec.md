# index.html の仕様

`index.html` の検索窓・スクリプト・マークアップ・意匠・テーマを変えるときと、一覧の構成を相談されたときに読む。記事のカードの足し方と、件数の合わせ方は、 `CLAUDE.md` の「 index.html の構造」にある。

## 階層とマークアップ
```
header
  div.topline            # ブランド名と英語の副題
  div.hero               # eyebrow + h1 + p.intro と、右に div.hero-note（総数と、テーマ数）
  nav.indexbar           # 11 テーマへのページ内リンク（ pill 型。 a href="#<id>" ）
main
  section.cluster#<id>   # 1 テーマ
    div.cluster-head     # span.cluster-no + h2 + span.count + p.cluster-desc
    h3.group-label       # 小見出し（任意で span.group-note を内包）
    div.cards            # カード群（ 4 枚の群は div.cards.quad ）
      a.card             # span.card-title + span.card-desc
footer
```
- 1 テーマの見出しは `<span class="cluster-no">NN / ENGLISH</span>` 、 `<h2>` 、 `<span class="count">N ARTICLES</span>` 、 `<p class="cluster-desc">` の 4 つ組である。
- テーマは、次の順に並べ、 `section.cluster` の `id` は次の値にする。 `id` は、 `cluster-no` の英語名と一致するとは限らない（ `nav.indexbar` の `href="#<id>"` と一致させる）。

  | `cluster-no` | `id` | テーマ |
  | --- | --- | --- |
  | `01 / LOGIC` | `logic` | 論理と言葉 |
  | `02 / SCIENCE` | `science` | 科学の線引きと自然の説明 |
  | `03 / SELF IMAGE` | `selfimage` | 自己像と心の支援 |
  | `04 / MEANING` | `meaning` | 自由と意味 |
  | `05 / GROUPS` | `groups` | 比較と集団 |
  | `06 / MORALITY` | `morality` | 道徳判断と公正 |
  | `07 / WORK` | `work` | 動機と働くこと |
  | `08 / LEARNING` | `learning` | 学びと教育 |
  | `09 / BELIEF` | `belief` | 情報と信頼 |
  | `10 / POLITICS` | `politics` | 選挙・民意・政党 |
  | `11 / WORLD` | `world` | 国と体制を比べる |

  - テーマを足す・統合する・並べ替えるときは、 `cluster-no` の連番、 `id` 、 `nav.indexbar` の順序をそろえて直し、この表も書き換える。旧 `id` を別の内容に使い回さない（ページ内リンクが別のテーマを指すため）。

## 本文検索
ヘッダー内の `nav.indexbar` の直後に、検索窓（ `form.search` ）がある。末尾の `<script>` が、入力欄へのフォーカス時に全カードのリンク先を `fetch` し、本文を集めて検索する（実行時に取得する方式）。

- 記事を足しても、検索の対象は自動で増える。索引ファイルやビルド工程は無い。カードは `a.card` で、リンク先は同じディレクトリの `*.html` に限る。
- 空白区切りの語をすべて含む記事に絞り、一致箇所の抜粋（ `span.card-snippet` ）を `<mark>` 付きで出す。語の間の空白は無視する。 Esc で入力を消す。
- 絞り込みは `hidden` 属性で行う。 `.card` や `.cards` は `display` を指定しているので、 `[hidden] { display: none !important; }` が必要である。
- 検索中は `body.searching` が付き、カードは 1 列表示になる（ 3 列のままだと、行が埋まらず罫線色の灰色の空きマスが残るため）。テーマ一覧（ `nav.indexbar` ）は、リンク先の節が隠れるので、検索中は隠す。
- `file://` で直接開くと `fetch` が失敗する。ウェブサーバー経由（公開 URL や `python -m http.server` ）で開く。
- `portal.html` は別プロジェクトのファイルで、このリポジトリの管理対象ではない。同じ方式の検索窓があるが、触れない。

## 意匠の要点
配色は、記事（スキル `html-article-style` の配色）に合わせる。合わせるのは色だけで、レイアウトや文字の扱いは `index.html` 独自である。色は `:root` の変数だけで指定し、直書きしない（ `meta name="theme-color"` の `#fff` を除く）。

| 役割 | 変数 | 値 |
| --- | --- | --- |
| 背景 | `--paper` | `#fff` |
| 本文文字 | `--ink` | `#000` |
| 補助文字 | `--muted` | `#3b4350` |
| 罫線 | `--line` | `#6b7480` |
| アクセント | `--accent` | `#00205b` |
| アクセントの淡色（ホバー背景） | `--accent-soft` | `color-mix(in srgb, var(--accent) 9%, var(--paper))` |
| 検索一致のマーカー | `--mark` | `#ffd400` |

- `--accent-soft` は、記事と違い `transparent` ではなく `--paper` と混ぜる。カード群は罫線色の背景で 1px の隙間を作っているため、半透明にすると、ホバーしたカードに罫線色が透けるためである。
- 余白は `.wrap { padding-inline: clamp(1rem, 4vw, 4rem); }` で決め、幅の上限を設けない。
- カードは 3 列グリッド（ `.cards` ）で、列間は背景色を罫線色にして 1px の隙間で作る。最後の 1 枚が行を余らせるときは、残りの幅を埋める。 4 枚の群は 2 列（ `.cards.quad` ）にし、この埋め込みは行わない。
```css
.cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1px; background: var(--line); border: 1px solid var(--line); }
.cards.quad { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.card:last-child:nth-child(3n+1) { grid-column: span 3; }
.card:last-child:nth-child(3n+2) { grid-column: span 2; }
.cards.quad .card:last-child:nth-child(n) { grid-column: auto; }
```
- ブレークポイントは 760px （カードを 2 列、ヒーローを 1 列）と 480px （カードを 1 列、 `.quad` も 1 列）の二つ。 760px では、最後の 1 枚の埋め込みも 2 列用（ `span 2` ）に切り替わる。
- 文字サイズは px で書く（記事は rem だが、 `index.html` は px ）。書体は指定しない。
- 上記以外の値は、 `index.html` の `<style>` が正である。この資料に全文を写さないのは、写しが古くなって実物と食い違うのを避けるためである。数値を変えたら、上の表とコード片だけ合わせる。

## 構成についての相談
- 一覧ページが長くなった、分類を見直したい、という相談には、現在の構成（ 11 テーマ・小見出し・カード）の中でできること（群の分け直し、テーマの統廃合、説明文の整理）を先に検討する。折りたたみやタブの導入は、本当に必要になってから提案する。
- 分類軸や構成について見解を求められたら、無難に追認せず、擁護できる点を挙げたうえで問題点を具体的に名指しし、「私ならこうする」と代替案を一つ推す。
  - 提案と実行は分ける。実際に作り直すのは、承認を得てからにする。
  - ユーザーの信条は「変わることを躊躇しない」である。既存の構造を保つことより、より良い形への作り直しを優先する。
