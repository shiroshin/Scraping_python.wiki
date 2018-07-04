## CSV
### エクスポート
    mongoexport --db DB名 --csv --collection port --out 出力ファイル名 --fields フィールド名

### インポート
    mongoimport -db DB名 --collection collection名 -- type csv --file import.csv --headerline
