# boat-race-data

ボートレースの公開データ（成績・オッズ・展示など）を集めて GitHub Releases に置くリポジトリです。
予想のしくみはここには入っていません。

## 集めているもの

| ワークフロー | 中身 | 置き場所 (Release) |
|---|---|---|
| odds-live | 締切の 30・20・10・5・3・1 分前のオッズ（全券種）を毎日 | `odds-live` |
| fetch | 公式の成績・番組表ファイルから SQLite の DB を作る（手動） | `db-YYYYMMDD-HHMM` |
| odds-history | 過去レースの確定オッズ（全券種） | `odds-history` |
| boatcast-history | BOATCAST のオリジナル展示・確定票数 | `boatcast-history` |
| beforeinfo-history | 過去の直前情報 | `bi-history` |
| more-data | ファン手帳・潮位・水面気象 | `more-data` |
| check | DB の読み取り確認（手動） | `check-*` |

odds-live は毎回の終わりに次の回を自分で起こしてつなぎます（予定実行は遅れたり飛ばされたりするため。予定実行は鎖が切れたときの予備）。

過去分の取り直しは `collect` ブランチで `analysis/**/*_run.json`（more-data は `more_run.txt`）を変えて push するか、Actions の画面から手動で動かします。

## 使い方

```
pip install pandas lhafile
python fetch.py --help
python build_db.py --help
```

データの取得はどれも相手のサイトに負担をかけないよう、間隔をあけて少しずつ取っています。
