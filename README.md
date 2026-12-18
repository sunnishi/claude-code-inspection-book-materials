# 『Claude Codeでつくる 製造業の画像検査システム』実行教材

著者：西城戸 亮  
副題：Python・OpenCVによる実装から、検証・現場導入・運用まで

## ダウンロード

**[v1.2.0 の教材ZIPをダウンロード](https://github.com/sunnishi/claude-code-inspection-book-materials/releases/download/v1.2.0/claude_code_inspection_code.zip)**　／　[SHA-256](https://github.com/sunnishi/claude-code-inspection-book-materials/releases/download/v1.2.0/SHA256SUMS.txt)

ZIPを新しい場所に展開し、`code/start.html` をブラウザーで開きます。まず「右へ16画素」と「欠品と四角い汚れ」の判定を予想してみてください。合成画像14枚で、個数と位置の検査を比べられます。画面での演習にPythonやAIの契約は不要です。

プログラムを動かす方は `code/README.md` から始めてください。Releases では **claude_code_inspection_code.zip** を選びます。自動表示の Source code には教材は入っていません。

**旧版をお持ちの方へ**　v1.2.0 の `labs/compare_prompts.py` は、保存済みの30件を手元で集計します。AIは起動しません。旧手順の再現には [v1.1.1](https://github.com/sunnishi/claude-code-inspection-book-materials/releases/tag/v1.1.1) または [v1.1.0](https://github.com/sunnishi/claude-code-inspection-book-materials/releases/tag/v1.1.0) をお使いください。旧版の比較スクリプトはClaude Codeの利用枠や料金を使います。

## 内容と確認範囲

個数検査、位置検査、結果の照合、撮像条件の比較、試験と記入用の帳票を収録しました。macOS、Python 3.12.15、opencv-python 5.0.0.93、NumPy 2.2.6で、基本22項目、追加26項目、位置検査65項目などを確認しました。第21章で意図的に加えた変更39件のうち、基本試験では15件、追加試験を含めると39件を検出しました。

7条件の期待結果は OK 1、NG 2、REVIEW 3、ERROR 1です。`07_corrupt.png` は意図的に壊した教材ファイルです。この画像を含む一括検査の終了コード2は想定どおりです。Windows、実カメラ、PLC、長時間運転、実工場の検査精度は未検証です。教材は設備へ接続しないオフライン学習用です。

## 書籍（Amazon）

この教材の本：[『Claude Codeでつくる 製造業の画像検査システム』](https://www.amazon.co.jp/dp/B0HKSG1LWF)（Kindle版・ペーパーバック、Kindle Unlimited対象）

著者の他の本（製造業の技術書）：

- [『現場で使える製造業の画像検査自動化 全面改訂版』](https://www.amazon.co.jp/dp/B0HJYJNHS6)：Python／OpenCVで、照明・判定・検証まで
- [『製造業のためのラズパイ画像処理入門』](https://www.amazon.co.jp/dp/B0DK5QL4WJ)：カメラ接続からOK／NG判定、記録・運用まで
- [『ラダー図で学ぶ PLCプログラミング入門』](https://www.amazon.co.jp/dp/B0HRRJFGCT)：ラダーの基本から搬送・位置決め・PID・通信まで
- [『Pythonで始める 製造DXの実践』](https://www.amazon.co.jp/dp/B0HL5RK5H9)：現場データの収集・見える化から異常検知まで

## 利用について

コードと帳票は本書の学習・社内検討・改変に利用できます。依存するライブラリの権利と条件は各権利者に帰属します。本書はAnthropic、OpenCV、Amazon等の公式出版物ではありません。書籍本文と表紙はこの配布には含まれません。
