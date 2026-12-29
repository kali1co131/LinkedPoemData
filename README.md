# LinkedPoemData
北詩南歌 (Callio & Bragi)や陽花 & 歌理菜など、歌理菜が一員として詠む長歌連歌のデータ録。LWLM形式による。

## 構成

- チーム名ディレクトリの下に、作品名の `.lwlm` ファイルを置く。例: `北詩南歌/置き手紙と机の上.lwlm`
- 運用状態 (次の給題・始め人・再開目安など) は同基名の `.state.yaml` に分ける。例: `北詩南歌/置き手紙と机の上.state.yaml`
- 講評テキストは LWLM 側に入れる。

## LWLM 暫定表記について

LWLM (Literature Work Living Markup-language) の構文は未確定である。本リポジトリの `.lwlm` ファイルは、LWTM 0.2 の Meta / Work / Stanze / Verse / Foot 構造を、ChatGPT との会話で方向が決まっている LWLM 構文 (Gradle 構文ベース、meta の中身はスキーマでキーと値形式を縛った YAML マップ、属性は識別名と `{` の間に置き、属性が1個なら `キー: 値`、複数ならカンマ区切りで括弧なし、XML 構文からの `<shy/>` タグは維持) に寄せた暫定表記であり、LWLM 正式構文が決まったら変換する。

- `meta`: title / authors / kind / createdAt
- `work`: 作品本体。`stanze` が連 (nr と給題 name)、`verse` が行 (nr と作者 author)、`foot` が五音・七音の句
- `foot` は読み仮名付きで `foot {本文 ruby よみ}` と書く。読みは平仮名で、独立の音として数えない拗音は捨て仮名で書く (例: `ちゃ`、`ひょうさつ`)。長音符は使わず、歴史的仮名遣いに沿う。字余りは `foot extra: <差分> {本文 ruby よみ}`、字足らずは `foot insuf: <差分> {本文 ruby よみ}` と属性に付ける
- 文字列は YAML と同じく、紛らわしくなければクオートを省略できる (例: `author: 歌理菜`、`name: 冬の不在`)。日付や `lang: ja` など型が曖昧になるものと、講評の長文はクオートを維持する
- `critique`: その連の講評要旨
- 欠落がある連は、行を捏造せずコメントで欠落を明示する。
