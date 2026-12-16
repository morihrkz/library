# library リポジトリの作業指示

「余白の書庫」（ GitHub Pages で公開する静的サイト）のリポジトリである。構成は、ポータルの `index.html` 1 枚、記事の `*.html` 、 `README.md` 、 `future-article-themes.md` （次に書く記事の計画）。 ビルド工程と外部ライブラリは使わない。 JavaScript は、 `index.html` の本文検索（後述）にだけ使い、記事には使わない。

## HTML 記事の意匠
記事には、常にスキル `html-article-style` （ `~/.claude/skills/html-article-style/SKILL.md` ）を使う。 HTML 記事の新規作成、 Markdown → HTML 変換、既存記事の意匠の修正・検証のどれも同じである。

- 記事の意匠の正はこのスキルである。配色・寸法・マークアップ・仕上げの検査は、すべてスキル側に書かれている。この `CLAUDE.md` にコピーしない。
- 既存の記事は、すべて `html-article-style` に移行済みである(2026 年 12 月 16 日)。
- スキルを適用するのは記事だけで、 `index.html` は含まない。 `index.html` は別の意匠で、仕様は後述の「 index.html の構造」にある。
  - 例 : スキルは内側のラッパーを作らないが、 `index.html` は `.wrap` を使う。記事用の検査（ `font-family` やラッパーの検出など）を `index.html` にそのまま当てて、誤検出を直さない。

## 規約の書き方
- 規約の本体は、記事ならスキル（ `SKILL.md` ）、 `index.html` ならこの `CLAUDE.md` に置く。どちらも、既存ファイルを一つも見ずに、同じ意匠へ到達できる粒度で書く。
- 確定している CSS ・マークアップは、文章で要点を述べるだけでなく、コード片としてそのまま載せる。
- 既存ファイルを見て初めて分かった約束事に気づいたら、その場で規約に昇格させる。記事の約束事ならスキルへ、 `index.html` の約束事ならこの `CLAUDE.md` へ書く。
- 規約の例示が実物と食い違うときは、実物に合わせて規約を書き換え、その方式にした理由も添える。
- 理由 : 規約が実物より古くなると、存在しない構造を前提に作業してしまう。

## git の運用
- `main` へ直接コミットし、 `git push origin main` する。ブランチを切る提案や確認は不要である。
  - 理由 : GitHub Pages が `main` から直接公開しており、ブランチに積むとサイトが更新されない。単一著者の個人サイトで、レビューを挟む相手もいない。
- プッシュがリモートの新規コミットで拒否されたら、 force push せず作業を止めて報告する。
- コミットメッセージは、既存履歴に合わせて英語の命令形で 1 行に書く（例 : `Add article on …` 、 `Update …` 、 `Revise …` 、 `Rewrite …` ）。ポータルへの登録まで含む記事の追加は、 `Add article on … and register it in the portal` とする。
- 同期を頼まれたら、 `git status` の前に必ず `git fetch origin` を実行する。
  - 理由 : `git status` はローカルに残る古いリモート追跡参照と比べるだけなので、上流の変更を見逃す。
- 作業中、自分が触れていないファイルに差分が出ても、確認や警告で作業を止めず、「この差分は私の作業ではない」と事実を一行添えるだけにする。ユーザー本人の手作業であることが多い。
  - 編集の直前にファイルを読み直し、読み込んだ内容の上に変更を重ねる。
- プッシュ後に公開サイトへの反映を確かめるよう頼まれたら、 `gh api repos/morihrkz/library/pages/builds/latest` を実行し、 `"status":"built"` になるまで繰り返す。
  - `gh` がない PC では、公開 URL を `ctrl+shift+r` で開き、変更が反映されたかを目で確かめる。
  - 公開 URL は `https://morihrkz.github.io/library/<ファイル名>.html` である（トップは `https://morihrkz.github.io/library/` ）。ビルドは、プッシュから 10 〜 20 秒で終わることが多い。
  - 同じ URL をブラウザで見直すときは、キャッシュを避けるため `ctrl+shift+r` で再読み込みする。
  - 理由 : プッシュしただけでは、公開サイトが最新だとは限らない。
- 「コミットから push まで一気通貫で」のように、手順の両端を明示して頼まれたら、途中で確認を挟まずに続けて実行する。実行後に、コミットのハッシュと push の出力を示す。
  - 依頼に含まれない操作（ force push 、ブランチの削除など）は、個別に確認する。
- コミットを提案する前に、頼まれた編集の範囲より広い見直しを、一度行う。
  - （1）ファイル間のメタ情報（件数、タイトル、他のファイルを指すラベル）の整合。確かめる場所は、「 index.html の構造」の「件数・テーマ構成が載る場所」に挙げた。
  - （2）記事の `<style>` を雛形としてコピーしたときに残る、未使用の CSS クラスや id 。
  - 見つけたものは一覧で示し、削除は承認を得てから行う。

## 検証
- 見た目や挙動に関わる変更（レイアウト、レスポンシブ、目次や脚注のリンクなど）は、 Claude in Chrome で実際に開いて確かめてから、完了を報告する。
  - `navigate` は `file://` を拒否する。作業ディレクトリで `python -m http.server` を一時起動し、 `http://127.0.0.1:PORT/...` 経由で開く。確認後は、サーバーを必ず停止する。
  - レスポンシブの確認幅は、 `index.html` なら 760px と 480px の境目の前後、記事なら 640px の前後と 1240px の前後（ 1240px 以上で目次が左に固定される）である。
  - 同一タブでの `location.hash` だけの遷移は、スクリプトを再実行しない。ページ内リンクは、新規タブで完全に読み込んでも確かめる。
- 記事と `index.html` はライト固定とする（記事は `color-scheme: only light` 、 `index.html` は `light` ）。スキルにもダークの仕様はない。新しい記事にもダーク用の変数を入れない。
  - ダークモードの作業を頼まれたら、方針（全体に広げるか、外すか）をユーザーに確認する。

## 記事の内容と表記
- 数字の表記は、 `~/.claude/skills/_shared/notation.md` の「数字」節に従う。
- 記事の冒頭部は、キッカー（ `.kicker` ）、タイトル（ `<h1>` ）、副題（ `.subtitle` ）、リード文（ `.lede` ）の順で、 `<title>` は `<h1>` と対応させる（詳細はスキルの「冒頭部」の節）。
- 「学術論文的か」の確認を頼まれたら、本文の文体だけでなく、 `<title>` ・ `<h1>` ・ `.subtitle` の語尾（「〜読み解く」のような随筆的な動詞は不可）と、ファイル名が主題を反映しているかまで点検する。
  - 記事の主題を書き換えたときは、タイトル一式（ `<title>` ・ `<h1>` ・ `.subtitle` ・メタ情報帯 `.meta` 。 `.meta` は任意）とファイル名の整合を、次のレビューで自発的に確かめる。 `index.html` のカード（見出し・説明文・ href ）がずれていないかも洗い出す。
  - ファイル名の変更は GitHub Pages の公開 URL を変えるので、リネームの可否は実行前に必ず確認する。
  - リネームしたら、旧 URL は切れる。転送ページは置かない（ユーザーの方針。旧 URL との断絶より、リポジトリの単純さを優先する）。リネームは `git mv` で行い、履歴を保つ。
- 新しいファイル名の指定に拡張子が無いときは、ディレクトリの慣例（このリポジトリでは `.html` ）を補って進めてよい。質問で止まらない。拡張子が混在している場合は質問する。
- 新しいファイル名は、小文字の英数字とハイフン（ kebab-case ）で、主題を表す語にする（例 : `undermining-effect.html` ）。連作は `<主題>-01-<内容>.html` のように連番を、書評は `review-` を頭に付ける。
- library と reading の、リポジトリを越える参照はしない。公開する HTML には、もう一方のリポジトリの記事・ページ・サイトへのリンク（公開 URL 、 GitHub の URL 、相対パス）も、題名や「別稿」などの文章による指し示しも書かない。

## index.html の構造
`index.html` はポータルで、記事とは別の意匠の 1 枚物である（ `<style>` 内蔵、 JavaScript は本文検索の 1 本だけ）。記事を 11 のテーマに分け、各テーマの下を小見出しごとのカード群に分ける。テーマの並びは、「考える道具（論理・科学）→人（自己・意味・集団・道徳・働く・学ぶ）→社会（情報・選挙・国と体制）」の順である。折りたたみ（アコーディオン）、トグルは無い。全テーマは、検索していないときは常に展開されている。

### 本文検索
ヘッダー内の `nav.indexbar` の直後に、検索窓（ `form.search` ）がある。末尾の `<script>` が、入力欄へのフォーカス時に全カードのリンク先を `fetch` し、本文を集めて検索する（実行時に取得する方式）。

- 記事を足しても、検索の対象は自動で増える。索引ファイルやビルド工程は無い。カードは `a.card` で、リンク先は同じディレクトリの `*.html` に限る。
- 空白区切りの語をすべて含む記事に絞り、一致箇所の抜粋（ `span.card-snippet` ）を `<mark>` 付きで出す。語の間の空白は無視する。 Esc で入力を消す。
- 絞り込みは `hidden` 属性で行う。 `.card` や `.cards` は `display` を指定しているので、 `[hidden] { display: none !important; }` が必要である。
- 検索中は `body.searching` が付き、カードは 1 列表示になる（ 3 列のままだと、行が埋まらず罫線色の灰色の空きマスが残るため）。テーマ一覧（ `nav.indexbar` ）は、リンク先の節が隠れるので、検索中は隠す。
- `file://` で直接開くと `fetch` が失敗する。ウェブサーバー経由（公開 URL や `python -m http.server` ）で開く。
- `portal.html` は別プロジェクトのファイルで、このリポジトリの管理対象ではない。同じ方式の検索窓があるが、触れない。

### 階層とマークアップ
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
- 新しい記事は、該当テーマの該当する `div.cards` に `a.card` として追加する。群に合うものがなければ、小見出し（ `h3.group-label` ）と `div.cards` を足す。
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

### 件数・テーマ構成が載る場所
件数は、すべて手書きで、自動集計されない。記事を足す・移す・外すたびに、次を合わせる。

1. `index.html` のヒーロー `.hero-note` の総数（ `<strong>N</strong>` ）とテーマ数（「 11 のテーマ」）。
2. `index.html` の `<meta name="description">` の総数。
3. `index.html` の各 `.count`（ `N ARTICLES` ）。カード数と一致させる。
4. `README.md` の総数（冒頭と、ファイル構成の `*.html` 行）、テーマ数（「 11 のテーマ」）、テーマ表の内容。
5. `future-article-themes.md` の対象本数と、本数の集計表。ただし、この文書は基準日時点の記録なので、本数を書き換えず、基準日以降に記事を足した旨を一言添えるにとどめてよい。

カード数と記事数は、次のコマンドで機械的に数えて照合する。 `.count` は、テーマごとにカード数と一致するかを見る。

```
grep -o 'class="card"' index.html | wc -l                       # カード数。 *.html の本数 - 1 （ index.html ）と一致
ls *.html | grep -v '^index.html$' | wc -l                      # 記事数
```
記事ファイルのうち、どのカードからも `href` されていないものがないかも確かめる。

### 意匠の要点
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
- 上記以外の値は、 `index.html` の `<style>` が正である。この `CLAUDE.md` に全文を写さないのは、写しが古くなって実物と食い違うのを避けるためである。数値を変えたら、上の表とコード片だけ合わせる。

### 構成についての相談
- 一覧ページが長くなった、分類を見直したい、という相談には、現在の構成（ 11 テーマ・小見出し・カード）の中でできること（群の分け直し、テーマの統廃合、説明文の整理）を先に検討する。折りたたみやタブの導入は、本当に必要になってから提案する。
- 分類軸や構成について見解を求められたら、無難に追認せず、擁護できる点を挙げたうえで問題点を具体的に名指しし、「私ならこうする」と代替案を一つ推す。
  - 提案と実行は分ける。実際に作り直すのは、承認を得てからにする。
  - ユーザーの信条は「変わることを躊躇しない」である。既存の構造を保つことより、より良い形への作り直しを優先する。
