## CSV
### エクスポート
    mongoexport --db DB名 --csv --collection collection名 --out 出力ファイル名 --fields フィールド名

### インポート
    mongoimport -db DB名 --collection collection名 -- type csv --file import.csv --headerline

## Pythonでの利用方法

インストール

     python -m pip install pymongo

MongoDBへの命令を担当する．MongoClientをimportする．  

    from pymongo import MongoClient
第1引数にはアドレス，第2引数にはポート番号を設定する．
デフォルトでのポート番号は，27017.  
URLで指定することもできる．

    client = MongoClient('localhost', 27017)
    client = MongoClient('mongodb://localhost:27017/')

### データベース呼び出し
データベースの呼び出し，MongoDB内の”test"という名前のDデータベースを呼び出す．  
呼び出すときに指定したデータベースがなかった場合は，自動的に作成される．

    db = client.test
    db = client['test]

### コレクションの呼び出し
データベースの中にあるコレクションを呼び出す．  
コレクションがなかった場合は自動的に作成される

    collection = db.test_colleciton
    collection = db[test_collection]

### ドキュメント

MongoDBのデータはJSON形式で格納されている．  

    document = {field: value,
           field: value,}
### コレクションにドキュメントを入れる(insert)
idは自動で一意に振り分けられる．

    result = collection.insert_one(document)

複数のドキュメントを格納したい場合は，

    result = collection.insert_many(documents)

### ドキュメントの参照
findメソッドで参照する．

#### ドキュメントを1つ参照したい場合
find_oneメソッドを利用する．

    print(collection.find_one())

括弧内で参照したいドキュメントを指定する．  
何も指定しないとコレクション内の初めのドキュメンtを参照する．  
フィールド"test"が"Math"のドキュメントを参照したい場合

      collection.find_one({"test": Math"})

#### ドキュメントを複数参照したい場合
find()メソッドを利用する．

    for a in collection.find():
        print(a)
### CSVファイル読み込み
openでcsvファイルを読み込む．  
csv.DictReaderを使用して，ディクショナリへ読み込む．

    import csv

    datafile = open('csv名', 'r')
    fieldnames =('field1', 'field2')

    line = csv.DictReader(datafile, fieldnames = fieldnames, delimiter = ',')

    for data in line:
      collection.insert(data)

    datafile.close()

    for city in collection.find():
      print(city)


### CSVファイル出力
DictWriterを使用する．

    with open('export.csv', 'w', newline = '') as csvfile:
    fieldnames = ['_id','name', 'Prefectoral capital']
      writer = csv.DictWriter(csvfile, fieldnames = fieldnames)
