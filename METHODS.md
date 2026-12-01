# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 11 冊、537 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。逐冊依館方影像順序，逐幅先右後左，逐面由右至左；封面、白襯、版心、篇目、圖中文字、原刻圈點、雙行小字、後加墨註與朱印分層。讀本把可辨的實體內分層以空格呈現，假名及其他側註依字位與左右側保存在 JSON、TEI 和 TSV。

本機 NDLOCR 為 489／537 幅留下候選辨識紀錄，版面及定稿讀字逐幅回到原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 537 canvases were inspected against the source images with AI assistance. Local NDLOCR produced candidate records for 489 of the 537 frames. Frames follow the facsimile order. Printed stops, headings, double-line notes, diagram labels, block labels, later annotations and seals are kept as distinct features. Readable later Japanese annotations carry character-level position and side. Blank and show-through faces are recorded separately. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://catalog.princeton.edu/catalog/9939853053506421) · [館方 IIIF 分冊總目](https://figgy.princeton.edu/concern/scanned_resources/35efc441-fec2-46fc-b203-bfed2f86393a/manifest)
