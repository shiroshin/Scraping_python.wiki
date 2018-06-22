mongoDBのあれこれ  
[mongoDB Documentation](https://api.mongodb.com/python/current/index.html)  
MongoDBの薄い本
# mongoDB

## 基礎
#### データベース
0個以上のコレクションを持つことができる．  
#### コレクション
従来のテーブルとほぼ共通している．0個以上のドキュメントを作成できる．  
#### ドキュメント
行と思ってもらっても構わない  
ドキュメントは1ドキュメントは1つ以上のフィールドを作成できる

#### フィールド
列に似ている？

#### その他
インデックス機能 RDBMS  
カーソル

## mongoClient
mognodへのアクセスを確立するための関数  
プログラムを実行するcmdとは別のcmdでmogodを実行しておくこと
### データベース作成
#### Making a Connection with MongoClient
client = pymongo.MongoClient('localhost','27017')  
もしくは，  
clinet = pymongo.mongoClient('mongodb://localhost:27017/')  
mongodbへのアクセスが確立される  

#### Getting a Database  
db = client.databese_name  
もしくは，  
db = client['databese_name']  
databese_nameという名前のデータベースが作られる
#### Getting a collection
co = db.collection_name  
もしくは，  
db = client['collection_name']  
collection_nameという名前のコレクションが作成される
## Inserting a Document
db.collection.insert({name:'aoi', gender:'f' })
## find
#### セレクター  
fieldというフィールドがvalueと等しいドキュメントを検索する  
db.collection.find({field: value})  
## 置換と$set
ひとつか複数のフィールドの値を変更する場合は，$set修飾子を利用するのが最適
