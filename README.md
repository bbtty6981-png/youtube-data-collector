# YouTube Data Collector

## 概要
YouTube Data API を利用してチャンネルの統計情報を取得し、
SQLite に日次で蓄積した上で、指定条件により CSV として出力する
軽量なデータ収集・運用システムです。

副業案件や小規模運用を想定し、シンプルな構成で実装しています。

---

## システム構成
- Python
- YouTube Data API
- SQLite
- AWS EC2
- systemd

---

## 処理フロー
1. 外部 API（YouTube Data API）からチャンネル統計情報を取得
2. 取得したデータを SQLite データベースに日次で保存
3. 指定期間のデータを CSV ファイルとして出力

---

## 実行方法

DB初期化（初回のみ）
python init_db.py

データ取得・保存
python main.py

CSV出力
python export_csv.py

---

## CSV出力例
date,channel_id,subscriber_count,view_count,video_count  
2026-02-05,TEST_CHANNEL,100,1000,10  
2026-02-05,PYTHON_TEST,200,5000,20  

---

## 使用技術
- Python 3.x
- SQLite
- YouTube Data API
- AWS EC2（systemd による常駐実行）

