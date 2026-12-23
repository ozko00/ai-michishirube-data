# AIみちしるべ：無料書式と、生成AIの検証データ

[AIみちしるべ](https://ai.sanvia.co.jp/)（運営：株式会社SANVIA）が公開している、不動産の実務で使う無料の書式と、生成AIに仕事を頼んだ検証の記録を置いているリポジトリです。
どれもサイトで配信しているものと同じファイルです。登録や連絡なしで使えます。

- 書式の一覧（サイト）：https://ai.sanvia.co.jp/templates
- 検証データの一覧（サイト）：https://ai.sanvia.co.jp/data

## 何があるか

| 場所 | 中身 | 数 |
|---|---|---|
| [`templates/`](templates/) | 不動産の管理会社・管理組合・仲介の現場で使う書式（Word・Excel・PDF・テキスト）と記入例 | 102ファイル |
| [`data/ai-kensho-data.csv`](data/ai-kensho-data.csv) | 検証の記録の一覧（CSV。83行） | 1ファイル |
| [`data/experiments/`](data/experiments/) | 検証の記録の全文（AI への依頼文と、返ってきた出力） | 82ファイル |

## 書式（templates/）

書式ごとに、使う場面・書き方・書いてはいけない点を記事にまとめています。使う前に記事を読んでください。

### 入居者への掲示（建物・共用部）

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 無断駐車の警告文 | [Word](templates/mudan-chusha-keikokubun.docx) ・ [PDF](templates/mudan-chusha-keikokubun.pdf) ・ [テキスト](templates/mudan-chusha-keikokubun.txt) | https://ai.sanvia.co.jp/articles/unauthorized-parking-notice-ai |
| 騒音の注意文（全戸配布・掲示用） | [Word](templates/souon-chuibun.docx) ・ [PDF](templates/souon-chuibun.pdf) ・ [テキスト](templates/souon-chuibun.txt) ・ [記入例（PDF）](templates/souon-chuibun-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/noise-notice-template |
| 騒音の注意文（個別・特定のお部屋あて） | [Word](templates/souon-chuibun-kobetsu.docx) ・ [PDF](templates/souon-chuibun-kobetsu.pdf) ・ [テキスト](templates/souon-chuibun-kobetsu.txt) ・ [記入例（PDF）](templates/souon-chuibun-kobetsu-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/noise-notice-template |
| 放置自転車の張り紙（警告札） | [Word](templates/hochi-jitensha-harigami.docx) ・ [PDF](templates/hochi-jitensha-harigami.pdf) ・ [テキスト](templates/hochi-jitensha-harigami.txt) | https://ai.sanvia.co.jp/articles/abandoned-bicycle-notice-ai |
| 不法投棄の張り紙 | [Word](templates/fuho-toki-harigami.docx) ・ [PDF](templates/fuho-toki-harigami.pdf) ・ [テキスト](templates/fuho-toki-harigami.txt) | https://ai.sanvia.co.jp/articles/illegal-dumping-notice-ai |

### 管理組合

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 理事会の議事録 | [Word](templates/rijikai-gijiroku.docx) ・ [PDF](templates/rijikai-gijiroku.pdf) ・ [テキスト](templates/rijikai-gijiroku.txt) | https://ai.sanvia.co.jp/articles/condo-board-minutes-ai |

### 入居者・オーナーへの案内

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 契約更新のご案内（文例） | [Word](templates/keiyaku-koshin-goannai-bunrei.docx) ・ [テキスト](templates/keiyaku-koshin-goannai-bunrei.txt) | https://ai.sanvia.co.jp/articles/rental-renewal-notice-ai |
| 家賃滞納の督促状 | [Word](templates/yachin-tokusokujo.docx) ・ [PDF](templates/yachin-tokusokujo.pdf) ・ [テキスト](templates/yachin-tokusokujo.txt) | https://ai.sanvia.co.jp/articles/rent-arrears-reminder-ai |
| オーナーチェンジのお知らせ | [Word](templates/owner-change-oshirase.docx) ・ [PDF](templates/owner-change-oshirase.pdf) ・ [テキスト](templates/owner-change-oshirase.txt) | https://ai.sanvia.co.jp/articles/owner-change-notice-ai |
| 敷金精算書（原状回復費用の精算明細書） | [Excel](templates/shikikin-seisansho.xlsx) ・ [PDF](templates/shikikin-seisansho.pdf) ・ [テキスト](templates/shikikin-seisansho.txt) ・ [記入例（PDF）](templates/shikikin-seisansho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/deposit-settlement-ai |
| 賃貸の解約通知書（解約届） | [Word](templates/kaiyaku-tsuchisho.docx) ・ [PDF](templates/kaiyaku-tsuchisho.pdf) ・ [テキスト](templates/kaiyaku-tsuchisho.txt) ・ [記入例（PDF）](templates/kaiyaku-tsuchisho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/rental-cancellation-notice-template |
| 駐車場の解約通知書（月極） | [Word](templates/chushajo-kaiyaku-tsuchisho.docx) ・ [PDF](templates/chushajo-kaiyaku-tsuchisho.pdf) ・ [テキスト](templates/chushajo-kaiyaku-tsuchisho.txt) | https://ai.sanvia.co.jp/articles/rental-cancellation-notice-template |
| 定期借家の終了通知書 | [Word](templates/teishaku-shuryo-tsuchisho.docx) ・ [PDF](templates/teishaku-shuryo-tsuchisho.pdf) ・ [テキスト](templates/teishaku-shuryo-tsuchisho.txt) ・ [記入例（PDF）](templates/teishaku-shuryo-tsuchisho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/fixed-term-lease-end-notice |
| 鍵受領書（入居時） | [Word](templates/kagi-juryosho.docx) ・ [PDF](templates/kagi-juryosho.pdf) ・ [テキスト](templates/kagi-juryosho.txt) ・ [記入例（PDF）](templates/kagi-juryosho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/key-receipt-template |
| 鍵返却受領書（退去時） | [Word](templates/kagi-henkyaku-juryosho.docx) ・ [PDF](templates/kagi-henkyaku-juryosho.pdf) ・ [テキスト](templates/kagi-henkyaku-juryosho.txt) ・ [記入例（PDF）](templates/kagi-henkyaku-juryosho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/key-receipt-template |
| 駐車場賃貸借契約書（月極・簡易版） | [Word](templates/chushajo-keiyakusho-kani.docx) ・ [PDF](templates/chushajo-keiyakusho-kani.pdf) ・ [テキスト](templates/chushajo-keiyakusho-kani.txt) ・ [記入例（PDF）](templates/chushajo-keiyakusho-kani-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/parking-contract-template |
| 駐車場賃貸借契約書（月極・標準版） | [Word](templates/chushajo-keiyakusho.docx) ・ [PDF](templates/chushajo-keiyakusho.pdf) ・ [テキスト](templates/chushajo-keiyakusho.txt) | https://ai.sanvia.co.jp/articles/parking-contract-template |

### 営業・来店

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 注文住宅（住宅営業）の来場ヒアリングシート | [Excel](templates/jutaku-eigyo-hearing-sheet.xlsx) ・ [PDF](templates/jutaku-eigyo-hearing-sheet.pdf) ・ [テキスト](templates/jutaku-eigyo-hearing-sheet.txt) ・ [記入例（PDF）](templates/jutaku-eigyo-hearing-sheet-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/real-estate-hearing-sheet-ai |
| 購入相談のヒアリングシート | [Excel](templates/fudosan-konyu-hearing-sheet.xlsx) ・ [PDF](templates/fudosan-konyu-hearing-sheet.pdf) ・ [テキスト](templates/fudosan-konyu-hearing-sheet.txt) | https://ai.sanvia.co.jp/articles/real-estate-hearing-sheet-ai |
| 売却相談のヒアリングシート | [Excel](templates/fudosan-baikyaku-hearing-sheet.xlsx) ・ [PDF](templates/fudosan-baikyaku-hearing-sheet.pdf) ・ [テキスト](templates/fudosan-baikyaku-hearing-sheet.txt) | https://ai.sanvia.co.jp/articles/real-estate-hearing-sheet-ai |
| 賃貸の来店ヒアリングシート | [Excel](templates/fudosan-hearing-sheet.xlsx) ・ [PDF](templates/fudosan-hearing-sheet.pdf) ・ [テキスト](templates/fudosan-hearing-sheet.txt) | https://ai.sanvia.co.jp/articles/real-estate-hearing-sheet-ai |
| 入居申込書（賃貸住宅・個人用） | [Word](templates/nyukyo-moushikomisho.docx) ・ [PDF](templates/nyukyo-moushikomisho.pdf) ・ [テキスト](templates/nyukyo-moushikomisho.txt) ・ [記入例（PDF）](templates/nyukyo-moushikomisho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/rental-application-form-template |
| 入居申込書（賃貸住宅・法人用・社宅） | [Word](templates/nyukyo-moushikomisho-hojin.docx) ・ [PDF](templates/nyukyo-moushikomisho-hojin.pdf) ・ [テキスト](templates/nyukyo-moushikomisho-hojin.txt) | https://ai.sanvia.co.jp/articles/rental-application-form-template |

### 売買の申込み

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 買付証明書（購入申込書） | [Word](templates/kaitsuke-shomeisho.docx) ・ [Excel](templates/kaitsuke-shomeisho.xlsx) ・ [PDF](templates/kaitsuke-shomeisho.pdf) ・ [テキスト](templates/kaitsuke-shomeisho.txt) ・ [記入例（PDF）](templates/kaitsuke-shomeisho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/kaitsuke-shomeisho-ai |
| 売渡承諾書 | [Word](templates/uriwatashi-shodakusho.docx) ・ [PDF](templates/uriwatashi-shodakusho.pdf) ・ [テキスト](templates/uriwatashi-shodakusho.txt) ・ [記入例（PDF）](templates/uriwatashi-shodakusho-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/kaitsuke-shomeisho-ai |

### 売買・物件の紹介

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| マイソク（販売図面）中古マンション | [Word](templates/hanbai-zumen-mansion.docx) ・ [Excel](templates/hanbai-zumen-mansion.xlsx) ・ [PDF](templates/hanbai-zumen-mansion.pdf) ・ [テキスト](templates/hanbai-zumen-mansion.txt) ・ [記入例（PDF）](templates/hanbai-zumen-mansion-kinyurei.pdf) | https://ai.sanvia.co.jp/articles/maisoku-ai |
| マイソク（販売図面）中古戸建て | [Word](templates/hanbai-zumen-kodate.docx) ・ [Excel](templates/hanbai-zumen-kodate.xlsx) ・ [PDF](templates/hanbai-zumen-kodate.pdf) ・ [テキスト](templates/hanbai-zumen-kodate.txt) | https://ai.sanvia.co.jp/articles/maisoku-ai |

### そのほかの書式（サイトの書式の一覧には載せず、記事で配っているもの）

| 書式 | ファイル | 使い方と注意点の記事 |
|---|---|---|
| 生成AI利用規程（ひな形） | [Word](templates/ai-riyo-kitei.docx) ・ [PDF](templates/ai-riyo-kitei.pdf) ・ [テキスト](templates/ai-riyo-kitei.txt) | https://ai.sanvia.co.jp/articles/ai-usage-policy |
| 生成AI利用ルール（テンプレート） | [Word](templates/ai-riyo-rule.docx) ・ [PDF](templates/ai-riyo-rule.pdf) ・ [テキスト](templates/ai-riyo-rule.txt) | https://ai.sanvia.co.jp/articles/ai-usage-policy |

ファイルのない「文面だけ」の書式（ペットの注意文、たばこの注意文、お礼メール、年賀状の文例など）は、サイトの[書式の一覧](https://ai.sanvia.co.jp/templates)から記事を開いてコピーできます。

## 検証データ（data/）

Codex CLI（OpenAI）と Claude Code に、不動産の実務・仕事の文書・コーディングの作業を頼んだ記録です。
2026年10月19日から2026年12月23日までの83件、計1,792回の実行を一覧にしています（AIコーディングツール 31件・858回、仕事でのAI活用 10件・222回、不動産の実務 42件・712回）。

- **一覧**：[`data/ai-kensho-data.csv`](data/ai-kensho-data.csv)。列は、実施日・分野・題材・種類・実行回数・道具・モデル名・入力（架空かどうか）・補足・記事の URL・記事の題名・記録ファイル名・記録の全文の URL です。文字コードは UTF-8（BOM つき）で、Excel でそのまま開けます
- **記録の全文**：[`data/experiments/`](data/experiments/)。一覧の83件のうち82件です。依頼文、出力、所要時間、編集部の判定などが、実行1回ごとに入っています。出力は、誤りを含めて手を加えていません。各 JSON の先頭の `_publication` に、出典・ライセンス・対応する記事・伏せた箇所の数を書いています
- **公開していない記録**：`2026-11-22-orca-bot-cli.md`（編集部の運用の設定を含むため）

### 検証の方法

- Codex CLI（`codex exec`）と Claude Code（`claude -p`）を実際に動かし、同じ条件の依頼を繰り返して、編集部が出力を読んで判定しています
- 実行回数は、AI に1回依頼して答えが返るまでを1回と数えた数です
- 道具の版・モデル名・条件・数え方は、一覧と各記事に書いています。くわしくは https://ai.sanvia.co.jp/data の「検証の方法」と、[編集方針](https://ai.sanvia.co.jp/editorial-policy)をご覧ください
- 記録の中の作業フォルダのパス、一時フォルダの名前、セッションの ID は伏せています

## ライセンス

[CC BY 4.0（クリエイティブ・コモンズ 表示 4.0 国際）](https://creativecommons.org/licenses/by/4.0/deed.ja)です。全文は [LICENSE](LICENSE) にあります。
出典を示せば、営利・非営利を問わず、転載・加工・再配布ができます。連絡は要りません。

AI の出力が引用している法令・公的資料・ほかのウェブページの文は、このライセンスの対象外です（それぞれの出典の権利に従います）。

## 引用のしかた

出典として次のように書いてください。

```
AIみちしるべ（株式会社SANVIA）「AI検証データ集」 https://ai.sanvia.co.jp/data
AIみちしるべ（株式会社SANVIA）「無料の書式・テンプレート一覧」 https://ai.sanvia.co.jp/templates
```

- 加工したときは、加工したことも書いてください
- 個別の結果（たとえば「12回のうち10回」）を引用するときは、その結果を載せた記事の題名と URL を出典にしてください。条件と数え方が記事に書いてあります
- 文献管理の道具で使う形は [CITATION.cff](CITATION.cff) にあります

## 注意

- **書式は、法的な有効性を保証するものではありません。** 一般的な文例です。契約書の定め・管理規約・地域の決まりにあわせて直し、必要なら弁護士などの専門家に確かめてから使ってください
- **検証に使った会社・人・物件・住所・電話番号は、架空のものです**（一覧の「入力」の列が「架空」の記録）。実在の人や会社とは関係ありません
- AI の出力には誤りが含まれます。記録は、誤りを含めてそのまま載せています。出力の内容を、事実や法的な助言として使わないでください
- 結果は、その日・その版・その条件でのものです。道具やモデルが変わると、結果も変わります

## 更新と連絡

このリポジトリは、サイトの配信物から同期しています。書式や検証を足したときに更新します。
内容の誤りに気づいた方は、[Issue](https://github.com/ozko00/ai-michishirube-data/issues) でお知らせください。
