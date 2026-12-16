# jfk-assassination-rag

米国国立公文書館が2025年に公開した[ケネディ暗殺の関連文書](https://www.archives.gov/research/jfk/release-2025)を OCR で読み取り、質問できるようにした RAG の試作です。

作った過程と結果は、Qiita の記事「[【生成AI】RAGを使ってケネディ暗殺の真相に迫ってみた](https://qiita.com/Haradasn/items/808735e8e7e323c1cd69)」に書いています。

> 2025年3月の検証用コードで、今は更新していません。回答には推測が混ざるように指示しているため、事実の確認には使えません。

## 流れ

1. `download_pdf.py`: 公開ページから PDF を集める
2. `ocr_with_openai_create_batch_json.py`、`batch_split.py`: OCR の依頼を Batch API 用のファイルにまとめ、分割する
3. `batch_run_multiple.py`、`download_all_batches.py`: 依頼を実行し、結果を受け取る
4. `batch_result_to_chroma.py`: 読み取った文章を分割し、ベクトル DB（Chroma）に入れる
5. `app.py`: 質問画面（Streamlit）

`ocr_with_tesseract.py` は、ローカルの OCR（Tesseract）と比べるために試したものです。`cost_aggregate.py` は費用の集計に使いました。

## 技術

Python / OpenAI API（Batch API）/ LangChain / Chroma / Streamlit

動かすには `.env` に `OPENAI_API_KEY` が必要です。文書の量が多いため、OCR には相応の利用料がかかります。
