# AtCoder Study Assistant

競技プログラミングの学習を支援するWebアプリケーションです。

## 開発背景
AtCoderの学習において、自分の実力に合った問題選びや、AIを利用して解いた問題と自力で解いた問題の区別が難しいと感じたため、制作しました。

## 主な機能
- 学習状況に応じた問題推薦
- 提出履歴・正答率・難易度の分析
- 解答時間の計測
- 自力で解いたかどうかの5段階評価
- AIへの質問回数の記録
- 苦手問題の復習管理
- Python・C++の言語別分析
- AIによるコード添削（APIキー使用時）

## 使用技術
- Python
- Streamlit
- pandas
- SQLite
- AtCoder Problems API
- OpenAI API（任意）

## 開発方法
生成AIの支援を受けながら、機能の企画、動作確認、エラー修正に取り組みました。現在はコードの理解を深め、自力で機能を実装できるよう学習しています。

## 今後の改善予定
- 問題推薦の精度向上
- UIの改善
- コードの整理・リファクタリング
- テストの追加
- ## 起動方法

```bash
pip install -r requirements.txt
streamlit run atcoder_app.py
```

起動後、AtCoder IDを入力してください。
基本機能はOpenAI APIキーなしで利用できます。
