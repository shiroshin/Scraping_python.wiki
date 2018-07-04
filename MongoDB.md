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
もしくは
，  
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

ORを利用する場合は,$or演算子を使う  
db.collection.find({field1: value1, $or:{field2: value2}} )


## 置換と$set
ひとつか複数のフィールドの値を変更する場合は，$set修飾子を利用するのが最適  

    db.collection.update({field1: value1}, {$set: {field2: value2}})

## 更新修飾子
### $inc
$incを使うことによってフィールドの値を増やしたり，負の値で減らすことができる．  

    db.collection.update({field1: value1}, {$inc: {field2: int}})
### $push
$push修飾子を使うことによってフィールドに値を追加することができる．

    db.collection.update({field1: value1},{$push:{field2: char}})

### Upsert
upsertはドキュメントが見つかった場合に更新を行い，なければ挿入を行う．  
updateの３番目の引数を'true'に設定することによって利用することができる

    db.collection.update({field1: value1}, {$inc: {field2: value2}}, true);

### 複数同時更新
4番目の引数をtrueにする．

    db.collection.update({}, {$set:{field1: value1}}, false, true);

## 検索
findをより詳しく説明する．
findで任意に設定できる第2引数は，取得したいフィールドのリストである．

    db.collection.find(null, {field1: value1});

デフォルトでは，_idフィールドは常に返却される．
第2引数を

    {name:1, _id: 0}
と指定すれば，除外することができる．

### sort
昇順でソートを行いたい場合は，フィールドと1を指定する．

    db.collection.find().sort({field1: 1})

降順でソートを行いたい場合は，フィールドと-1を指定する．

    db.collection.find().sort({field1: -1})

### ページング
ページングの結果は，limitメソッドやskipメソッドを利用して遂行できる．

    db.collection.find().sort({field1: value1}).limit(2).skip(1)  

### カウント
collectionに対してcountを呼び出すことができる．
条件にあったフィールドをカウントする．

    db.collection.count({vampires: {$gt: 50}})

    db.collection.find({vampires:{$gt: 50}}).count()

## データモデリング
joinはない．

### 配列と埋め込みドキュメント
MongoDBは，ドキュメントがファーストクラスオブジェクトとしての配列をサポートしている．多対１，多対多の関係を表現する際に役立つ．  
ドキュメントはスカラ値であっても配列であっても構わない．findクエリーはどちらであっても動作する．

    db.collection.insert({_id: ObjectId(""), name:'',
                        manager: [ObjectId(""),
                        ObjectId("")]})

MongoDBは，埋め込みドキュメントをサポートしている．  
埋め込みドキュメントは，クエリーにドット表記を使用できる．


## どんなときにMongoDBを利用するか
MongoDBに向いてること，向いていないこと
### スキーマレス
従来のデータベーステーブルに比べてはるかに柔軟性をもたらす．  
スキーマレスの利点，セットアップの省略とオブジェクト指向プログラミングとの摩擦の低減．
### 書き込み
MongoDBが適合する専門的な役割はロギングである．  
書き込みを速くするための特徴
- 送信した書き込み命令は実際に書き込みを待たずに復帰すること．
- ジャーナリング機能　データの耐久せに関する振る舞いを制御できる機能
