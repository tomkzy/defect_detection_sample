# 画像上の不良検出プログラムサンプル
画像内の異常を検出、良否判定、結果集計、グラフ可視化といった一連の機能を持ったサンプルプログラム。(自己学習用)

## プロジェクト構成

defect_detection_sample/
├── README.md 
├── data/              ← 画像 (MVTecのデータセット活用)
├── src/
│   ├── preprocess.py  ← 前処理、部品
│   ├── detect.py      ← メインの検出ロジック
│   └── evaluate.py    ← 検出結果の集計・可視化
├── notebooks/         ← 試行錯誤用
└── requirements.txt