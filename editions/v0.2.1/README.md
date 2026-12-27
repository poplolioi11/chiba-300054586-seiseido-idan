# 《生生堂醫譚》（中神琴溪口授，寬政八年刊，千葉大學附屬圖書館亥鼻分館，國書 300054586） / Seiseidō itan — Nakagami Kinkei on Medical Training and Case Histories in Edo Japan (1796)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25649679)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《生生堂醫譚》是日本醫家中神琴溪口授、門人伊藤逑記述的醫學問答與醫案，京都刊本署寬政八年（1796）。琴溪藉京都街巷中的病例，談學醫者如何讀《傷寒論》、觀察病情並衡量書本所言。〈讀書〉、〈診脉〉與〈鈹鍼〉等篇可供對讀師徒問答與病例敘述，研究江戶時代的醫學教育和醫家讀書方式。

一冊 65 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Seiseidō itan records the medical teaching of Nakagami Kinkei as written down by his pupil Itō Kyū. This Kyoto edition dates to 1796. Kinkei draws on cases from Kyoto neighbourhoods to discuss how students should read the Shanghan lun and weigh written authority against observation. Sections on reading, pulse diagnosis and acupuncture place case histories alongside exchanges between teacher and pupil, documenting medical education in Edo Japan.

All 65 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300054586-seiseido-idan/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054586) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054586/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054586-seiseido-idan)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 65 幅。003 左面起「生々堂醫譚序」，006 左面有序年，007 右面為序末，左面載內題、口授與記述者，接「總論」。016 僅右面有轉錄欄，017 僅左面有轉錄欄。018 左面見「讀書」，021 左末見「診脉」，023 右面見「鈹鍼」。063 左面刊記署寬政八年（1796）五月。064 的墨筆、印痕及透字記在[逐幅註](frames.tsv)。

The index covers all 65 frames. The preface begins on the left in 003. Its date appears in 006, and its closing line is on the right in 007. The main title, credits and opening section are on the left in 007. Transcribed columns occur only on the right in 016 and only on the left in 017. The sections on reading, pulse diagnosis and acupuncture begin in 018, 021 and 023. The imprint on the left in 063 dates the edition to 1796. The frame notes describe marks on the reverse in 064.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字，以｜隔左右小行。閱讀本只收有轉錄欄的影幅，略去純假名旁訓，保留正文假名、重文、合文與原有句讀。 逐欄本共 1131 欄。閱讀本收 003–063，共 61 幅、1131 欄。先右面再左面，各面自右至左。PDF 每行對應一欄，頁邊列原欄號，頁首連至原圖。保留的小字置圓括號。崩字連筆處和細小旁訓易混，請對照原圖。

Read the right side before the left and each side from right to left. The reading edition includes all 61 frames with transcribed columns. Each PDF line identifies its source column. The header links to the source image. Kana in the main text, iteration marks, ligatures and punctuation are retained. Only kana pronunciation glosses are omitted. Other small text appears in parentheses. The column edition preserves small text in 〔 〕 and separates subcolumns with ｜. The symbols 〖 〗 indicate tentative readings and □ an unread character. Cursive joins and small glosses require particular care when comparing the text with the images.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 785 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 80 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 80 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054586-seiseido-idan/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。分欄本保留漢文序、正文片假名、旁訓、返點與原圈。幅註另記書眉、印記及透背。閱讀本保留正文假名與原句讀，不補現代標點。行草、小訓和部分合字仍有疑讀。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text preserves the preface in Literary Chinese, main-text katakana, glosses, reading marks and punctuation. Frame notes distinguish marginal text, seals and show-through. The reading edition keeps main-text kana and original punctuation without adding modern stops. Cursive forms, small glosses and ligatures remain uncertain in places.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-10185，30446。國書資料庫題「生々堂医譚」，第 003 幅序題「生々堂醫譚序」，第 007 幅內題「生生堂医譚」。序署寬政乙卯，第 063 幅刊記署寛政八丙辰五月。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10185, 30446. Source DOI 10.20730/300054586. NIJL catalogues the work as 生々堂医譚. The title forms in the preface (frame 003) and at the start of the main text (007) differ. The preface dates to 1795 and the imprint on frame 063 to 1796. No library scans are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《生生堂醫譚》（中神琴溪口授，寬政八年刊，千葉大學附屬圖書館亥鼻分館，國書 300054586） / Seiseidō itan — Nakagami Kinkei on Medical Training and Case Histories in Edo Japan (1796)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054586-seiseido-idan/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054586-seiseido-idan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
