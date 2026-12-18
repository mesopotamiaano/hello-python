

# hello-python

今日できたこと
GitHubアカウントを作成
Hello_pythonファイルを持ってきた
起動した
pandas 行列、.mean()をした

3/2
pandas　DataFrame作成 条件抽出(ブールインデックス)　列ベクトル演算　割合計算.mean()　.locによる条件代入を学んだ

3/3
pandas CSV作成, read_csv読み込み ,groupby分解,　計算.mean,max,min,count .agg一括集計, 辞書集計, 条件抽出

3/4
pandas ブール配列の理解, &/|の基礎結合,  丸括弧が必要な理由, 条件抽出+並び替えの合成, 処理の順番を構造で考える力

3/5
pandasの欠損地(NaN)の理解, .isna().dropna().fillna()の使い方, fillna()は新しいSeriesを返すため、代入が必要, 列計算で新しい列を作成

3/6
pandas基礎　平均を出す、　条件抽出,　並び替え、　新しい列を作る、　分析に使う

3/7
groupby, agg複数集計
3/9)
value_counts, crosstab二つ項目の関係を見る, 条件抽出, 
3/10
SCVファイル作成df.to_csv("sales_data.csv", index=False)保存, CSVファイル読み込みpd.read_csv, データ確認df.head()
3/11
.mean(), .max(), .min(). sort_values(), 条件抽出df[条件], groupby()グループ集計
3/14
pandas value_counts, crosstab, print(),if,else,for,～:はブロック開始
3/16
python関数, def/引数/return, 辞書, キーと値,データ取得,データ追加
3/17
list,dict  forで一つずつ取り出す, ifで条件分岐, p["キー"]で値を取り出す, count = 0数える準備, count += 1条件に合うものをカウント, データ処理の流れ　データ取り出す条件集計。
3/18
listの作成[], appendでデータ追加, count,total,result
3/19
Pythonの関数の理解と実装、データ処理を関数としてまとめる練習、合計平均のロジック、returnの動きと重要性、インテスドの理解
MISS=returnをfor文の前に書いてしまい、一件しか処理されなかった。
3/20
ファイル操作（読み込み、書き込み) データ処理（分割、数値変換、条件抽出）　例外処理（try\except） continueによるスキップ変換。
学び　ファイルは作成＞読み込み＞処理＞保存　　
3/21
関数化、ファイル操作、例外処理、continueによるスキップ処理、条件変更、出力形式の変更、カウント処理
3/22
前回の復習込めてcount人数, total合計 平均点をだした 
3/23
ファイル操作（読み込みreadlines）,データ分割（split),例外処理（try/except),条件分岐,リストにデータを保存（append）sum/len
3/24
def is_pass true,False判定

3/25 関数 def calc_average(scores):   return sum(scores) / len(scores) 平均を計算する処理

3/27~31 関数、ファイル操作、例外処理、データ構造、データ処理　parse_lineでコード整理、役割分担

４月まとめ
python
for文の反復処理　if/elif/else  変数の更新処理　　count += 1個数を数える　total += scoreで合計を出す　avg = total/ countで合計を計算　条件に合うデータだけを抽出して処理する練習　
SQL
SELECT FROM WHERE ORDER BY  COUNT AVG MAX サブクエリ
Python ＊ SQLの連携
sqlite3を使って: テーブル作成、データ追加　fetchall()で取得　Pythonでループ処理　SQLで取得したデータをPythonで集計

５月～２０日ごろ
復習SELECT,FROM,WHERE,ORDER BY,COUNT, AVG, サブクエリ,pythonのsqlite3との連携, fetchall()
Pythonでデータを扱う基礎をした。特に、SQLで扱っていたようなデータを、Pythonのlist,dict で処理する練習を行った。

5/21
pythonの関数defを学習した。　get_grade関数を作った。
点数に応じてA/B/Cを返す処理を書いた。
studentsのデータに対して関数を使ってgradeを付けた。resultsリストに新しい辞書データを追加した。

5/22
前回作ったget_grade(score)関数を復習した。新しくcreate_result(student)関数を作った。一人分の辞書データを受け取って新しい辞書データに変換した。for文で全員分にcreate_result()を使いresults リストを作った。関数同士のつながりを確認した。

5/25〜27
Pythonの関数化をさらに進めた。  
前回までに作った `get_grade()` と `create_result()` を使い、今回は「全員分を処理する関数」と「条件に合う人だけ処理する関数」を作った。create_passed_results()
for in if >= 80点以上だけを処理。

5/28
2026/5/28 学習
前回までに作った関数を復習した
新しく is_passed(student)関数を作った
80点以上かどうかを True / False で返す処理を書いた
create_passed_results(students)の中で is_passed(student)を使った
条件に合う人だけをresultsに追加する流れを確認した

使ったデータ
 python
students = [
    {"name": "tanaka", "score": 80},
    {"name": "sato", "score": 60},
    {"name": "suzuki", "score": 80｝］

2026/6/2 学習ログ
今日やったこと
* 5分問題で get_grade() / create_result() の復習をした
* student["score"] の値を関数に渡す流れを確認した
* get_average(students) 関数を使って平均点を出す処理を学習した
* is_above_average(student, average) 関数で、平均以上かどうかを判定する処理を学習した
* create_above_average_results(students) で、平均以上の人だけを結果リストに入れる処理を学習した
* カンマ抜けによる SyntaxError を確認した
* 「内容は理解できるが、自力実装はまだ難しい」という現在地を確認した

2026/6/3〜6/4 学習ログ 学習テーマ
Pythonの `list` / `dict` / `for` / `if` / `append()` を使って、学生データを分析する練習を行った。  
特に、平均点・平均以上の判定・最高得点者・最低得点者を扱った。
  平均点を出す関数
使用したデータ
python
students = [
    {"name": "tanaka", "score": 80},
    {"name": "sato", "score": 60},
    {"name": "suzuki", "score": 90},
    {"name": "yamada", "score": 70}
]

2026/6/7 
今日やったこと
* 最高得点者を探す処理を復習した
* 最高得点者を辞書として保存する処理を確認した
* その処理を get_top_student(students) という関数にした
* return で最高得点者の辞書を返す流れを学習した
* インデントエラーを確認し、Pythonでは字下げが重要であることを再確認した

2026/6/8 
* 前回の get_top_student(students) の復習をした
* その逆パターンとして get_bottom_student(students) を作った
* 最低得点者を辞書として返す関数を実装した
* bottom_student = {} と bottom_score = 999 の役割を確認した
* return bottom_student で、最低得点者の辞書を返す流れを学習した
* インデントの位置にも注意した

2026/6/9 
* get_top_student(students) と get_bottom_student(students) の復習をした
* 最高得点者と最低得点者を、1つの関数でまとめて返す練習をした
* get_score_summary(students) を作った
* top / bottom / average を1つの辞書にまとめて返した
* average = total / count は、for 文が終わったあと、return の前に書くのが自然だと確認した

2026/6/10 
* get_average(students) の復習をした
* 昨日作った get_score_summary(students) を整理した
* 平均を出す処理を get_average() という別関数に分けた
* get_score_summary() の中で get_average(students) を呼び出す形にした
* 「全部1つの関数に書く場合」と「小さい関数に分ける場合」の違いを確認した

2026/6/11 
* get_top_student(students) の復習をした
* get_bottom_student(students) の復習をした
* get_average(students) の復習をした
* 3つの小さい関数を組み合わせて get_score_summary(students) を作った
* 最高得点者・最低得点者・平均点を1つの辞書にまとめて返した
* 現在の理解度として、「見れば理解できるが、まだ完全に1人で設計して書く段階ではない」と確認した
* 次回からSQLに戻る方針を確認した

2026/6/13 
Pythonはいったん区切り、SQLの復習に戻った。
今日は主に AND / OR / NOT / LIKE / LIMIT / IS NULL を学習した。

2026/6/14 
SQLの復習として、COUNT / AVG / GROUP BY / WHERE を学習した。
前回までの条件検索に加えて、今日は「人数を数える」「平均を出す」「グループごとに集計する」練習を行った。
name     score    grade
tanaka   90       A
sato     60       C
suzuki   80       B
yamada   70       C
 理解したこと
COUNT(*) は件数を数える
AVG(score) は平均を出す
GROUP BY はグループごとにまとめる
WHERE を使うと、条件に合うデータだけを対象にできる
 次回やること
HAVING を学習する。
WHERE は集計前の条件、HAVING は集計後の条件という違いを確認する。


2026/6/15 
SQLの集計処理を中心に、GROUP BY / HAVING / COUNT / AVG / AS を復習した。
今日は成果物作成ではなく、SQLの学習セット数を増やす練習を行った。
今日の到達
* HAVING COUNT(*) >= 2 を使えた
* HAVING AVG(score) >= 75 を使えた
* GROUP BY と AVG を組み合わせられた
* COUNT と AVG を同時に出せた
* AS count / AS avg_score の意味を理解した
* WHERE と HAVING の違いを確認できた
次回
IS NOT NULL
JOINの入口
または、SQL復習問題


2026/6/16 学習ログ
今日やったこと
SQLを中心に6セット学習した。
* IS NULL / IS NOT NULL を使って、値が空のデータ・値が入っているデータを抽出した
* Pythonの None がSQLでは NULL として扱われることを確認した
* ORDER BY / ASC / DESC / LIMIT を復習した
* 数字の並び替えと名前の並び替えの違いを確認した
* GROUP BY grade でgradeごとの人数を数えた
* JOIN を使って、students テーブルと scores テーブルをつなげた
* AS を使って、テーブル名や列名を短く・分かりやすくした
* WHERE / ORDER BY / LIMIT をJOINと組み合わせて使った
理解したこと
* IS NULL は値が入っていないデータを探す
* IS NOT NULL は値が入っているデータを探す
* Pythonの None はSQLでは NULL になる
* ORDER BY score ASC は点数が低い順
* ORDER BY score DESC は点数が高い順
* ORDER BY name ASC は名前のアルファベット順
* ORDER BY name DESC は名前の逆順
* LIMIT 2 は結果を上から2件だけ表示する
* GROUP BY grade はgradeごとにまとめる
* JOIN は別々のテーブルをつなげる
* ON students.id = scores.student_id は、同じID同士をつなげる条件
* students AS s は students を s と省略する
* scores AS sc は scores を sc と省略する
* s.name は students.name のこと
* sc.score は scores.score のこと
次回やること
次回は、今日やったJOINをもう少し復習する。
* JOIN の基本形をもう一度書く
* ON の意味を確認する
* WHERE とJOINを組み合わせる
* ORDER BY / LIMIT とJOINを組み合わせる
* 余裕があれば、ミニ成果物に向けてSQLの検索・一覧表示に入る

2026/6/17 学習ログ
今日やったこと
SQLで JOIN を中心に復習した。
* students テーブルと scores テーブルを作成した
* JOIN を使って、学生名と点数をつなげて表示した
* WHERE sc.score >= 80 で80点以上の人だけを抽出した
* LIKE '%a%' を使って、名前に a を含む人を検索した
* ORDER BY sc.score DESC で点数が高い順に並べた
* LIMIT 2 を使って上位2人だけ表示した
* COUNT(*) で人数を数えた
* AVG(sc.score) で平均点を出した
* SELECT s.name, sc.score、COUNT(*)、AVG(sc.score) の使い分けを練習した
理解したこと
* JOIN は別々のテーブルをつなげるために使う
* ON s.id = sc.student_id は、students 側の id と scores 側の student_id が同じ行同士をつなげる条件
* s.name は students テーブルの名前
* sc.score は scores テーブルの点数
* WHERE を使うと、条件に合うデータだけを取り出せる
* LIKE '%a%' は、名前に a を含む人を探す
* ORDER BY sc.score DESC は、点数が高い順に並べる
* LIMIT 2 は、結果を上から2件だけ表示する
* SELECT s.name, sc.score は、1人1人の名前と点数を一覧表示する
* SELECT COUNT(*) は、人数・件数を数える
* SELECT AVG(sc.score) は、平均点を出す
次回やること
次回は、今日の内容を使ってミニ成果物に近い形に進む。
* 学生一覧を表示するSQL
* 名前検索するSQL
* 80点以上の人を表示するSQL
* 点数ランキングを表示するSQL
* 人数・平均点をまとめて出すSQL
余裕があれば、SQLの結果をPythonの変数に入れて、ミニ成果物の形に近づける。

2026/6/18 学習ログ
今日やったこと
SQLで取得した結果を、Python側で扱う練習をした。
* JOIN を使って students テーブルと scores テーブルをつなげた
* WHERE sc.score >= 80 で80点以上の人を抽出した
* ORDER BY sc.score DESC で点数が高い順に並べた
* SQLの実行結果を cursor.fetchall() で取得した
* SQLの結果を students_list や high_score_students などのPython変数に入れた
* SQLの結果を rows に入れ、for文で1行ずつ取り出した
* タプルのデータを辞書に変換した
* 辞書をリストに追加して、APIの返り値に近い形を作った
理解したこと
* cursor.fetchall() は、SQLの実行結果をまとめて取得する
* print(cursor.fetchall()) は結果を表示するだけ
* students_list = cursor.fetchall() のように変数に入れると、あとからPythonで使える
* rows はSQLの結果全体を入れるPythonの変数
* row は rows の中から1行ずつ取り出すための仮の変数名
* row[0] は1行の中の1個目のデータで、今回は名前
* row[1] は1行の中の2個目のデータで、今回は点数
* students_data = [] は、変換した辞書を入れていくための空リスト
* students_data.append(student) は、名前と点数を入れた辞書をリストに追加する
* result = {"students": students_data} は、生徒データをまとめた辞書を作っている
次回やること
次回は、今日の内容をもう一度復習する。
* rows = cursor.fetchall() の意味を確認する
* for row in rows: の使い方を復習する
* row[0] と row[1] の意味を確認する
* SQL結果を辞書リストに変換する練習をもう一度行う
* 余裕があれば、ミニ成果物として「学生一覧データ」をPythonで返す形に近づける

2026/6/19 学習ログ
今日やったこと
SQLで取得した結果を、Pythonで辞書リストに変換する練習をした。
* students テーブルと scores テーブルをJOINした
* cursor.fetchall() でSQLの結果を rows に入れた
* rows の中身を for row in rows: で1行ずつ取り出した
* row[0] と row[1] を使って、名前と点数を取り出した
* 名前と点数を辞書に変換した
* 辞書を students_data に追加した
* result = {"students": students_data} の形で、APIっぽい返り値を作った
* 80点以上の人だけを抽出して、high_score_students に辞書リストとしてまとめた
理解したこと
* rows はSQLから取ってきた結果で、タプルのリストになっている
* row は rows の中から1行ずつ取り出したもの
* row[0] は名前
* row[1] は点数
* students_data = [] は、辞書を入れるための空リスト
* student = {"name": row[0], "score": row[1]} で、1人分のデータを辞書にできる
* students_data.append(student) は、作った辞書をリストに追加している
* students_data[0] は、リストの中の1人目の辞書を取り出す
* first_student["name"] は、1人目の辞書から名前を取り出す
* first_student["score"] は、1人目の辞書から点数を取り出す
* result = {"students": students_data} は、学生データをまとめた辞書を作っている
次回やること
次回は、今日の変換処理をもう一度復習する。
* rows = cursor.fetchall() の意味を確認する
* for row in rows: の流れを復習する
* row[0] / row[1] の使い方を復習する
* students_data.append(student) の意味を確認する
* 余裕があれば、SQL結果を辞書リストにする処理を関数化する

2026/6/20 学習ログ
今日やったこと
SQLで取得した結果を、Pythonで辞書リストに変換する練習を続けた。
* rows / row / row[0] / row[1] の意味を復習した
* タプルとは何かを確認した
* SQLの結果を cursor.fetchall() で取得した
* rows に入ったタプルのリストを、辞書のリストに変換した
* students_data に名前と点数の辞書を追加した
* result = {"students": students_data} の形でデータをまとめた
* 辞書リスト変換の処理を convert_rows_to_students(rows) という関数にした
* 関数を使って、全員一覧と80点以上の一覧を作った
* AVG(sc.score) を使って平均点を出した
* fetchall() と fetchone() の違いを確認した
理解したこと
* rows は、SQLから取ってきたタプルのリスト
* row は、rows の中の1行分のタプル
* row[0] は名前
* row[1] は点数
* タプルは、複数の値をひとまとめにしたもの
* SQLの結果は、最初は ('tanaka', 90) のようなタプルで返ってくる
* それを {"name": "tanaka", "score": 90} のような辞書に変換すると、PythonやAPIで使いやすくなる
* students_data.append(student) は、1人分の辞書をリストに追加している
* 関数にすると、毎回for文を書かなくてよくなる
* fetchall() は複数行をまとめて取る
* fetchone() は1行だけ取る
* 平均点のように結果が1つだけの場合は、fetchone() を使って取り出せる
次回やること
次回は、平均点の取り出しを復習する。
* fetchall() と fetchone() の違い
* average_row = cursor.fetchone() の意味
* average_score = average_row[0] の意味
* all_students / high_score_students / average_score を1つの result にまとめる練習
* 余裕があれば、これらを関数化してミニ成果物に近づける

2026/6/22 学習ログ
今日やったこと
前回の続きとして、fetchall() と fetchone() の違いを復習し、全員一覧・80点以上一覧・平均点を1つの result にまとめる練習をした。
* fetchall() と fetchone() の違いを確認した
* average_row = cursor.fetchone() の意味を確認した
* average_score = average_row[0] で平均点を取り出した
* convert_rows_to_students(rows) を使って、SQL結果を辞書リストに変換した
* 全員の一覧を all_students に入れた
* 80点以上の一覧を high_score_students に入れた
* 平均点を average_score に入れた
* 最後に students / high_score_students / average_score を1つの result にまとめた

2026/6/25 学習ログ
今日やったこと
前回までに作った all_students、high_score_students、average_score を復習し、それらを1つの result にまとめる処理を確認した。
さらに、処理全体を get_score_summary() という関数にまとめる練習をした。
* convert_rows_to_students(rows) を使って、SQLの結果を辞書リストに変換した
* 全員一覧を all_students に入れた
* 80点以上の一覧を high_score_students に入れた
* 平均点を average_score に入れた
* result = {"students": ..., "high_score_students": ..., "average_score": ...} の形でまとめた
* get_score_summary() を作り、成績まとめを一気に返す関数にした
* summary = get_score_summary() で関数を実行し、返ってきた結果を summary に入れた
* summary["students"]、summary["high_score_students"]、summary["average_score"] で中身を取り出した

2026/6/26 学習ログ
今日やったこと
前日の get_score_summary() を復習し、さらに処理を小さい関数に分ける練習をした。
その後、名前検索の関数 search_students_by_name(keyword) を作った。
* get_all_students() を作り、全員一覧を返す関数にした
* get_high_score_students() を作り、80点以上の人だけを返す関数にした
* get_average_score() を作り、平均点を返す関数にした
* get_score_summary() の中で3つの関数を呼び出し、まとめて result にした
* LIKE '%a%' を使って、名前に a を含む人を検索した
* keyword = "a" と search_word = f"%{keyword}%" を使って、検索文字を変数で扱った
* WHERE s.name LIKE ? と (search_word,) を使って、SQLに検索条件を渡した
* search_students_by_name(keyword) を作り、名前検索を関数化した
* "a" で検索して、tanaka、yamada、sato を出した
* "su" で検索して、suzuki を出した

次回やること
次回は今日の内容を復習する。
* get_all_students() の復習
* get_high_score_students() の復習
* get_average_score() の復習
* get_score_summary() の復習
* search_students_by_name(keyword) の復習
* f"%{keyword}%" の意味をもう一度確認する
* 余裕があれば、これらをまとめて「学生成績管理ミニアプリ」として整理する

2026/7/13 学習ログ
今日やったこと
PC復活後の復習として、これまで学習したSQL・Python・関数の内容を総復習した。
* rows、row、row[0]、row[1] の意味を復習
* SELECT、FROM、JOIN、ON、WHERE、ORDER BY の役割を復習
* convert_rows_to_students() の処理を復習
* get_all_students()
* get_high_score_students()
* get_average_score()
* get_score_summary()
* search_students_by_name() の役割を復習
* 新しく「引数（parameter）」を使う関数を学習
* get_students_over_score(score) を考え、固定条件ではなく自由な点数で検索できる仕組みを理解した

2026/7/22 学習レジュメ

今日は前回学習した引数を使う関数の復習を行い、get_students_over_score(score) の仕組みを中心に理解を深めた。

まず、関数の流れを確認し、score は検索したい点数を表す引数であり、? にはその値が入ること、(score,) はその値をSQLへ渡すためのタプルであることを学んだ。また、rows = cursor.fetchall() はSQLの検索結果をすべて取得し、convert_rows_to_students(rows) はその結果を辞書のリストへ変換する役割を持ち、return students が最終的な検索結果を返すことを復習した。

さらに、get_students_over_score(80)、get_students_over_score(60)、get_students_over_score(90) の実行結果を考え、同じ関数でも引数を変えるだけで異なる結果を取得できることを理解した。また、>= を <= に変更すると指定した点数以下を取得でき、DESC を ASC に変更すると点数の低い順に並び替えられることも確認した。

2026/7/23 学習レジュメ

今日はこれまで学習してきた内容の総復習を行い、関数を見ながらではあるが自分で組み立てる練習を行った。また、新しく引数を2つ使う関数を作成し、SQLへ複数の値を渡す方法を学習した。

まず、convert_rows_to_students(rows) を見ずに書くことに挑戦したが、この関数はまだコードを見ないと書くことが難しかった。一方で、get_students_over_score(score) はSQLや fetchall()、convert_rows_to_students() を組み合わせてほぼ自力で作成することができ、前回より理解が深まっていることを実感した。

その後、新しく get_students_between_score(min_score, max_score) を作成した。最初は ORDER BY を書き忘れたり、convert_rows_to_students(rows) の代わりに自分自身の関数を呼び出してしまうミスがあったが、修正後は正常に動作した。WHERE sc.score >= ? AND sc.score <= ? とすることで、指定した点数の範囲内の生徒だけを取得できることを確認した。また、(min_score, max_score) と書くことで、2つの値をSQLへ渡していることを理解した。

総復習では、fetchall() はSQLの検索結果をPythonへ取得するために使われること、convert_rows_to_students(rows) は検索結果を辞書のリストへ変換する役割を持つことを説明できた。また、FastAPIで使用する @app.get("/students/{score}") の {score} が、これまで学習してきた関数の引数 score と同じ役割を持つことも理解した。

さらに、get_students_over_score(score) と get_students_between_score(min_score, max_score) を比較し、後者は点数の範囲を自由に指定できるため、より汎用性が高く再利用しやすい関数であることを説明できた。

今日の成果

* get_students_over_score(score) をほぼ自力で作成できた。
* get_students_between_score(min_score, max_score) を作成し、引数を2つ使う方法を理解した。
* SQLへ複数の値を渡す方法を学んだ。
* fetchall() と convert_rows_to_students() の役割を説明できるようになった。
* 関数の再利用性（汎用性）の考え方を理解した。
* FastAPIで使う引数の考え方が、現在学習しているPythonの関数とつながることを理解した。

現在の理解度

約97％

convert_rows_to_students() はまだ見ながら書く必要があるものの、get_students_over_score() や get_students_between_score() は流れを理解しながら組み立てられるようになってきた。コードを丸暗記する段階ではなく、「処理の流れを理解して必要に応じて書ける」段階へ着実に成長している。

次回の予定

次回からはいよいよFastAPIの学習を開始する。これまで作成したSQL・Pythonの関数を利用しながら、ブラウザからデータを取得できるWeb APIを作成し、バックエンド開発の第一歩を学んでいく。

2026/7/25 学習レジュメ

今日はFastAPIの学習を開始した。from fastapi import FastAPI はFastAPIライブラリを使えるようにするための文であり、app = FastAPI() はWebアプリの本体を作成することを学んだ。また、@app.get("/") はブラウザで指定したURLにアクセスしたときに関数を実行する仕組みであり、return の内容がブラウザへJSON形式で返されることを理解した。さらに、@app.get("/students") や @app.get("/students/{score}") を通して、これまで作成したPythonの関数をブラウザから利用できるようになることを学んだ。FastAPIになってもPythonやSQLの処理内容は変わらず、呼び出し方が変わるだけであることを理解した。FastAPIのインストールはまだできていないため、次回は環境構築を行い、実際にブラウザでAPIを動かす予定。

2026/7/26 学習レジュメ

今日はFastAPIを実際に動かす環境を構築し、main.py を作成してUvicornを起動した。ブラウザで http://127.0.0.1:8000/ を開き、{"message":"Hello FastAPI!"} が表示されることを確認し、初めてFastAPIアプリを動かすことができた。また、app = FastAPI() はWebアプリを作成し、@app.get("/") はトップページへのアクセス時に home() を実行すること、return の内容がブラウザへ返される仕組みを学んだ。FastAPIは新しい処理を書くものではなく、これまで作成したPythonの関数をブラウザから利用できるようにする仕組みであることを理解した。次回は /docs を使い、APIの動作確認とこれまで作成した関数をFastAPIから呼び出す方法を学習する予定。

2026/7/27 学習レジュメ

今日はFastAPIの/docs（Swagger UI）を使い、APIの一覧や動作確認ができることを学んだ。また、@app.get("/")と@app.get("/hello")を比較し、URLごとに実行される関数が変わる仕組みを理解した。{"detail":"Not Found"}の原因は、Jupyterのセルではなくmain.pyを更新する必要があることだと分かった。まだFastAPIの全体像は完全には理解できていないが、「ブラウザ → URL → FastAPI → 対応する関数 → return → ブラウザ」という基本的な流れは理解できた。

2026/7/28 学習レジュメ

今日はFastAPIで生徒一覧と指定点以上の生徒を返すAPIを作成した。/studentsでは全員のデータを返し、/students/over/{score}ではURLから受け取った点数を基準に、生徒を1人ずつ確認して条件を満たす人だけを返す仕組みを学んだ。また、score: intは点数を整数として受け取る指定であり、result.append(student)は条件に合う生徒の辞書を結果リストへ追加する処理だと理解した。/docsからもAPIを実行し、入力した点数によって返る結果が変わることを確認できた。今日はSQLを使わず、FastAPIのURL・引数・関数・返り値の流れに集中した。

2026/7/30 学習レジュメ

今日はFastAPIで、名前検索と点数条件を組み合わせた検索APIを作成した。?keyword=a&min_score=60&max_score=80のように、複数のクエリパラメータを&で区切って渡す方法を学んだ。また、name_matchとscore_matchには文字や点数そのものではなく、条件を満たすかどうかのTrue / Falseが入ること、andは両方がTrueのときだけ結果へ追加することを理解した。同じ/students/filterを二重に定義すると古い処理が使われる問題も確認し、不要な定義を削除する必要があると分かった。さらに、min_scoreの未入力や文字列入力によるエラーを通して、FastAPIが必須項目や型を自動で確認してくれる利点を学んだ。

2026/7/31 学習レジュメ

今日はFastAPIとSQLiteを接続し、データベース内の生徒情報をSQLで取得してブラウザへ返すAPIを作成した。データベースは、データを整理して保存し、SQLで必要な情報を検索する仕組みであると学んだ。また、古いstudents.dbのテーブル構造が残ったことでエラーが発生し、エラー文を確認してデータベースを削除・再作成することで解決した。現在はコードを見ながら軽く説明できる段階なので、次回以降は新しい内容を増やしすぎず、穴埋め問題とエラー検索の練習で定着を進める。

2026/8/4・8/6 学習レジュメ

FastAPI・SQLite・SQLの役割と処理の流れを復習し、SQLの取得結果を辞書リストへ変換する関数や、指定点以上・以下の生徒を取得する処理を確認した。今回は/students/under/{score}を追加し、指定点以下の生徒を低い順に表示するAPIを完成させた。途中で、appの未定義、テーブル未作成、初期化関数の呼び忘れ、タプル間のカンマ抜けなどのエラーが発生したが、エラー文の最後を確認して一つずつ修正した。最終的に60点以下としてItoとSatoを正しく表示できた。今後も用語やコードの意味を答えるアウトプット問題を繰り返し、見ずに書くことより、処理の役割を理解して直せる力を定着させる。

2026/8/7 学習レジュメ

今日はFastAPI・SQLite・SQLの復習を中心に、AS、JOIN、ON、WHERE、fetchall()、conn、cursor、initialize_database()などの役割をアウトプット形式で確認した。さらに、/students/under/{score}を使って50点以下・70点以下・100点以下の表示を確認し、ASCとDESCを切り替えて並び順の違いも実践した。前回より短い30分で一通り確認できたので、今後も同じ用語や処理を繰り返し問題形式で復習して定着を進める。

2026/8/8 学習レジュメ

今日はFastAPI・SQLite・SQLの復習を20分行い、AS、JOIN、ON、WHERE、ASC、DESC、conn、cursor、fetchall()、initialize_database()、(score,)の意味をアウトプット形式で確認した。特にWHEREは条件で絞り込む、cursorはSQLを実行する操作役、fetchall()は検索結果をすべて取得する処理だと整理した。また、/students/under/70では?に70だけが入り、その条件によって50・60・70点の生徒が取得される流れも確認した。次回もこの3点を中心に反復して定着させる。

2026/8/9 学習レジュメ

今日はFastAPI・SQLite・SQLの基本用語を15分で復習した。WHEREは条件に合うデータを絞り込む、cursorはSQLを実行する操作役、fetchall()はSQLの検索結果をすべて取得する、connはデータベースとの接続、(score,)はPythonのscoreをSQLの?へ渡すための1要素タプルであることを確認した。また、rowsにはタプルのリストが入り、それをconvert_rows_to_students(rows)で辞書のリストへ変換する流れも復習した。エラーについては、NameErrorは名前の未定義やスペルミス、no such tableはテーブルが存在しない、今回のtuple object is not callableはカンマ抜けを疑うことを確認した。次回もfetchall()とconnを重点的に反復して定着させる。

2026/8/13 学習レジュメ

今日はFastAPI・SQLite・SQLの基礎をアウトプット中心で復習した。connはデータベース接続、cursorはSQLの操作役、cursor.execute()はSQL実行、fetchall()は検索結果をすべて取得する処理だと整理した。また、(score,)でPythonの点数をSQLの?へ渡し、取得したタプルのリストをconvert_rows_to_students(rows)で辞書のリストへ変換する流れを確認した。さらに、FastAPI・PostgreSQL・Dockerはそれぞれ別の技術で、FastAPIはAPIを作る、PostgreSQLはデータを保存する、Dockerは実行環境をまとめる役割だと理解した。最後に、FastAPI → Python関数 → DB接続 → SQL実行 → fetchall() → 辞書リスト変換 → ブラウザへ返すという全体の処理順もかなり定着した。

2026/8/14 学習レジュメ

今日はFastAPIのGET APIを復習した後、新しくPOSTとPydanticを学んだ。POST /studentsでJSON形式の生徒データを送信し、StudentCreate(BaseModel)でname: str、score: intという入力データの型を定義した。Pydanticは送られてきたデータの形や型を確認する役割があり、Swagger UIの/docsから{"name":"Kato","score":85}を送信して、200レスポンスで同じ内容が返ることを確認した。今回はまだSQLiteへの保存はしておらず、次回はPOSTで受け取ったデータをSQLのINSERTで保存する流れに進む。

2026/8/15 学習レジュメ

今日はPOSTで受け取ったデータを、SQLiteへ実際に保存する処理を学んだ。INSERTでデータを追加し、cursor.lastrowidで追加した生徒のIDを取得、commit()で変更を確定して保存する流れを確認した。StudentCreateで受け取ったstudent.nameとstudent.scoreをadd_student()へ渡し、studentsとscoresの2つのテーブルへ保存した。最後にGET /students/under/100でKato・85が表示され、POSTした内容が本当にDBへ保存されたことを確認できた。

2026/8/17 学習レジュメ

今日はadd_student(name, score)を1行ずつ分解して理解した。connでSQLiteに接続し、cursorでSQLを操作、最初のINSERTで名前をstudentsテーブルへ追加する流れを確認した。lastrowidでは最後に追加した生徒のIDを取得し、そのIDと点数を(student_id, score)としてscoresテーブルへ保存することを学んだ。また、commit()で変更を確定・保存し、close()でDB接続を閉じ、最後にid・name・scoreを辞書で返す流れを整理した。Kato・85の場合、studentsのID=6とscoresのstudent_id=6がつながることで、名前と点数が同じ生徒のデータとして関連付けられることも理解した。

2026/8/18 学習レジュメ

今日はadd_student()の復習をした後、新しくDELETEによるデータ削除を学んだ。DELETE FROM ... WHERE ...で削除対象を指定し、(student_id,)でPythonのIDをSQLの?へ渡す流れを確認した。Katoのデータはstudentsとscoresの2つのテーブルに分かれているため、両方からID=6を削除し、commit()で変更を確定した。

FastAPIでは@app.delete("/students/{student_id}")を使い、Swagger UIからID=6をDELETEした。最後にGETで確認し、Kato・85が一覧から消えていることを確認できた。これでCRUDのうち、Create＝追加、Read＝取得、Delete＝削除まで実際に動かせるようになった。次はUpdate＝更新に進む予定。

2026/8/25 学習レジュメ

今日はCRUDの復習後、最後に残っていたUpdate（更新）を学習した。UPDATEで既存データを書き換え、SETで新しい値、WHEREで更新対象を指定する流れを確認した。FastAPIではPUTを使い、ID=3のYamadaを70点から95点へ更新し、GETで実際に変更されたことを確認できた。

これでCRUDのCreate＝追加、Read＝取得、Update＝更新、Delete＝削除を一通り実装できた。コードをゼロから書く段階にはまだ達していないが、各処理の意味はかなり追えるようになっている。次回は新しい内容より、CRUDの検索練習・穴埋め・一部分を自力で書く練習を中心に定着させる。

2026/8/26 学習レジュメ

今日はCRUDとSQLite操作の定着練習を行った。データベース接続、SQLの操作役、SQLの実行、変更の確定、最後に追加した行のID取得など、これまで使ってきた基本処理を復習した。

その後、コードの穴埋め問題とPCでの自力記述に取り組んだ。追加処理では、名前や点数をSQLへ渡す流れを確認し、更新処理では「scoresテーブルを更新し、新しい点数を設定し、student_idで対象を指定する」という構造を整理した。95点とID3を使う場合は、ID3の生徒の点数を95点に更新する意味になる。

削除処理では、「studentsテーブルから、指定したIDのデータだけを削除する」という形を練習した。DELETEの後にFROMでテーブル名を書き、WHEREで削除対象を指定する流れを確認した。

現在は、コードを見れば理解できる段階から、SQLの基本構造なら見ずに書き始められる段階へ進んでいる。ただし、データベース接続の書き方や、更新時のSET、削除時のFROMなど細かい部分はまだ抜けるため、次回も穴埋め問題と一部分を自力で書く練習を続ける。

2026/9/1 学習レジュメ

今日はCRUDの定着を目的に、SQLとSQLite操作の検索練習・穴埋め・自力記述を行った。connect＝DB接続、cursor＝SQL操作役、execute＝SQL実行、fetchall()＝検索結果をすべて取得、commit()＝変更の確定、lastrowid＝最後に追加した行のID取得を復習した。
UPDATEでは、UPDATE → SET → WHEREの基本構造を確認し、ID=3の生徒を95点に更新するSQLをほぼ自力で書けた。DELETEでも、DELETE FROM → WHEREという構造を確認し、IDを指定して削除する処理を練習した。
最後にINSERTを復習し、INSERT INTO students (name) VALUES (?)はstudentsテーブルのname列に値を追加する意味で、("Kato",)の,は1要素のタプルを作るためだと整理した。
現在は、SQLの基本構造は見ずにある程度書けるようになってきた一方、execute()の中への書き方、テーブル名、カンマなど細かい部分はまだ抜けるため、次回も穴埋めと部分的な自力記述を続けて定着させる。

2026/9/3 学習レジュメ
今日はCRUDの定着を目的に、SQLの検索練習・穴埋め・自力記述を行った。cursor.execute()には「SQL文」と「?に渡す値」をセットで入れることを確認し、INSERT・UPDATE・DELETEの基本構造を繰り返し練習した。
INSERTでは、studentsテーブルのname列に値を追加し、VALUES (?)と1要素タプルを使ってPython側の値をSQLへ渡す流れを確認した。UPDATEではUPDATE → SET → WHERE、DELETEではDELETE FROM → WHEREの形を自力でかなり書けるようになった。
2セット目では、add_student()の流れを分解し、名前を追加→lastrowidでID取得→IDと点数をscoresへ追加→commit()で保存→returnで辞書をFastAPI側へ返す流れを確認した。現在はSQLの骨格はかなり自力で書けるようになっており、今後はexecute()のカンマやテーブル名など細かい部分を反復して定着させる。

2026/9/14 学習レジュメ
今日はFastAPIのエラー処理とCRUDの復習を行った。新しくHTTPExceptionを使い、UPDATEやDELETEの前にSELECTとfetchone()で指定IDの生徒が存在するか確認し、存在しない場合は404 Student not foundを返す処理を実装した。fetchone()は1件取得し、見つからない場合はNoneになることも確認した。
後半はCRUDを復習し、Create＝INSERT / POST、Read＝SELECT / GET、Update＝UPDATE / PUT、Delete＝DELETE / DELETEという対応を整理した。CRUDの意味やSQLの骨格はかなり残っている一方、HTTPメソッドやfetchone()・fetchall()など細部はまだ混ざるため、今後も穴埋めと自力記述を繰り返して定着させる。

2026/9/15 学習レジュメ
今日はCRUDと404エラー処理を10分で復習した。FastAPIではCreate＝POST、Read＝GET、Update＝PUT、Delete＝DELETEと対応することを確認した。また、fetchone()は検索結果を1行取得し、対象が見つからない場合はNoneになることを復習した。

2026/9/17 学習レジュメ
今日はCRUDとHTTPステータスコードの復習・実践を行った。最初に、Create＝POST / INSERT、Read＝GET / SELECT、Update＝PUT / UPDATE、Delete＝DELETE / DELETEという対応を確認した。また、fetchone()は検索結果を1行取得し、見つからない場合はNoneになること、fetchall()は検索結果をすべて取得すること、commit()はDBへの変更を確定・保存することを復習した。
その後、HTTPステータスコードを学び、200は一般的な成功、201は新規作成成功、404は指定したデータが見つからない、422は入力データの型や内容に問題がある場合に返ることを確認した。POST /students に status_code=201 を追加し、Kato・85点を登録したところ、実際に201が返ることを確認できた。
さらに、score: int に対して "abc" を送信し、FastAPI / PydanticがDB処理に入る前の入力チェック段階で処理を止め、422を返すことをSwagger UIで確認した。現在はCRUDの意味と基本構造はかなり定着しており、今後はHTTPステータスコードとFastAPI側の処理をコードと結びつけて覚えていく段階。

2026/9/18 学習レジュメ
今日はCRUDとHTTPステータスコードを20分で復習した。Create＝INSERT / POST、Read＝SELECT / GET、Update＝UPDATE / PUT、Delete＝DELETE / DELETEの対応を確認した。また、fetchone()は検索結果を1行取得し、見つからない場合はNoneになること、404はデータが見つからない、422は入力データの型や内容に問題がある場合に返ることを復習した。
最初はPOSTとPUTが少し混ざったが、最後にはPOST＝新規追加、PUT＝更新、POST成功＝201、存在しないID＝404、型エラー＝422まで正しく整理できた。

2026/9/19 学習レジュメ
今日はCRUD・HTTPステータスコードを復習し、Create＝INSERT / POST、Read＝SELECT / GET、Update＝UPDATE / PUT、Delete＝DELETE / DELETEの対応を確認した。fetchone()は検索結果を1行取得し、見つからない場合はNone、fetchall()は検索結果をすべて取得することも復習した。
後半はPydanticの値チェックを学び、score: int = Field(ge=0, le=100)で、scoreを整数かつ0以上100以下に制限できることを確認した。ge=0は0以上、le=100は100以下を意味し、85は通るが、-10や150は不正な値として弾ける。Pydanticは型だけでなく、値の範囲もチェックできることを学んだ。

2026/9/20 学習レジュメ
今日はまずCRUD、FastAPI、HTTPステータスコード、Pydanticの復習を行った。SQLはデータベースを操作するための言語で、FastAPIはブラウザやアプリからの要求を受け取り、Pythonの処理結果を返す仕組みであることを確認した。CRUDは、Create＝INSERT / POST、Read＝SELECT / GET、Update＝UPDATE / PUT、Delete＝DELETE / DELETEという対応を復習した。また、fetchone()は検索結果を1行取得し、fetchall()は検索結果をすべて取得すること、commit()はDBへの変更を確定・保存することも確認した。
後半ではPydanticの入力チェックを進めた。Fieldを使って、名前は1文字以上20文字以下、点数は0以上100以下に制限する設定を追加した。name=""を送ると422、score=150を送っても422になることをSwagger UIで実際に確認できた。途中でmin_lengthをmim_lengthと書いていたスペルミスが原因で空文字が通ってしまったが、保存先、クラスの重複、読み込み状態、Schemaの確認まで順番に切り分けて原因を特定できた。
今日の重要点は、Pydanticは型だけでなく値の範囲や文字数もチェックでき、不正なデータをDBに入る前に422で止められるということ。次回はこの入力チェックを軽く復習してから、FastAPIの次の内容へ進めればよい。

2026/9/21 学習レジュメ
今日はPCを使わず、CRUD・FastAPI・Pydantic・エラー処理を復習した。Create＝INSERT / POST、Read＝SELECT / GET、Update＝UPDATE / PUT、Delete＝DELETE / DELETEの対応を確認し、fetchone()は検索結果を1行取得、fetchall()は全件取得、commit()はDBへの変更を確定・保存する処理だと整理した。
また、201＝新規作成成功、404＝データが見つからない、422＝入力データの型や内容がルールに合っていないことを復習した。Pydanticでは名前を1〜20文字、点数を0〜100の整数に制限できることも確認した。
最後に処理の流れを確認し、正常なPOSTは「FastAPI → Pydantic → INSERT → commit → return → 201」、不正な入力はPydanticで止まり422、存在しないIDの更新は「SELECT → fetchone() → None確認 → 404」で終了することを整理し

9/22
今日はPythonの辞書から値を取り出す方法と、SQLの条件抽出を復習した。product["price"] で価格を取り出して比較すること、< は未満、<= は以下を表すことを確認した。SQLでは、SELECT で取得する列、FROM でテーブル、WHERE で条件を指定する。次回は、この形を見ずに書けるように復習する。

2026/9/23 学習レジュメ
今日は前半でFastAPIのResponse Modelを学び、StudentCreateは入力用、StudentResponseは出力用であることを整理した。response_model=StudentResponseをPOSTに追加し、実際にid・name・scoreの形で201レスポンスが返ることをSwagger UIで確認した。また、Response Modelにない余計な項目は除外され、必須項目が不足すると出力チェックでエラーになることも学んだ。
後半はPCを使ってCRUDの自力記述を復習した。sqlite3.connect()、conn.cursor()から始め、INSERT、conn.commit()、conn.close()、UPDATE、DELETE、SELECTまで見ずに書く練習を行った。特にUPDATE scores SET score = ? WHERE student_id = ?やDELETE FROM scores WHERE student_id = ?はかなり自力で書けるようになった。一方で、fetchone()とfetchall()、conn.commit()・conn.close()など細部はまだ混ざるため、次回も短く復習する。

2026/9/24 学習レジュメ
今日はSQLite操作の基本と、FastAPI・Pydantic・Response Modelの流れを復習した。connect()はDB接続、cursor()はSQL操作役、execute()はSQL実行、commit()は変更の確定・保存、fetchone()は検索結果を1行取得、fetchall()は全件取得する処理だと整理した。
後半では、StudentCreateは入力用、StudentResponseは出力用であることを確認した。response_model=StudentResponseはAPIから返すデータの形を決め、必要な項目が不足するとエラー、余計な項目は除外されることを学んだ。また、新しい生徒を追加する流れとして、POST受信 → Pydanticで入力チェック → INSERT → lastrowidでID取得 → commit() → StudentResponseで出力確認 → 201で返す、という全体像をコードと結びつけて確認した。
Pydanticは、FastAPIで扱うデータの型・形・条件を決めてチェックする役割があり、入力だけでなく出力の確認にも使えることを整理した。

2026/09/25 
今日はPythonとSQLで、80点以上の人の抽出と人数の集計を復習した。Pythonでは条件に合うたびに count = count + 1 で人数を増やし、SQLでは COUNT(*) で数える。次回はPythonのカウント処理を復習する。

2026/9/25 学習レジュメ
今日はCRUD、Pydantic、Response Modelの復習から始め、StudentCreateは入力用、StudentResponseは出力用、response_modelは返すデータの形を決めるものだと整理した。fetchone()は1行、fetchall()は全件取得、commit()はDBへの変更を確定、lastrowidは最後に追加した行のIDを取得することも確認した。
その後、AS、JOIN、row / rows、list[StudentResponse]を復習した。ASは別名を付ける、JOINは別テーブルを関連するIDで結合する、rowは1行、rowsは複数行全体という違いを確認した。また、SELECT s.id, s.name, sc.scoreで取得した結果をrow[0] / row[1] / row[2]として辞書化し、list[StudentResponse]で複数人分の出力を管理する流れを実際に動かした。
後半はSQLの条件検索を練習し、>=、<=、ASC、DESC、BETWEENを使って、70点以上、75〜90点などの範囲検索を書いた。最後に/students/range/{min_score}/{max_score}という新しいGET APIを作成し、URLから2つの値を受け取り、SQLのBETWEENで範囲検索して複数人を返す処理まで完成させた。
途中で500エラーが出たが、関数名の違いやsc.scoreのスペルミスを確認して修正し、最終的にGET /students/range/75/90で200レスポンスが返るところまで確認できた。SQL部分はかなり自力で書けるようになってきた一方、FastAPIのルート定義や関数の配置はまだ見ながらの方が安定するため、次回もそこを重点的に復習する。

2026/9/27 学習レジュメ
今日は昨日作った点数範囲検索APIを中心に、FastAPIのルート定義とDB関数のつながりを復習した。ASは別名を付ける、JOINはテーブル同士を結合する、fetchone()は1行取得、fetchall()は検索結果全体を取得することを確認した。また、StudentCreateは入力用、StudentResponseは出力用、list[StudentResponse]は複数人分の出力に使うことも整理した。
PC実践では、get_students_by_score_range(min_score, max_score)をほぼ自力で再構築し、SELECT、JOIN、BETWEEN、ORDER BY DESC、fetchall()、conn.close()まで書けた。一方、最後のreturn convert_rows_to_students(rows)はまだ見ないと出にくかったため、今後の復習ポイントになった。
FastAPI側では、/students/range/{min_score}/{max_score}、response_model=list[StudentResponse]、min_score: int、max_score: int、return get_students_by_score_range(min_score, max_score)という流れを分解して練習した。最初は見ないと難しかったが、穴埋め形式にすると正しく書けるようになった。
最後に応用として、指定点以上の生徒を取得するget_students_over_score(score)を書いた。WHERE sc.score >= ?やORDER BY sc.score DESCは見ずに書けたが、JOIN scores AS sc、(score,)、convert_rows_to_students(rows)など関数名・変数名のつなぎ部分ではミスがあった。現状は、SQL本体はかなり自力で書ける一方、FastAPIのルート定義と関数同士の接続部分はまだ反復が必要という段階。次回はそこを重点的に復習する。

2026/9/28 学習レジュメ
今日は短時間で、FastAPIのルート定義とDB検索関数のつながりを重点的に復習した。StudentCreateは入力用、StudentResponseは出力用、list[StudentResponse]は複数人分の出力に使うことを確認した。また、fetchone()は検索結果を1行取得、fetchall()は検索結果全体を取得する処理だと整理した。
後半では、/students/over/{score} の流れを確認した。FastAPI側のread_students_over_score(score)でURLから点数を受け取り、DB検索用のget_students_over_score(score)へ渡す。その後、SQLで指定点以上を検索し、fetchall()で複数行を取得、convert_rows_to_students(rows)で辞書のリストに変換し、list[StudentResponse]として返す流れを復習した。
今回の課題は、FastAPI側の関数read_students_over_score()と、DB検索側のget_students_over_score()が混ざりやすい点だった。今後は「FastAPI側は受付、DB関数側は検索」という役割分担を意識して反復する。

2026/9/29 学習レジュメ
今日は、FastAPI側の関数とDB検索側の関数の役割を重点的に復習した。read_students_over_score(score)はFastAPI側でURLから値を受け取る受付役、get_students_over_score(score)は実際にDB検索を行う関数だと整理した。
また、fetchone()は検索結果を1行取得、fetchall()は複数行をすべて取得し、convert_rows_to_students(rows)でタプルのリストを辞書のリストに変換する流れを確認した。
FastAPI側では、1人分を返す場合はStudentResponse、複数人を返す場合はlist[StudentResponse]を使うことを復習した。今回はほとんど正しく答えられており、特にread_...とget_...の役割分担、fetchall()から辞書リストへ変換する流れがかなり定着してきた。

2026/9/30 学習レジュメ
今日は、FastAPI側のread_students_over_score()とDB検索側　get_students_over_score()の役割を復習した。fetchone()は1行、fetchall()は複数行を取得し、convert_rows_to_students(rows)でタプルのリストを辞書のリストに変換する流れも確認した。
また、複数人を返すときはlist[StudentResponse]を使い、処理の流れは FastAPIでscore受取 → DB関数呼出 → SQL検索 → fetchall → 辞書リスト変換 → 出力確認 → ブラウザへ返す と整理した。

2026/10/1 学習レジュメ
今日は、これまで作ったFastAPIとSQLiteの流れを復習しつつ、/students/over/{score}という新しいGET APIを追加した。read_students_over_score()はFastAPI側、get_students_over_score()はDB検索側という役割分担を確認した。
SQLでは、WHERE sc.score >= ?で指定点以上を抽出し、ORDER BY sc.score DESCで高い順に並べる処理を書いた。fetchall()で複数行を取得し、convert_rows_to_students(rows)でタプルのリストを辞書のリストに変換し、list[StudentResponse]として返す流れも確認した。
途中ではJOIN scores AS sc、(score,)、s.idなど細かい部分にミスはあったが、SQLの骨組みやfetchall()、conn.close()、変換処理はかなり自力で書けるようになってきた。最後はSwaggerで/students/over/80を実行し、80点以上の生徒が高い順に返ることを確認して、200レスポンスまで成功した。

2026/10/2 学習レジュメ
今日は、指定点以下の生徒を取得するGET APIを復習した。DB側ではWHERE sc.score <= ?で指定点以下を抽出し、ORDER BY sc.score ASCで低い順に並べ、fetchall()で複数行を取得してconvert_rows_to_students(rows)で辞書のリストに変換する流れを確認した。
FastAPI側では、read_students_under_score()からget_students_under_score()を呼び出す流れを練習した。今回は、JOIN scores AS scと書くところをstudentsとしてしまった点、複数人を返すためresponse_model=list[StudentResponse]が必要な点が復習ポイントになった。
全体として、SQLの<=・ASC・fetchall()・変換処理はかなり定着してきており、今後はテーブル名、関数名、response_modelなど細かい接続部分の正確さを重点的に固める。

2026/10/3 学習レジュメ
今日は、under / over / range の3種類の検索APIを通して、FastAPI側とDB検索側のつながりを重点的に復習した。read_... はFastAPI側の受付、get_... はDB検索側という役割を確認し、fetchall()で複数行を取得し、convert_rows_to_students(rows)でタプルのリストを辞書のリストに変換する流れも整理した。
PC実践では、get_students_under_score(score)をかなり自力で書けた。JOIN scores AS sc、WHERE sc.score <= ?、ORDER BY sc.score ASC、fetchall()、conn.close()、convert_rows_to_students(rows)まで正しくつなげられた。一方で、cursor.execute()を閉じる)、response_modelの表記、StudentResponseのクラス名など、細かい記述ミスが残った。
全体として、SQLの骨組みとDB処理はかなり定着してきており、今後は 関数名・クラス名・引数名・括弧など細部の正確さ を重点的に固める段階に入っている。

2026/10/4 学習レジュメ
今日は、PythonとSQLで「500円以下の商品を取り出す・数える」練習をした。Pythonではproduct["price"]で価格を取り出し、ifで条件を判定する。ifの末尾の:と字下げに注意する。
SQLでは、productsがテーブル名、priceが列名。COUNT(*)で件数を数え、WHERE price <= 500で条件を指定する。価格の条件にscoreを使わないことと、<=は境界の値も含むことを確認した。

2026/10/5 
今日は、PythonとSQLで400円以下の商品を扱う練習をした。Pythonではproduct["price"]で価格を取り出し、<= 400で条件を判定する。価格で判定し、product["name"]で名前を表示するように、使う値を区別する。辞書の取り出しは[]、表示はprint()を使う。

SQLでは、SELECT COUNT(*) FROM products WHERE price <= 400;で条件に合う商品数を数える文を、自分で正しく書けた。

2026/10/6 学習レジュメ

今日は、FastAPI側とDB検索側の役割分担を中心に復習した。read_students_under_score()はFastAPI側、get_students_under_score()はDB検索側で、FastAPIがURLから値を受け取り、DB関数へ渡し、SQL検索結果を返す流れを確認した。fetchone()は1行、fetchall()は複数行を取得し、convert_rows_to_students(rows)でタプルのリストを辞書のリストへ変換することも復習した。

SQLでは、ASで別名を付け、JOINでstudentsとscoresを結合し、ON s.id = sc.student_idで対応する生徒と点数をつなげる処理を確認した。また、WHEREで点数条件を指定し、ORDER BY ... DESCで高い順に並べる流れも練習した。

後半は別の「学生検索API」のチャットで続けて学習し、名前と点数をJOINして条件検索するSQLや、FastAPIから検索結果を返す流れを復習した。全体としてSQLの意味はかなり理解できている一方、FastAPI側の関数名・response_model・型指定・コードの細かい接続部分はまだ反復が必要な段階。

2026/10/7 学習レジュメ

今日はGET系APIの復習から始め、under / over / range の検索処理をかなり自力で書けることを確認した。JOIN scores AS sc、WHERE、ASC / DESC、fetchall()、list[StudentResponse]、score: intなど、以前ミスしやすかった部分もかなり安定してきた。

後半はPOSTに進み、StudentCreateは入力用、StudentResponseは出力用と整理した。INSERT INTO studentsで名前を追加し、cursor.lastrowidで新しく作った生徒IDを取得、そのIDと点数をscoresへINSERTし、commit()で確定する流れを学んだ。

FastAPI側では、create_student()が入力を受け取る受付役、add_student()がDBへ追加する処理を担当することを確認した。また、status_code=201は「新規作成に成功したら201 Createdを返す」という意味だと理解した。次回はPOSTのadd_student()とcreate_student()を自力で書けるように反復する。

2026/10/8 学習レジュメ

今日はFastAPIのPOST処理を重点的に復習した。StudentCreateは入力用、StudentResponseは出力用であり、create_student()がFastAPI側、add_student()がDB側の関数であることを確認した。

PC実践では、INSERT INTO studentsで名前を追加し、cursor.lastrowidで新しいIDを取得、INSERT INTO scoresで点数を登録し、commit()で保存する流れを練習した。処理の順番は理解できているが、(name,)、(student_id, score)、cursor.lastrowid、関数名や括弧などの記述にはまだ課題が残った。

また、Swaggerから入力するのはnameとscoreであり、idはDB側で自動生成されることを理解した。student.nameとstudent.scoreは、受け取った生徒データから名前と点数を取り出してDB関数に渡すために使う。

次回はPOSTのコードを穴埋めと自力記述で反復し、Swaggerで201 Createdを確認することを目標にする。

2026/10/9 学習レジュメ（45分×2セット・計90分）

今日はFastAPIのPOST（追加）の復習と、PUT（更新）の新規学習を行った。

1セット目：POSTの復習と実践

StudentCreateが入力用、StudentResponseが出力用であることを確認した。DB側のadd_student()をほぼ自力で記述でき、INSERT、cursor.lastrowid、commit()の使い方を復習した。特に、IDは自分で入力するのではなく、DBが自動生成することを再確認した。

SwaggerではPOSTの201 Createdを確認し、追加した生徒をGETで取得することにも成功した。POSTからDB保存、GETによる取得までの一連の流れを理解できた。

2セット目：PUTの学習と実践

新しくPUTを学習し、SQLのUPDATE、SET、WHEREの役割を理解した。DB側のupdate_student_score()をほぼ自力で記述でき、FastAPI側のPUTとの接続も練習した。

既存のmain.pyには、生徒IDの存在確認と、存在しない場合に404エラーを返す処理が実装されていることも学んだ。SwaggerでID14のSatoの点数を85点から95点に更新し、GETで変更が保存されていることを確認できた。

また、パスパラメータとクエリパラメータの違いを重点的に学習した。パスは主に対象の指定、クエリは検索条件などの指定に使われること、intやstrは受け取るデータの型を指定することを理解した。

現在の課題と次回の予定

GETは比較的安定し、POSTも実装・動作確認までできるようになった。一方、PUTはまだコードを完全に覚えきれていないため、次回も45分間、PCでの自力記述を中心に復習する。

その後、DELETE（削除）を学習し、最後にCRUD全体を使った軽い総合アウトプット演習を行う。

現在の進捗：CRUDの4機能のうち、GET・POST・PUTの3機能を学習済み。残りはDELETE。

プログラミング学習レジュメ

2026年10月10日（土）

① 今日の学習内容

Python・SQLiteを使い、CRUD（作成・取得・更新・削除）の基本構文を復習した。

* SELECT：条件を指定したデータ取得。fetchone()も復習。
* INSERT：最初は構文を間違えたが、2回目は正しく記述できた。
* UPDATE：SQL構文は覚えていたが、プレースホルダーに渡す値の順番を間違えた。再挑戦では正解。
* DELETE：基本構造は覚えていたが、DELETEの後に不要な列名を書いてしまった。
* commit()・close()：保存処理と接続終了を確認した。

② 現在の課題

* SQLの構文は理解しているが、まだ完全には定着していない。
* ? に渡す引数の順番に注意が必要。
* Python関数とデータベース処理の連携は復習が必要。
* FastAPIのGET・POST・PUT・DELETEについては、自力で書けるか不安があるため、次回確認する。

③ 次回の学習予定

1. SQLの軽い復習テスト。
2. delete_student(student_id) 関数を自力で完成させる。
3. Python関数からDB操作を実行する練習。
4. FastAPIの基本構文を確認し、DB関数との連携を段階的に復習する。

④ 今日の振り返り

以前学んだ内容を忘れている部分があったが、繰り返すことで正しく書けるようになった。

今後は新しい知識を急いで増やすのではなく、何も見ずにコードを書ける状態を目指す。

特にPython関数とFastAPIを重点的に復習し、CRUD全体を自力で実装できるようにする。

10/11 学習レジュメ

今日はFastAPIのPUT（更新）をPCで復習した。update_student_score()を自力で記述し、SQLのUPDATE・SET・WHERE、変数名、引数の順番などの間違いを修正した。

また、FastAPI側の@app.put()も練習し、student_idは更新対象のID、new_scoreは変更後の点数であることを再確認した。

今後の課題は、SQLの書式とFastAPIの関数を見ずに正確に書けるようにすること。次回もPUTを復習し、定着したらDELETEへ進む。

10/12 学習レジュメ

今日はFastAPIのPUT（更新）を重点的に復習し、DB接続、SQLのUPDATE、存在確認、404エラー処理までPCで自力記述した。細かな構文ミスはあったものの、修正を重ねてコードを完成させた。

Swaggerでは存在しないIDを指定し、404 Not Foundが正しく返ることを確認できた。

後半はDELETE（削除）の基礎を学習した。DELETE FROMとWHEREの役割、2つのテーブルからデータを削除する必要性、commit()による保存を理解した。

次回はDELETEのPC実践を行い、その後CRUD全体の総合アウトプットに進む。

10/13 学習レジュメ

今日はCRUD最後のDELETE（削除）を中心に学習した。PCでdelete_student()を自力記述し、SELECTによる存在確認、fetchone()、404エラー処理、2つのテーブルからのDELETE、commit()まで一連の流れを練習した。

途中で変数名や括弧、returnの記述にミスがあったが、修正を重ねて基本的なコードを組み立てられた。また、DELETEはデータを削除する処理、returnは結果を返す処理であることを確認した。

次回の課題は、SwaggerでDELETEの動作確認を行うこと。その後、GET・POST・PUT・DELETEを組み合わせた軽いCRUD総合アウトプットに進む。

10/14 学習レジュメ

今日はFastAPIのDELETE（削除）の動作確認と、CRUD全体の復習を行った。

Swaggerでテスト用の生徒をPOSTで追加し、DELETEで削除した後、GETで削除結果を確認できた。これにより、CRUDの4機能すべてを一通り実践できた。

後半はCRUDの総合アウトプットを行い、POST・GET・PUT・DELETEとSQL命令の対応を全問正解した。一方、FastAPI側とDB側の関数名、URLのパスパラメータの書き方にはまだ課題が残った。

次回はPCでCRUD全体の軽い総合実装演習を行い、コードを自力で書く力を定着させる。

10/15 学習レジュメ

今日はCRUDの総合アウトプットとして、GET（取得）とPOST（追加）をPCで自力記述した。

GETでは、SQLのSELECT・JOIN・WHERE・ORDER BY、fetchall()、FastAPIのresponse_modelまでほぼ自力で書くことができ、理解が定着してきた。

POSTでは、処理の流れは覚えていたものの、INSERT INTOのSQL構文や変数名にミスがあった。修正を重ねてコードを完成させ、lastrowidによるID取得、2つのテーブルへの追加、StudentCreateとStudentResponseの役割を復習した。

今後の課題は、POSTのSQL構文を見ずに書けるようにすること。次回はPUT・DELETEの総合アウトプットにも取り組み、CRUD全体の定着を目指す。

10/16 学習レジュメ

今日はCRUD総合アウトプットの後半として、PUT（更新）とDELETE（削除）を復習した。

PUTでは、DB接続、SELECTによる存在確認、fetchone()、404エラー処理、UPDATE、FastAPIとの接続までPCで自力記述した。SQL構文や変数名にミスがあったが、修正を重ねて基本コードを完成させた。

DELETEでは、2つのテーブルから削除するSQLとFastAPIの関数呼び出しを復習した。

現在の課題は、SQLの列名とPythonの変数名を正確に使い分けること。次回はCRUD全体の短い復習テストを行い、苦手部分を定着させた後、Git・GitHubの学習に進む予定。

Python・SQL・FastAPI 学習レジュメ（2026/10/17）

本日は45分×3セット、合計135分の学習を実施した。

第1セット：POSTの復習

CRUDの確認テストで10問中9問正解。POSTのDB関数を自力で記述し、INSERT、lastrowid、commit、closeの処理を確認した。また、StudentCreateによる入力データの受け取り方、リクエストボディ、FastAPI側とDB側の関数の役割を復習した。

第2セット：PUTの復習・実践

UPDATEのSQL構文を自力で修正し、update_student_score()を記述した。cursorの作成、fetchone()による存在確認、404エラー処理で間違いがあったが、ヒントをもとに修正できた。また、データベースの接続先やimportに関するエラーも解決し、更新関数の実行に成功した。

第3セット：PUTの動作確認・DELETEの復習

SwaggerからPUTを実行し、HTTP 200を確認。SQLiteでも更新後の85点が保存されていることを確認できた。

DELETEでは、scoresテーブルとstudentsテーブルの削除順序、WHEREの条件、Pythonの変数名とSQLの列名の違いを復習した。commit・close、存在確認、404エラー処理まで記述できたが、DELETEの実行確認は未実施。

本日の評価・課題

CRUDの基本的な処理の流れは理解が進んでいる。特にPUTは、FastAPIからSQLiteへの更新と保存確認まで成功した。一方、関数全体の自力記述、変数の扱い、処理順序にはまだ不安定な部分がある。

次回の予定

DELETEのSwagger動作確認とSQLiteでの削除結果確認を行い、その後CRUD全体の小規模な総合演習に進む。

Python・SQL・FastAPI 学習レジュメ（2026/10/18

第1セット：DELETEの動作確認・検索練習

SQL・CRUDの検索練習を行い、SELECT、WHERE、fetchone、fetchall、lastrowidの役割を復習した。

その後、Swaggerでテスト用学生をPOSTで登録し、DELETEで削除した。SQLiteのstudents・scores両テーブルからデータが削除されていることを確認し、存在しない学生IDへのDELETEでHTTP 404が返ることも確認できた。

一方、DBファイル名、SQLの列名、import、インデントで間違いが発生したため、引き続き復習が必要。

第2セット：GET・POST・PUTの総合復習

GETでは、JOINの結合条件やfetchallを自力で修正した。closeとreturnの順番、インデントを修正し、80点以上の学生を取得する関数の実行に成功した。

POSTでは、lastrowidによる新規学生IDの取得と、INSERT時の値の順番をヒントなしで修正できた。

PUTでは、FastAPI側の引数名とDB関数に渡す値の順番を自力で修正した。

また、POSTで登録した学生のIDを利用し、PUTで点数を更新してGETで結果を確認する連携方法を新しく学んだ。

本日の評価と課題

CRUDの基本的なSQL構文やバグ修正能力は改善している。特にPOST・PUTのバグ修正は自力で成功した。

一方、Pythonのインデント、DB接続、変数の扱い、処理順序にはまだ不安定な部分がある。

今後は、既習内容の検索練習とコードの自力記述を継続し、ヒントなしで再現できる力を強化する。

次回の学習予定

1. CRUD全体の検索練習・弱点復習
2. POST・GET・PUT・DELETEを組み合わせた小規模な実践課題
3. 自力記述の定着度確認

今後の見通し： あと2〜3セット（90〜135分程度）を目安にCRUDの基礎を一区切りとし、Git・GitHubの学習へ進む。Git学習開始後も、SQL・CRUDの検索練習は継続する。

Python・SQL・FastAPI 学習レジュメ（2026/10/19）

① 第1セット：CRUDの総合復習・API連携

UPDATE・DELETEのSQLをヒントなしで正しく記述できた。

FastAPIのPOST関数も自力で記述し、URLの複数形とresponse_modelの大文字・小文字の間違いを修正した。

さらに、Swaggerを使って初めてPOST → PUT → GET → DELETEを連続して実行した。

* POST：学生ID15を70点で登録（HTTP 201）
* PUT：70点から95点に更新（HTTP 200）
* GET：95点に更新されたことを確認（HTTP 200）
* DELETE：学生ID15を削除（HTTP 200）

最後に、PUTのDB関数をほぼ自力で記述できた。SQLに渡す変数の順番のみヒント後に修正した。

② 第2セット：DB関数の自力実装・最終診断

POST（新規登録）

studentsとscoresへのINSERT、cursor.lastrowidによるID取得、commit()、close()、辞書による返却を記述した。

SQLと値の順番は正確で、処理の流れも再現できた。ただし、関数全体の実行確認は行っていない。

GET（検索）

学生IDで検索するDB関数を作成した。

SELECT、JOIN、WHERE、fetchone()を自力で記述できた。引数に固定値を使用したこと、検索結果の保存先、return、括弧の不足については修正が必要だった。

修正後、get_student_by_id(1)を実行し、(1, 'Tanaka', 90)の取得に成功した。

DELETE（削除）

学生の存在確認、fetchone()、404エラー処理、2テーブルからの削除、commit()、close()、辞書の返却まで実装した。

最初はSQLの列名idとPython変数student_idを混同したが、ヒント後に修正できた。

404処理と2つのDELETE文は自力で正確に記述できた。最後に、返却する辞書のキー名はAPIの仕様によって決まり、Pythonの固定ルールではないことも理解した。

DELETE関数全体の実行確認は行っていない。

③ 本日の具体的な評価

改善が確認できた点

* SQLのUPDATE・DELETEをヒントなしで記述できた。
* DB接続、カーソル作成、commit、close、インデントの正確性が改善した。
* POSTのlastrowidと2テーブルへのINSERTを再現できた。
* GETでJOINを使用した検索関数を作成し、実行に成功した。
* DELETEの404エラー処理と削除処理を自力で記述できた。
* Swaggerを通してCRUDの4操作を連携させることができた。

まだ定着していない点

* SQLの列名とPythonの変数名を混同することがある。
* fetchone()で取得した結果と、関数の引数・戻り値の区別が不安定。
* UPDATEでSQLの?に渡す値の順番を間違えることがある。
* 括弧、キー名、引数などの細かな記述ミスが残っている。
* CRUD全関数を完全にヒントなしで実装できるかは未確認。

総合評価

CRUDの基本的なSQL構文と処理の仕組みは理解できており、実際のAPI操作にも成功している。

以前と比較すると、DB関数を部分的に自力記述する能力が改善した。特にDELETEの存在確認・404処理・2テーブル削除は、比較的安定して書けるようになっている。

一方、GETの引数と戻り値、Pythonの変数の扱いは繰り返し練習が必要である。

現段階は、CRUDの基本的な実装経験を積み終え、自力記述の定着を進める段階と評価する。

④ 学習内容の整理・SOARの活用

CRUDの4操作について、意味・SQL構文・DB関数・FastAPIとの対応を表や図に整理した。

また、SOAR学習法の考え方を取り入れ、情報を選択・体系化・関連付けし、その後に検索練習で理解を確認する学習方針を検討した。

今後は、作成したCRUD早見表を復習資料として活用し、表を見ずにコードを思い出して書く練習を継続する。

⑤ 次回の学習予定

次回からGit・GitHubの基礎学習に進む。

まずはGitとGitHubの違い、変更履歴の管理、repository、commitなどの基本概念を学ぶ。

実際に使用しているmain.pyを題材に、Gitでコードを管理する方法を練習する。

同時に、毎回5〜10分程度のPython・SQL・CRUD検索練習を継続し、今回見つかった弱点を補強する。

今後の重点目標： Git・GitHubを習得しながら、CRUDを資料なしでも安定して記述・修正できる状態を目指す。

プログラミング学習レジュメ｜2026年10月20日
Gitの初回学習

① 本日の学習目標

これまで学習してきたPython・SQL・FastAPIのCRUD実装を踏まえ、新しくGit・GitHubの学習を開始した。

本日の目標は、Gitの基本的な仕組みを理解し、実際にPythonファイルの変更履歴を保存できるようになること。

② 本日の学習内容

1. GitとGitHubの基本概念

Gitはプログラムの変更履歴を管理するツールであり、GitHubはGitで管理したコードをオンラインで保存・共有し、共同開発に活用できるサービスであると学んだ。

特に、GitはPC内だけでも使用でき、GitHubにアップロードしなくても履歴を管理できることを理解した。

2. Gitのインストール・初期設定

Windows PowerShellを使用してGitの動作確認を行った。

最初はGitが認識されなかったため、Git for Windowsをインストールした。

git --versionを実行し、バージョン2.56.0が表示されることを確認した。

その後、GitHubのメールアドレス非公開設定を確認し、Gitのユーザー名と非公開用メールアドレスを設定した。

途中、コマンドのスペースや引用符の入力ミスによってエラーが発生したが、修正後は正常に設定できた。

3. Gitリポジトリの作成

PowerShellで次のコマンドを実行した。

* mkdir git-practice：練習用フォルダを作成
* cd git-practice：作成したフォルダに移動
* git init：Gitリポジトリを初期化
* git status：リポジトリの状態を確認

git initによって、通常のフォルダをGitで管理できるようにした。

4. Pythonファイルの作成とステージング

notepad hello.pyを実行してPythonファイルを作成した。

ファイルには以下のコードを記述した。

print("Hello Git")

その後、git statusでhello.pyがUntracked（未追跡）として表示されることを確認した。

続いて、git add hello.pyを実行し、ファイルをステージングした。

再度git statusを実行すると、Changes to be committedと表示され、commitの準備ができたことを確認した。

5. 初めてのcommitと履歴確認

次のコマンドを実行した。

git commit -m "Add hello.py"

最初はユーザー情報が未設定だったためエラーになったが、設定後に再実行して成功した。

初回commitの短縮IDは11e0b5a。

さらに、

git log --oneline

を実行し、保存した変更履歴が表示されることを確認した。

これにより、ファイル作成 → git add → git commit → git logという基本操作を一通り経験した。

③ 本日の具体的な評価

評価項目	評価
GitとGitHubの役割の理解	○ 基本概念を学習
Gitの環境構築	◎ 完了
フォルダ作成・移動	◎ 成功
git init	◎ 成功
git status	◎ 成功
git add	◎ 成功
git commit	◎ 成功
git log	◎ 成功
コマンドの自力再現	未確認
変更履歴の仕組みの理解	△ 定着途中

良かった点

Gitのインストールから最初のcommitまで、一連の作業を完了できた。

途中でエラーが発生しても、原因を確認して修正し、作業を継続できた。

また、GitHubの非公開メールアドレスを設定し、今後の開発に使用できる環境を整えた。

今後の課題

1. コマンドの意味の定着

git addとgit commitの違いについて、「変更と変更した記録」と説明できたものの、正確な役割の区別はまだ曖昧である。

git addは記録する変更の準備、git commitは変更履歴の記録と理解する必要がある。

2. コマンドの自力記述

本日は提示されたコマンドを実行する形式だったため、何も見ずに自力で記述できるかは未確認。

今後は検索練習を取り入れ、コマンドを思い出して入力する機会を設ける。

3. ファイルの変更管理

今回は新規ファイルの登録と初回commitまで学習した。

ファイルを修正した際にGitが変更をどう認識するか、複数のcommitがどのように管理されるかは未学習。

④ 総合評価

本日の到達段階：Gitの初期設定・基本操作の導入完了

Gitの環境構築と最初のcommitに成功し、変更履歴を保存する一連の流れを体験できた。

一方、現時点では説明を見ながら操作している段階であり、Gitの基本コマンドが定着したとはまだ判断できない。

今後は、実際にファイルを変更し、差分確認・再commit・履歴の確認を繰り返すことで、Gitを自力で扱える状態を目指す。

⑤ 次回の学習予定

次回は、今回作成したgit-practiceフォルダとhello.pyを使用して学習を継続する。

優先する学習内容

1. hello.pyを編集し、変更をGitで検出する。
2. git diffで変更前後の違いを確認する。
3. git addとgit commitで2回目の変更履歴を保存する。
4. git log --onelineで複数の履歴を確認する。
5. Gitの基本コマンドをヒントなしで回答する検索練習を行う。

その後、GitHubへのリポジトリ公開・pushなどの学習に進む。

また、Python・SQL・FastAPIのCRUDについても、忘却を防ぐために毎回5〜10分程度の自力記述・検索練習を継続する。

⑥ 今後の目標

短期目標は、Gitの基本操作を定着させ、Python・FastAPIの成果物をGitHubで管理できるようになること。

中期的には、GitHubに学習成果や制作したアプリケーションを蓄積し、将来のバックエンドエンジニアのインターン応募やAI・ロボティクス分野への就職活動に活用できるポートフォリオを構築する。

次回の重点：Gitの変更管理を実践しながら、自力で操作できる力を身につける。

プログラミング学習レジュメ｜2026年10月21日

学習テーマ：Gitの変更管理・2回目のcommit・検索練習

① 本日の学習目標

前日に学習したGitの基本操作を復習し、Pythonファイルの変更から履歴の保存までを実践する。

特に、git status・git diff・git add・git commit・git logの役割を理解し、コマンドを自力で記述できるようになることを目標とした。

② 本日の学習内容

1. Gitの検索練習

前日に学習した基本コマンドについて、資料を見ずに回答した。

3問中2問正解。

git commitとgit statusは正しく回答できたが、git addを変更履歴の保存と勘違いしていた。

復習によって、git addは記録する変更の準備、git commitは変更履歴の記録であることを再確認した。

2. Pythonファイルの変更

前日に作成したgit-practiceフォルダへ移動し、hello.pyを編集した。

print("Hello Git")
print("Gitの変更練習")

git statusを実行し、modified: hello.pyと表示されることを確認した。

これにより、Gitが既存ファイルの変更を検出する仕組みを実践的に学んだ。

3. git diffによる変更内容の確認

git diff hello.pyを実行し、変更前と変更後のコードを比較した。

赤色の-は削除された行、緑色の+は追加された行を意味することを学習した。

途中でPythonコードに余計な文字が混入していたため、メモ帳で修正し、再度差分を確認した。

また、ファイル末尾の改行の有無によっても差分が表示されることを知った。

4. 2回目のgit add・git commit

変更したPythonファイルのステージングと履歴保存を実践した。

最初はgit addのみを入力し、対象ファイルの指定が不足していた。

その後、git add hello.pyを実行してステージングに成功した。

続いて、git commitを入力したところ、Vimというテキストエディタが起動した。

エディタを終了してから、以下のコマンドを実行した。

git commit -m "Update hello.py"

結果、2回目のcommitに成功した。

commit ID：****f938510

5. git logによる履歴確認

過去の履歴を確認する問題では、最初にgit statusを入力してしまった。

復習後、git log --onelineを実行し、以下の2件が記録されていることを確認した。

f938510 Update hello.py
11e0b5a Add hello.py

これにより、Gitが変更履歴を積み重ねて管理する仕組みを確認できた。

6. 最終検索練習・理解度確認

最後に、6つの基本コマンドの意味を自分の言葉で説明した。

結果：6問中5問正解

git status・git diff・git add・git commit・git logの役割は正しく説明できた。

一方、git initをファイル変更のコマンドと誤認していたため、リポジトリを初期化するコマンドであることを復習した。

操作順序についても、git diffが抜けていたため、変更確認から履歴保存までの流れを再整理した。

③ 本日の具体的な評価

評価項目	評価
Git基本コマンドの理解	○ 6問中5問正解
git status	◎ 実行成功
git diff	◎ 実行成功
git add	△ 対象ファイルの指定にヒント
git commit	○ エラー修正後に成功
git log	△ 最初はstatusと混同
Pythonファイルの編集	◎
2回目のcommit	◎
コマンドの自力再現	△ 定着途中

改善が確認できた点

前日は新規ファイルの登録と初回commitが中心だったが、今回は既存ファイルを変更し、その差分を確認して再commitするところまで実践できた。

また、最終検索練習では6つの基本コマンドのうち5つの役割を正しく説明できた。

特に、学習開始時に間違えていたgit addとgit commitの違いを、終了時には正確に説明できるようになった点は明確な改善である。

今後の課題

1. コマンドの自力記述

役割を理解していても、実際にコマンドを書く段階では忘れることがある。

特に、git addのファイル指定、git commit -m、git log --onelineの定着が必要。

2. 操作順序の理解

ファイル変更後に何を確認し、どの順番で記録するのかを、資料なしで再現する必要がある。

3. GitとPython・SQLの並行学習

Gitに集中することで、これまで学習したPython・SQL・FastAPIのCRUDを忘れないよう、継続的な検索練習が必要である。

④ 本日の総合評価

学習到達段階：Gitの基本操作を実行できる段階。自力運用は定着途中。

前日から着実に進歩しており、Gitの環境構築と初回commitに加え、既存ファイルの変更・差分確認・再commit・履歴確認まで経験できた。

操作の実行能力は向上しているが、コマンドを完全に暗記して自力で使用するには、もう少し反復が必要である。

現時点では、新しいGitコマンドを増やすより、既習の6つのコマンドを確実に定着させることが優先される。

⑤ 次回の学習予定｜10月22日

第1部：Gitコマンドのノート整理（10分）

6つのGitコマンドについて、意味・書き方・操作順序を自分の言葉で整理する。

第2部：Gitの検索練習（5〜10分）

資料を見ずにコマンドを回答し、前日の弱点が改善しているか確認する。

第3部：Python・SQL・FastAPIのCRUD復習（残り時間）

これまで学習したCRUDの主要部分を復習する。

特に、SQLのUPDATE・DELETE、PythonのDB関数、FastAPIのルーティングと引数の扱いを重点的に確認する。

既習内容を反復しながら、Gitとバックエンド開発の知識を並行して定着させる。

⑥ 今後の学習方針

Gitについては、基本コマンドの定着後、.gitignore・GitHubへのpush・リポジトリ管理へ進む。

その後、これまで開発したFastAPIのCRUDアプリケーションをGitHubで管理し、実際の成果物として整理する。

将来的なバックエンドエンジニアのインターン応募、さらにAI・ロボティクス分野への進路につなげるため、コードを書く能力と開発管理能力の両方を高める。

次回の最優先課題：Gitの自力再現と、CRUDの知識定着。

プログラミング学習レジュメ｜2026年10月22日

学習テーマ：Git・SQL・CRUDのノート整理と、FastAPI・Pydanticの理解

① 本日の学習目標

これまで学習したGit・PowerShell・SQL・CRUDの知識を整理し、資料を見なくてもコマンドや構文を思い出せるようにする。

ノートを縦半分に折り、左側に問題、右側に答えを書くことで、今後の検索練習に活用できる形式にする。

今回は新しい内容を進めるよりも、既習知識の定着を優先した。

② 本日の学習内容

1. Git・PowerShellのコマンド整理

Gitの基本コマンドに加え、PowerShellで使用するフォルダ操作も整理した。

PowerShell

* mkdir：フォルダを作成
* cd：フォルダを移動
* cd ..：1つ上のフォルダに戻る
* pwd：現在の場所を確認
* notepad：メモ帳でファイルを開く

Git

* git init：リポジトリを初期化
* git status：現在の状態を確認
* git diff：変更内容を確認
* git add：変更をステージング
* git commit：変更履歴を記録
* git log：過去の履歴を確認

単にコマンド名を覚えるのではなく、使用目的・書き方・操作順序を関連付けて覚える方針とした。

2. SQL・CRUDのノート整理

CRUDの4つの基本操作と、それぞれに対応するSQL・HTTPメソッドを整理した。

操作	SQL	HTTP
Create	INSERT INTO	POST
Read	SELECT	GET
Update	UPDATE	PUT
Delete	DELETE FROM	DELETE

特に、以前学習した複数テーブルの結合と条件付き検索を重点的に確認した。

cursor.execute(
    """
    SELECT s.id, s.name, sc.score
    FROM students AS s
    JOIN scores AS sc
    ON s.id = sc.student_id
    WHERE sc.score >= ?
    ORDER BY sc.score DESC
    """,
    (80,)
)
rows = cursor.fetchall()

SELECT・FROM・AS・JOIN・ON・WHERE・ORDER BYなどの意味を整理した。

また、?によるプレースホルダーや、Pythonから値を渡すタプルの役割についても復習した。

3. FastAPIのresponse_modelについて理解を深めた

以前使用した以下の記述について質問し、使い分けを確認した。

response_model=StudentResponse
response_model=list[StudentResponse]

StudentResponseは学生1件を返す場合、list[StudentResponse]は学生の一覧を返す場合に利用する。

また、response_modelはGETやPOSTだけでなく、PUT・DELETEでも利用できるが、返すデータの形式に合わせて指定する必要があると理解した。

4. CRUDとGitの今後の学習範囲を確認

CRUDの基本操作は一通り実装経験があるものの、自力で一連のAPIを構築する力はまだ定着途中であることを確認した。

Gitについても、現在のローカル操作に加えて、今後はGitHubとの連携、ブランチ管理、変更の取り消し、.gitignoreなどを学習する予定である。

5. Pydanticの復習を次回課題に追加

以前軽く学習したPydanticの内容を忘れていることに気づき、復習が必要と判断した。

今後の学習対象として、以下を追加した。

* BaseModelによるデータモデルの定義
* StudentCreateとStudentResponseの違い
* Field()による値の制限
* response_modelとの関係
* model_dump()による辞書への変換

Pydanticの解説と復習カードは用意したが、本日は時間が終了したため、ノートへの記入と復習問題は翌日に持ち越した。

③ 本日の進捗・評価

学習項目	状況
Gitのノート整理	完了
PowerShellのコマンド整理	完了
CRUD・SQLのノート整理	完了
response_modelの理解	説明を確認
Python・SQLiteのDB操作整理	次回以降
HTTPException・404処理	次回以降
FastAPIの構文整理	次回以降
Pydanticの復習	次回予定

良かった点

1. 知識の定着を意識した学習に切り替えられた

コマンドを繰り返し眺めるのではなく、答えを隠して思い出す形式のノート作成に取り組んだ。

2. SQLとFastAPIの関連性を整理できた

SQLの構文だけではなく、それぞれがCRUDのどの処理に対応するのかを整理した。

3. 自分で不足している知識を発見できた

response_modelの使い方やPydanticの記憶が曖昧になっていることに気づき、今後の復習課題として明確にできた。

改善すべき点

1. 自力想起の確認がまだ必要

本日はノート整理が中心だったため、実際に資料なしでコードを記述できるかは十分に検証できていない。

2. 個別知識をつなぐ練習が必要

SQL・PythonのDB関数・Pydantic・FastAPIを、それぞれ単体で理解するだけでなく、一連のCRUD処理として組み合わせる練習が必要である。

④ 本日の総合評価

学習到達段階：既習知識の体系的な整理を進めた段階。自力再現力は今後検証する。

本日はプログラムの実装を行っていないため、コードの記述能力そのものが向上したかは判断できない。

一方で、GitとSQLの基本事項をノートに整理し、今後の検索練習に使える復習資料を作成できた点は成果である。

知識を忘れることへの対策として、継続的に使える学習環境を整えた。

⑤ 次回の学習予定｜10月23日

第1部：Pydanticのノート整理

BaseModel・Field・StudentCreate・StudentResponse・response_modelなどをまとめる。

第2部：Pydanticの復習問題

用意済みの復習カードを使い、理解できた部分と忘れていた部分を確認する。

第3部：Python・SQLite・FastAPIの復習

時間があれば、DB接続・cursor.execute()・fetchone()・fetchall()・HTTPExceptionによる404処理などを整理する。

ノートの整理が終わり次第、短いコード記述問題へ移行する。

⑥ 今後の学習方針

Git・SQL・Python・Pydantic・FastAPIを個別に暗記するだけではなく、学生管理APIの作成という一つの目的に結び付けて理解する。

今後は以下の順番で学習を進める。

1. ノート整理による知識の体系化
2. 検索練習による記憶の定着
3. CRUDの自力実装
4. Gitによる変更履歴の管理
5. GitHubへの成果物公開

次回の最優先課題：Pydanticの復習と、SQL・FastAPIの自力再現力の強化。

プログラミング学習レジュメ｜2026年10月22日（第2セット）

学習テーマ：Python・SQLite・FastAPI・HTTPExceptionのノート整理

① 本日の学習目標

1セット目に整理したGit・PowerShell・SQL・CRUDの知識に加え、Pythonからデータベースを操作する方法や、FastAPIでAPIを構築するための基本構文を整理する。

ノートを縦半分に折り、左側に問題、右側に答えを書くことで、後日資料を見ずにコードを思い出せるようにする。

② 本日の学習内容

1. Python・SQLiteの基本操作

PythonからSQLiteのデータベースを操作するための構文を整理した。

主な学習内容：

* sqlite3.connect()：データベースへの接続
* conn.cursor()：カーソルの作成
* cursor.execute()：SQLの実行
* cursor.fetchone()：1行の取得
* cursor.fetchall()：複数行の取得
* cursor.lastrowid：直前にINSERTした行のID取得
* conn.commit()：変更の確定
* conn.close()：接続の終了
* return：関数から結果を返す

以前のCRUD実装で使用したコードを、役割ごとに整理した。

2. HTTPExceptionと404エラー処理

データベースに対象の学生が存在しない場合のエラー処理について整理した。

row = cursor.fetchone()
if row is None:
    conn.close()
    raise HTTPException(
        status_code=404,
        detail="Student not found"
    )

if row is Noneによる条件分岐、raiseによる例外の発生、HTTPExceptionの役割を復習した。

また、404エラーが対象データの不存在を表すことを確認した。

3. FastAPIの基本構文

CRUDとHTTPメソッドの関係を整理した。

* @app.post()：データの登録
* @app.get()：データの取得
* @app.put()：データの更新
* @app.delete()：データの削除

さらに、"/students/{student_id}"のようなパスパラメータや、student_id: intによる型指定についてもノートにまとめた。

FastAPIの関数がPythonのデータベース操作関数を呼び出し、結果をAPIのレスポンスとして返す仕組みを整理した。

4. response_modelの使い分け

以前学習した以下の記述について、理解を深めた。

response_model=StudentResponse
response_model=list[StudentResponse]

StudentResponseは学生1件の出力形式、list[StudentResponse]は学生情報の一覧の出力形式を指定する。

response_modelはGET・POSTだけでなく、PUT・DELETEにも指定できるが、実際に返すデータの形式に一致させる必要があることを確認した。

5. Pydanticの復習課題を追加

以前学習したPydanticの知識が曖昧になっていることを認識し、翌日の学習課題に追加した。

復習対象は以下の内容とする。

* BaseModel
* StudentCreate
* StudentResponse
* Field()
* response_model
* model_dump()

Pydanticについては解説と復習問題を確認する準備をしたが、時間の都合により本日のノート作成対象からは除外した。

③ 本日の進捗

学習項目	進捗
Git・PowerShell	第1セットで整理完了
CRUD・SQL	第1セットで整理完了
Python・SQLite	ノート整理完了
HTTPException・404処理	ノート整理完了
FastAPIの構文	ノート整理完了
response_modelの使い分け	解説を確認
Pydantic	翌日に持ち越し
CRUD自力記述演習	未実施

④ 本日の評価

評価：既習知識の体系化が進展。自力再現力は未検証。

本日は新しいプログラムの実装ではなく、これまでに学習した内容の復習と整理を中心に取り組んだ。

特に、SQLからPythonのデータベース操作、FastAPIのAPI処理まで、CRUDを構成する主要な要素を一通りノートにまとめることができた。

一方で、ノートにまとめた構文を資料なしで正確に書けるかは、まだ確認できていない。

今後はノートを繰り返し読み返すだけでなく、答えを隠して実際にコードを記述する検索練習を行う必要がある。

⑤ 次回の学習予定｜10月23日

第1部：Pydanticのノート整理

BaseModel・Field()・StudentCreate・StudentResponseなどの基本構文を整理する。

第2部：Pydanticの復習

用意済みの10問を使って、基本的な役割や構文を思い出せるか確認する。

第3部：CRUDの検索練習

時間があれば、SQL・Python・FastAPIのコードを自力で記述する練習を行う。

特に以下を重点的に確認する。

* SQLのUPDATE・DELETE
* cursor.execute()とプレースホルダー
* fetchone()・fetchall()
* HTTPException(status_code=404)
* FastAPIのデコレーターと関数定義

⑥ 今後の学習方針

CRUDの基本操作は一通り実装経験があり、ノート整理もPydanticを除いて完了した。

今後は知識のインプットからアウトプットへ徐々に比重を移し、資料を見ずに学生管理APIを構築できることを目指す。

その後は、Gitによるコードの履歴管理、GitHubへの公開、ブランチ操作などの学習へ進む。

次回の最優先課題：Pydanticの理解と、CRUDの自力記述能力の確認。

プログラミング学習レジュメ｜2026年10月23日

学習テーマ：Pydanticの基礎理解・モデル定義・FastAPIとの連携

① 本日の学習目標

前日にノート整理を終えたGit・SQL・Python・SQLite・FastAPIに続き、Pydanticの基礎知識を復習する。

特に、BaseModel・Field()・StudentCreate・StudentResponseの役割を理解し、入力モデルと出力モデルを自力で記述できるようになることを目標とした。

また、PydanticとFastAPIの連携を理解し、CRUDの総合演習に必要な基礎を固める。

② 本日の学習内容

1. Pydanticの役割の理解

Pydanticについて、最初はデータ型や条件を固定する仕組みという認識だったが、解説を通して理解を深めた。

Pydanticは、データの形式や条件を定義し、実際のデータがそれらの条件を満たしているか検証するライブラリである。

学生管理APIを例に、次の役割の違いを確認した。

* FastAPI：HTTPリクエストの受付とAPI処理
* Pydantic：データの型や条件の検証
* SQLite：データの保存・取得・更新・削除

また、入力値がPydanticの条件に違反した場合、通常は422エラーとなり、データベースへの登録処理に進まないことを理解した。

2. StudentCreateとStudentResponseの違い

学生登録用の入力モデルと、学生情報を返す出力モデルについて学習した。

from pydantic import BaseModel, Field
class StudentCreate(BaseModel):
    name: str
    score: int = Field(ge=0, le=100)
class StudentResponse(BaseModel):
    id: int
    name: str
    score: int

StudentCreateは登録時に必要な名前と点数を定義する。

StudentResponseは、登録後に生成される学生IDを含めた出力形式を定義する。

入力と出力で必要な項目が異なるため、モデルを分けて利用することを理解した。

3. Fieldによる入力条件の検証

Field(ge=0, le=100)の意味を確認した。

* ge=0：0以上
* le=100：100以下

検索練習ではge=1と記述してしまい、0点も許可する場合はge=0が必要であることを復習した。

構文自体は自力で再現できており、数値条件の確認が今後の課題となった。

4. FastAPIとPydanticの連携

以下のPOST処理について、それぞれの構文の役割を確認した。

@app.post(
    "/students",
    response_model=StudentResponse
)
def create_student(student: StudentCreate):
    return add_student(student.name, student.score)

主な確認内容：

* student: StudentCreate：入力データの形式を指定する
* response_model=StudentResponse：出力データの形式を指定する
* student.name：入力モデルから名前を取り出す
* student.score：入力モデルから点数を取り出す
* add_student()：取り出した値をDB登録用の関数へ渡す

最初はadd_student()の引数について、studentに値を入れる処理と誤解していた。

解説後は、studentから値を取り出して別の関数へ渡す処理であることを理解し、穴埋め問題に正解できた。

5. Pydanticの自力記述練習

StudentCreateを自力で記述した。

モデル名、BaseModelの継承、データ型、Field()の構文は正確だったが、点数の最小値を1と指定していたため修正した。

続いて、StudentResponseも自力で記述した。

必要な項目とデータ型は正確だったが、クラス内のインデントが不足していたため修正した。

最後に、FastAPIのPOST処理における入力モデルと出力モデルの穴埋め問題に取り組み、2問とも正解した。

6. SQL・CRUDの復習

Pydanticの練習後、SQLのUPDATEを復習する予定だったが、45分に達したため未実施となった。

次回はUPDATEの自力記述から再開する。

③ 本日の学習評価

学習項目	評価
Pydanticの役割	◎ 概念を理解
BaseModelの継承	◎ 自力記述成功
StudentCreate	◎ ほぼ正確に記述
StudentResponse	○ インデントに課題
Field()	○ 条件の数値に注意
入力・出力モデルの使い分け	◎ 正解
student.name・student.score	◎ 修正後に自力回答
FastAPIとの連携	◎ 穴埋め2問正解
SQLのUPDATE	次回に持ち越し
CRUD総合演習	未実施

④ 改善が確認できた点

1. Pydanticの役割を具体的に理解できた

学習開始時点ではPydanticの目的が曖昧だったが、データ検証の具体例を通して、FastAPIやSQLiteとの役割の違いを理解できた。

2. 入力モデルと出力モデルを区別できた

StudentCreateとStudentResponseについて、両者の用途を正確に回答できた。

また、FastAPIのresponse_modelにどちらを指定するべきかも正しく判断できた。

3. モデル定義を自力で書くことができた

単なる選択問題だけでなく、class StudentCreate(BaseModel):などのコードを自力で記述できた。

これは前日のノート整理から、実際のアウトプットへ学習を進められた成果である。

⑤ 今後の課題

1. コードの細部の正確性

ge=0とge=1の違いや、Pythonのインデントなど、細部のミスを減らす必要がある。

2. FastAPIとDB関数の連携

入力モデルの属性を取り出し、Python関数に渡す処理について理解は進んだが、今後は実際に一連の処理を自力で記述する練習が必要である。

3. CRUD全体の自力再現

Pydanticの短い問題では正解できたものの、SQL・SQLite・FastAPIを組み合わせた完全なCRUD処理については、まだ自力記述能力を確認できていない。

⑥ 本日の総合評価

学習到達段階：Pydanticの基礎概念を理解し、モデル定義とFastAPI連携の短いコードを再現できる段階。

今回の学習では、Pydanticの意味を覚えるだけでなく、具体的な入力データと出力データを使い、なぜモデルを分ける必要があるのかを理解できた。

また、コード記述問題にも概ね正確に回答できており、理解とアウトプットの両面で進歩が確認できた。

ただし、独立した短い問題での成果であるため、実際のAPI全体を自力で実装できるかは今後の総合演習で評価する必要がある。

⑦ 次回の学習予定｜10月24日

第1部：Pydanticの短時間復習（5分）

StudentCreate・StudentResponse・Field()・response_modelの役割と構文を確認する。

第2部：SQL・CRUDの検索練習（20分）

前回途中で終了したUPDATEのSQL記述から再開する。

特に、UPDATE・SET・WHERE、プレースホルダーとPythonの引数の対応を重点的に練習する。

第3部：Python・FastAPIの検索練習（15分）

cursor.execute()・fetchone()・fetchall()・HTTPException・FastAPIの関数定義について復習する。

第4部：Gitの検索練習（5分）

基本コマンドを資料なしで思い出し、忘却を防ぐ。

⑧ 今後の学習方針

Pydanticの基礎復習が進んだため、次回以降はSQL・Python・FastAPIのCRUD検索練習に重点を移す。

個別の構文を覚えるだけでなく、入力データの検証からデータベース操作、APIレスポンスまでを一連の処理として理解する。

最終的には、学生管理APIを資料に頼らず自力で実装し、Gitで変更履歴を管理してGitHubに公開できる状態を目指す。

次回の最優先課題：SQLのUPDATEの自力記述と、CRUD全体の知識定着。

プログラミング学習レジュメ｜2026年10月24日

学習テーマ：Pydantic・SQL・CRUD・FastAPI・Gitの検索練習

① 本日の学習目標

前日に復習したPydanticの知識を定着させるとともに、SQL・Python・FastAPIを組み合わせたCRUDの自力記述能力を強化する。

特に、SQLのUPDATE・DELETE、プレースホルダー、404エラー処理、FastAPIのDELETEルーティングを重点的に練習する。

最後にGitの基本コマンドを復習し、継続的な記憶の定着を図る。

② 本日の学習内容

1. Pydanticの検索練習

StudentCreateとStudentResponseの役割について回答した。

* StudentCreate：入力データの形式を定義する
* StudentResponse：出力データの形式を定義する

役割の違いは正しく回答できた。

続いて、StudentCreateを自力で記述した。

from pydantic import BaseModel, Field
class StudentCreate(BaseModel):
    name: str
    score: int = Field(ge=0, le=100)

最初の回答ではclassを忘れ、Field()の書き方にも誤りがあった。

再挑戦ではclassやge・leを正しく書けたが、Field()の配置とインデントに課題が残った。

学習成果：入力・出力の役割は理解しているが、モデル定義の構文には反復練習が必要。

2. SQL UPDATEの復習

学生の点数を更新するSQLについて、自力記述を行った。

UPDATE scores
SET score = ?
WHERE student_id = ?;

scoresテーブルとstudent_idの指定は正しく回答できたが、SET score = ?の比較・代入部分を書き忘れた。

その後、PythonからSQLに値を渡す問題に取り組んだ。

cursor.execute(
    """
    UPDATE scores
    SET score = ?
    WHERE student_id = ?
    """,
    (90, 5)
)

学生IDが5の学生を90点に更新する場合、(90, 5)と渡すことを正しく回答できた。

プレースホルダーの順番については、以前より理解が定着していることを確認した。

3. conn.commit()の復習

SQLのUPDATE実行後に、変更を確定するコードを問われた。

conn.commit()

ノーヒントで正解した。

SQLiteの変更を確定するための基本操作を正確に思い出せている。

4. SQL DELETEの復習

学生IDを指定して点数データを削除するSQLを記述した。

DELETE FROM scores
WHERE student_id = ?;

テーブル名とWHERE条件の両方を正しく回答できた。

また、cursor.execute()に渡す引数として、1要素のタプル(5,)も自力で回答した。

5. HTTPException・404エラー処理

データベースに対象の学生が存在しない場合の処理を復習した。

row = cursor.fetchone()
if row is None:
    raise HTTPException(
        status_code=404,
        detail="Student not found"
    )

検索練習では以下の3項目をすべて正しく回答した。

* fetchone()：検索結果を1行取得
* None：対象データが存在しないことを判定
* 404：対象が見つからない場合のHTTPステータスコード

404エラー処理に必要な基本知識は、正確に思い出せている。

6. DELETE関数の総合記述

学生IDを指定し、scoresとstudentsの両テーブルからデータを削除する処理を自力記述した。

以下のSQLが正しい構文である。

cursor.execute(
    "DELETE FROM scores WHERE student_id = ?",
    (student_id,)
)
cursor.execute(
    "DELETE FROM students WHERE id = ?",
    (student_id,)
)
conn.commit()
conn.close()
return {"delete_id": student_id}

最初の回答では以下の誤りがあった。

* scoresテーブルの条件をscoreとしてしまった
* studentsテーブルの条件をnameとしてしまった
* cursor.execute()のスペルと引数の位置を間違えた
* 定義していないname・scoreをreturnで返そうとした

特に、scores.student_idとstudents.idの違いを再確認した。

一方、conn.commit()とconn.close()は正しく自力記述できていた。

7. FastAPIのDELETE処理

PythonのDB関数をFastAPIから呼び出す練習を行った。

@app.delete("/students/{student_id}")
def remove_student(student_id: int):
    return delete_student(student_id)

deleteとdelete_studentの2か所を正しく回答できた。

HTTPメソッドとDB操作関数をつなげる基本構造は理解できている。

8. Gitコマンドの検索練習

最後にGitの基本コマンドについて3問の検索練習を行った。

結果：3問中2問正解、1問部分正解。

* git status：正解
* git add hello.py：正解
* git log --oneline：gitを書き忘れた

過去の履歴を確認する役割は理解しているため、今後はコマンド全体を正確に書けるようにする。

③ 本日の学習評価

学習項目	評価
Pydanticの役割	◎
Pydanticモデルの自力記述	△
SQL UPDATE	○
プレースホルダーの順序	◎
conn.commit()	◎
SQL DELETEの単体問題	◎
fetchone()・404処理	◎
DELETE関数の総合記述	△
FastAPIのDELETE	◎
Git基本コマンド	○

④ 改善が確認できた点

1. SQLのプレースホルダーの理解が進んだ

UPDATEの値の順番を、ノーヒントで正しく回答できた。

2. CRUDの個別構文が定着してきた

DELETE FROM・fetchone()・conn.commit()・conn.close()などの構文を正確に思い出せた。

3. FastAPIとDB関数の関係を理解できている

DELETEルーティングからdelete_student()を呼び出すコードを正しく回答できた。

4. Gitの基本コマンドを継続して復習できた

git statusとgit add hello.pyを正しく回答できた。

⑤ 今後の課題

1. SQLのWHERE条件を正確に区別する

studentsテーブルではid、scoresテーブルではstudent_idを使用する。

対象テーブルの列構造を確認し、誤って点数や名前を条件に指定しないようにする。

2. Pythonの関数呼び出しを正確に書く

cursor.execute()のスペル、括弧、タプルを渡す位置を重点的に復習する。

3. Pydanticの構文を安定させる

class、インデント、Field()の配置について反復する。

4. CRUD全体の自力記述能力を強化する

個別の穴埋め問題では正解できているが、複数の処理を一続きで書く場合には誤りが増える。

今後は、SQL単体からDB関数、FastAPIまで段階的に組み合わせる練習を増やす。

⑥ 本日の総合評価

学習到達段階：個別構文の理解・想起は改善しているが、CRUDの総合的な自力実装は定着途中。

Pydantic・SQL・Python・FastAPI・Gitを横断して復習し、現在の理解度を確認できた。

特に、プレースホルダーの順番、トランザクションの確定、404エラー処理、FastAPIのDELETEルーティングでは正確な回答ができた。

一方、DELETE関数全体を自力で記述した際には、WHERE句やPython構文、返却値に複数の誤りが見られた。

このことから、今後は個別知識を覚えるだけではなく、実際の処理の流れに沿ってコードを組み立てる練習が必要である。

⑦ 次回の学習予定｜10月25日

第1部：前日の弱点復習（10分）

Pydanticのモデル定義、SQLのUPDATE、students.idとscores.student_idの使い分けを確認する。

第2部：DELETE関数の再実装（20分）

学生の存在確認、404エラー、2つのDELETE文、commit()、close()、returnを一続きで記述する。

最初は一部ヒントを使用し、徐々にヒントを減らす。

第3部：FastAPI・Gitの検索練習（15分）

FastAPIのGET・POST・PUT・DELETEの関数定義を復習し、Gitの基本コマンドも確認する。

⑧ 今後の学習方針

今後は短い穴埋め問題から、実際の処理を組み立てる総合演習へ段階的に移行する。

特に、学生管理APIのCRUDをSQL・Python・Pydantic・FastAPIまで一貫して自力実装できることを中期目標とする。

その後、Gitによる変更履歴の管理とGitHubへの公開を進め、バックエンド開発の成果物として完成させる。

次回の最優先課題：DELETE関数の自力再現と、SQLのWHERE条件の正確な理解。

プログラミング学習レジュメ｜2026年10月25日

学習テーマ：CRUD弱点復習・GitHub連携・push / clone / pullの実践

① 本日の学習目標

これまで学習してきたCRUDの弱点を復習しながら、Gitのローカル操作からGitHubとの連携へ進む。

特に、

* DELETE処理のWHERE条件
* 404エラー処理
* PythonのDB関数
* .gitignore
* GitHubリモート設定
* git push
* git clone
* git pull

を実際に操作しながら理解することを目標とした。

⸻

② CRUD・DELETE処理の復習

studentsとscoresの列名の使い分け

DELETE処理では、テーブルによって学生IDを表す列名が異なることを再確認した。

scores

DELETE FROM scores
WHERE student_id = ?;

students

DELETE FROM students
WHERE id = ?;

最初はstudentsテーブルにもstudent_idを使用してしまったため修正した。

重要な区別は以下。

* students.id：学生自身のID
* scores.student_id：どの学生の点数かを示すID

Pythonから値を渡す

cursor.execute(
    "DELETE FROM scores WHERE student_id = ?",
    (student_id,)
)

student_idという変数自体は正しく思い出せたが、1要素タプルに必要なカンマを忘れた。

(student_id,)

という形を再確認した。

commit・close・return

以下はノーヒントで正しく記述できた。

conn.commit()
conn.close()
return {"delete_id": student_id}

前回より、DELETE処理後の保存・接続終了・返却値の理解は安定してきた。

⸻

③ 404エラー処理

学生が存在しない場合の処理を復習した。

row = cursor.fetchone()
if row is None:
    conn.close()
    raise HTTPException(
        status_code=404,
        detail="Student not found"
    )

検索練習では、

* None
* HTTPException
* 404

をすべてノーヒントで正解できた。

404エラー処理については比較的安定している。

⸻

④ DELETE関数の自力記述

Jupyter Notebookで、学生の存在確認から404エラーまでを自力で記述した。

最初は以下のミスがあった。

* cursorのスペルミス
* SQLのWHEREを書き忘れた
* cursor.execute()の閉じ括弧が不足

修正後は以下の処理を正しく記述・実行できた。

def delete_student(student_id: int):
    conn = sqlite3.connect("students.db")
    cursor = conn.cursor()
    cursor.execute(
        "SELECT id FROM students WHERE id = ?",
        (student_id,)
    )
    row = cursor.fetchone()
    if row is None:
        conn.close()
        raise HTTPException(
            status_code=404,
            detail="Student not found"
        )

Jupyter上で関数定義もエラーなく実行できた。

ただし、学生が存在する場合の実際のDELETE処理までは今回完成させていないため、次回以降に再確認する。

⸻

Git・GitHub学習

⑤ .gitignore を新しく学習

Jupyterが自動生成する、

.ipynb_checkpoints/

をGitの管理対象から除外するために、.gitignoreを作成した。

.gitignoreには以下を記述した。

.ipynb_checkpoints/

git statusで確認し、.ipynb_checkpoints/が表示されなくなったことを確認した。

.gitignoreの意味

Gitで追跡・管理しないファイルやフォルダを指定する除外リスト。

新しいファイルを指定するものではなく、Gitに「これは無視してよい」と伝える設定ファイルである。

⸻

⑥ .gitignore をcommit

以下を実践した。

git add .gitignore

途中、

git add.ignore

や、

git add .ignore

と入力してしまったが、最終的に正しいファイル名とスペースの位置を確認した。

その後、

git commit -m "Add .gitignore"

を実行し、3回目のcommitに成功した。

⸻

⑦ GitHubとのリモート接続

新しくGitHub上にPrivateリポジトリ、

git-practice

を作成した。

新しく学習したコマンド

接続先の確認

git remote -v

GitHubの接続先を登録

git remote add origin URL

登録済みURLを変更

git remote set-url origin URL

最初はhttp://で登録したため、https://へ修正した。

⸻

⑧ 初めてのgit push

PC側のGit履歴をGitHubへ送信した。

git push -u origin master

最初はmasterのスペルを間違えたが、修正後にpush成功。

PowerShell上で、

master -> master

と表示され、GitHub側に、

* hello.py
* .gitignore
* commit履歴

が反映されたことを確認した。

pushの意味

PC → GitHubへ、commitした変更履歴を送る操作。

初回に-uで追跡先を設定したため、その後は通常、

git push

だけでも送信できる。

⸻

⑨ 2回目のpush

hello.pyに、

print("GitHub push practice")

を追加した。

その後、

git diff hello.py
git add hello.py
git commit -m hello.py
git push -u origin master

を実行した。

commit自体は成功したが、-mの後ろはファイル名ではなくcommitの説明文を書くことを再確認した。

より適切な例：

git commit -m "Practice GitHub push"

2回目のpushも正常に成功した。

⸻

GitHub → PC方向の学習

⑩ git clone

GitHub上のgit-practiceを、別フォルダとしてPCへ取得した。

git clone https://github.com/mesopotamiaano/git-practice.git git-practice-clone

新しく、

git-practice-clone

というフォルダが作成された。

dirで確認すると、

* hello.py
* .gitignore

が取得されていた。

さらに、

git log --oneline

を実行すると、過去のcommit履歴も取得されていることを確認した。

cloneの意味

まだPCにないGitHubリポジトリを、ファイルとGit履歴ごと最初に丸ごと取得する。

⸻

⑪ git pull

GitHub上でhello.pyを直接編集し、

print("Git pull practice")

を追加してcommitした。

その後、PC側のgit-practice-cloneで、

git pull

を実行した。

PowerShell上で、

Fast-forward

と表示され、GitHub側の最新変更がPC側へ取り込まれた。

メモ帳でも、

print("Git pull practice")

が追加されていることを確認した。

pullの意味

すでにPCに存在するリポジトリを、GitHub側の最新状態に更新する。

⸻

⑫ cloneとpullの使い分け

検索練習では両方正解できた。

* 新しいPCなどで初めてGitHubから取得する → git clone
* すでにPCにあるものを最新にする → git pull

今日の重要な方向関係

push
PC → GitHub
clone
GitHub → PC
最初に丸ごと取得
pull
GitHub → PC
既存のリポジトリを最新化

⸻

⑬ 本日の学習評価

学習項目	評価
students.id / scores.student_id	△ 要反復
1要素タプル (student_id,)	△
commit / close / return	◎
404エラー処理	◎
DELETE関数の存在確認部分	○
.gitignore	◎
git remote -v	○
git remote add origin	○
git remote set-url	○
初回push	◎
2回目push	◎
git clone	◎
git pull	◎
clone / pullの使い分け	◎

⸻

⑭ 改善が確認できた点

1. Gitの操作範囲が大きく広がった

これまでの、

status → diff → add → commit → log

というローカル操作から、

remote → push → clone → pull

というGitHubとの連携まで進んだ。

2. GitHubとの双方向操作を経験した

PCからGitHubへ送るpushだけでなく、GitHubからPCへ取得するcloneとpullも実際に操作できた。

3. CRUDの404処理が安定してきた

fetchone()・None・HTTPException・404はノーヒントで正しく回答できた。

⸻

⑮ 今後の課題

CRUD

* students.idとscores.student_idの区別
* (student_id,)のカンマ
* cursor.execute()の括弧・スペル
* DELETE関数全体の自力再現

Git

* コマンドのスペルを正確にする
* git commit -mのメッセージの意味を定着させる
* push / clone / pullをノートなしで自力再現する

⸻

⑯ 次回の学習予定

まず、10月25日に新しく学習したGitコマンドについてノート整理を行う。

重点項目：

* .gitignore
* git remote -v
* git remote add origin
* git remote set-url
* git push
* git clone
* git pull

その後、検索練習で役割と操作順序を確認する。

Gitの基本が安定してきたら、

* git branch
* git switch
* git merge

などのブランチ操作へ進む。

CRUDについては、DELETE関数の続きを含め、SQL → Python → FastAPIをつなげる総合演習を継続する。

⸻

⑰ 本日の総合評価

学習到達段階：Gitのローカル管理からGitHubとの双方向連携まで進んだ段階。

10月25日は、Git学習において大きな進展があった。

PC上で変更履歴を管理するだけでなく、GitHubへのpush、GitHubからのclone・pullまで一通り実践できた。

特に、

push＝PC→GitHub

clone＝GitHub→PCへ初回取得

pull＝GitHub→既存PCを最新化

という基本的な方向関係を理解できた。

一方で、CRUDではDELETE関数全体を正確に自力記述する力がまだ定着途中である。

今後は、Gitの新規学習を進めながら、CRUDの検索練習と総合実装も並行して継続する。

次回の最優先課題：今日新しく学んだGit操作のノート整理と検索練習、DELETE関数の自力再現。

プログラミング学習レジュメ｜2026年10月26日

学習テーマ：Git検索練習・CRUD DELETE復習・Gitブランチ管理

① 本日の学習目標

前日に学習したGit・GitHubの操作を復習し、CRUDのDELETE処理における構文の弱点を改善する。

さらに、Gitの新しい機能であるブランチ管理を学習し、コードの派生・切り替え・統合まで実践する。

② Git・GitHubの検索練習

最初に、前日学習したGitコマンドをノーヒントで回答した。

第1回：3問中3問正解

* git push：PCからGitHubへ変更を送信
* git clone：GitHubから初めてリポジトリを取得
* git pull：GitHubの最新変更を既存のPC側へ取り込む

3つのコマンドを正確に回答できた。

第2回：2問中1問正解

GitHubの接続先を確認する問題では、git remote -v と答えるべきところを git status と回答した。

また、.gitignore の役割については「除外する」と正しく回答できた。

課題：Gitコマンドの役割を混同せず、状況に合わせて選べるようにする。

③ CRUD・DELETE処理の復習

学生IDを指定して、scoresとstudentsの両テーブルからデータを削除するコードを自力記述した。

正しいSQLとPython

cursor.execute(
    "DELETE FROM scores WHERE student_id = ?",
    (student_id,)
)
cursor.execute(
    "DELETE FROM students WHERE id = ?",
    (student_id,)
)
conn.commit()
conn.close()
return {"delete_id": student_id}

今回の回答では次の点に誤りがあった。

* studentsのWHERE条件にstudent_idを使用した
* cursor.execute()の閉じ括弧を早く書いてしまった
* DELETE後に不要なfetchone()を使用した
* returnの辞書キーに引用符が不足していた

一方、DELETE FROMの基本構文やconn.commit()、conn.close()は正確に回答できた。

最も重要な復習事項

cursor.execute(SQL文, 値のタプル)

SQL文とタプルは、同じexecute()の括弧内に記述する。

再練習では、SQL文とタプルの間に必要なカンマを正しく回答できた。

現状：DELETEの個別構文はある程度理解しているが、関数全体の自力記述は未定着。

④ 新規学習：Gitブランチ

ブランチは、既存のコードから派生して別の開発を進めるための仕組みである。

新しく学習したコマンド

コマンド	役割
git branch	ブランチ一覧と現在のブランチを確認
git switch -c feature-search	新しいブランチを作成して切り替える
git switch master	masterへ切り替える
git merge feature-search	feature-searchの変更を現在のブランチへ統合

ブランチの作成

PowerShellで以下を実行した。

git switch -c feature-search

最初は-cの後にブランチ名を書き忘れたが、修正して作成に成功した。

続いて、

git branch

を実行し、

* feature-search
  master

という表示を確認した。

*は現在作業しているブランチを示す。

⑤ feature-searchでコードを変更

新しく作成したfeature-searchブランチで、hello.pyに次のコードを追加した。

print("Feature search practice")

その後、

git add hello.py
git commit -m "Add feature search practice"

を実行した。

途中でgit addのファイル名指定を忘れ、commitのコマンドも思い出せなかったが、修正後は正常にcommitできた。

commit ID：****df47840

この時点では、追加した5行目はfeature-searchブランチにだけ記録されていた。

⑥ masterへの切り替え

次に、

git switch master

を実行した。

hello.pyを開くと、先ほど追加した5行目がなくなり、元の4行に戻っていた。

これにより、ブランチを切り替えると、そのブランチに記録されたコードの状態へ切り替わることを確認できた。

⑦ git mergeによる統合

masterに戻った状態で、

git merge feature-search

を実行した。

PowerShellには以下が表示された。

Fast-forward
hello.py | 1 +
1 file changed, 1 insertion(+)

その後、hello.pyを開き、masterにも5行目が追加されていることを確認した。

今回のmergeはFast-forwardだったため、新しいmerge commitを作らずにmasterを進めることができた。

ブランチ操作の流れ

master
  ↓
git switch -c feature-search
  ↓
feature-searchでコードを変更
  ↓
git add → git commit
  ↓
git switch master
  ↓
git merge feature-search
  ↓
masterに変更が統合される

⑧ GitHubへの反映

最後に、統合した変更をGitHubへ送信した。

検索練習ではgit remote -vと誤答したが、正しいコマンドを確認した。

git push

実行後、以下が表示された。

fcec481..df47840  master -> master

これにより、GitHubのmasterにも変更が送信された。

ブランチの作成からGitHubへの反映まで、一連の操作に成功した。

⑨ 本日の学習評価

学習項目	評価
push / clone / pullの役割	◎
git remote -vの想起	△
.gitignoreの役割	○
SQL DELETE	○
cursor.execute()の自力記述	△
git branch	◎
git switch -c	◎
git switch master	◎
git merge	◎
GitHubへのpush	◎

※ Gitの新しいコマンドは実行に成功したが、手順を見ずに再現できるかは次回確認する。

⑩ 本日の成果と課題

成果

1. Gitのブランチという新しい概念を理解した。
2. ブランチの作成・切り替え・統合を実践できた。
3. 異なるブランチではコードの状態が変わることを確認できた。
4. mergeした変更をGitHubへ送信できた。
5. push・clone・pullの用途をノーヒントで正確に回答できた。

今後の課題

1. Gitコマンドを状況に応じて正確に思い出す。
2. git remote -vとgit statusを区別する。
3. git addのファイル名を忘れない。
4. cursor.execute()の括弧とカンマの位置を定着させる。
5. DELETE関数を存在確認・404処理・削除・返却まで自力で完成させる。

⑪ 次回の学習予定

第1部：Git検索練習（10分）

新しく学んだbranch・switch・mergeを中心に復習し、以前のGitコマンドも交えて出題する。

第2部：CRUD総合演習（25分）

DELETE関数をSQL・Python・404エラー処理まで一続きで自力記述する。

特にcursor.execute()とWHERE句を重点的に練習する。

第3部：Gitと学習内容の整理（10分）

Gitコマンドの使い分けを確認し、学習ノートに新しい操作と流れを記録する。

⑫ 本日の総合評価

学習到達段階：Gitのブランチ操作と統合を実践できた段階。

10月26日は、Git・GitHub学習で新しい段階に進んだ。

これまでのファイル管理やpush・pullに加え、ブランチによる独立した開発とmergeによる統合まで経験できた。

一方で、Gitコマンドの自力想起とCRUDの複数行コードには課題が残っている。

今後は新しい操作を増やすだけでなく、既習内容の検索練習と自力実装を継続し、実務で使用できる知識として定着させる。

次回の最優先課題：branch・switch・mergeの自力再現と、DELETE関数の完成。

プログラミング学習レジュメ｜2026年10月27日

学習テーマ：Git検索練習・CRUD DELETE総合演習・Pydantic/FastAPI復習

① 本日の学習目標

前日に学習したGitコマンドの記憶定着を確認し、これまで苦戦していたCRUDのDELETE関数を自力で完成させる。

さらに、Pydanticの入力・出力モデルとFastAPIの関係を復習し、API開発の基礎知識を定着させる。

本日は新しいGit操作には進まず、既習内容の復習と自力記述を優先した。

② Git・GitHub検索練習

前日に学習したブランチ操作を中心に、3問の検索練習を実施した。

問題	自分の回答	評価
ブランチ一覧の確認	git branch	◎ 正解
feature-searchをmasterへ統合	git merge	△ 部分正解
GitHubの接続先確認	git remote-v URL	△ 部分正解

結果：1問正解・2問部分正解。

正しいコマンドは以下のとおり。

git branch
git merge feature-search
git remote -v

今回の課題は、コマンドの用途はある程度思い出せていても、引数やスペースを含めた正確な記述が不安定なこと。

特にgit mergeの後には統合対象のブランチ名が必要であり、git remote -vにはURLを指定する必要がない。

今後の課題：Gitコマンドをノーヒントで最後まで正確に書く。

⸻

③ CRUD・DELETE関数の検索練習

前日まで苦戦していたDELETE関数を、処理ごとに分割して自力記述した。

問題①：学生の存在確認

学生IDを指定し、studentsテーブルから学生を検索するコードを記述した。

cursor.execute(
    "SELECT id FROM students WHERE id = ?",
    (student_id,)
)
row = cursor.fetchone()

評価：ほぼ正解。

SELECT、WHERE、プレースホルダー、タプル、fetchone()を正しく使用できた。

なお、実際のPython文字列の途中に改行を入れないよう注意が必要。

問題②：404エラー処理

学生が存在しなかった場合の処理を記述した。

if row is None:
    conn.close()
    raise HTTPException(
        status_code=404,
        detail="Student not found"
    )

最初の回答ではstatus_code404と記述し、=を忘れていた。

それ以外の条件分岐、接続終了、例外処理は正しく記述できた。

評価：ほぼ正解。

問題③：DELETE処理

2つのテーブルから学生データを削除するSQLを自力で記述した。

cursor.execute(
    "DELETE FROM scores WHERE student_id = ?",
    (student_id,)
)
cursor.execute(
    "DELETE FROM students WHERE id = ?",
    (student_id,)
)

評価：完全正解。

前日まで間違えていた次の項目をすべて正しく書けた。

* scores.student_idとstudents.idの使い分け
* SQL文とタプルの間のカンマ
* (student_id,)の書き方
* cursor.execute()の括弧の位置
* scoresから先に削除する順序

特に、括弧とカンマの誤りがなくなったことは重要な改善点。

問題④：commit・close・return

conn.commit()
conn.close()
return {"delete_id": student_id}

評価：完全正解。

変更の確定、接続終了、削除IDの返却を正しい順番で記述できた。

⸻

④ DELETE関数の総合実装

分割して練習した処理を、Jupyter Notebook上で一つの関数として記述した。

完成したコード

def delete_student(student_id: int):
    conn = sqlite3.connect("students.db")
    cursor = conn.cursor()
    cursor.execute(
        "SELECT id FROM students WHERE id = ?",
        (student_id,)
    )
    row = cursor.fetchone()
    if row is None:
        conn.close()
        raise HTTPException(
            status_code=404,
            detail="Student not found"
        )
    cursor.execute(
        "DELETE FROM scores WHERE student_id = ?",
        (student_id,)
    )
    cursor.execute(
        "DELETE FROM students WHERE id = ?",
        (student_id,)
    )
    conn.commit()
    conn.close()
    return {"delete_id": student_id}

※ sqlite3とHTTPExceptionは事前にインポートされている想定。

総合演習で発生したミス

初回のコードでは次の2点を修正した。

1. DBファイル名をstudent.dbと記述していたため、students.dbへ修正
2. 返却する辞書のキーをselete_idと記述していたため、delete_idへ修正

修正後、Jupyterでセルを実行し、エラーが発生しないことを確認した。

実行状況

* 関数の自力記述：完了
* 指摘されたコードの修正：完了
* Jupyterでの関数定義：成功
* 実際の学生データ削除テスト：未実施
* 削除後のデータベース確認：未実施

現状：DELETE関数のコードは一通り完成。実際の削除動作は次回以降に検証する。

関数を定義しただけではデータベースの削除処理は実行されないため、実動作まで成功したとはまだ判断しない。

⸻

⑤ Pydanticの復習

問題①：入力モデルと出力モデル

class StudentCreate(BaseModel):
    name: str
    score: int
class StudentResponse(BaseModel):
    id: int
    name: str
    score: int

回答：

* StudentCreate：入力
* StudentResponse：出力

結果：2問とも正解。

StudentCreateはAPIが受け取るデータを定義・検証し、StudentResponseはAPIが返すデータの形式を定義・検証する。

問題②：Fieldの条件

score: int = Field(ge=1, le=100)

問題	回答	評価
ge=1	1以上	◎
le=100	100以下	◎
score=120	エラー	◎

結果：3問とも正解。

Fieldによる数値制限の意味は定着している。

FastAPIで不正なリクエストデータが送信された場合、通常はHTTP 422エラーとなる。

⸻

⑥ FastAPIの復習

以下のコードについて、入力モデルと出力モデルの役割を説明した。

@app.post(
    "/students",
    response_model=StudentResponse
)
def create_student(student: StudentCreate):
    ...

① student: StudentCreate

回答：「studentの名前と点数」

評価：ほぼ正解。

より正確には、APIが受け取るstudentのデータ形式をStudentCreateで指定する。

これにより、入力データの型や条件を検証できる。

② response_model=StudentResponse

回答：「FastAPIからのデータを出力、検証、定義」

評価：正解。

APIのレスポンス形式を指定し、出力データの検証や整形に使用される。

現状：Pydanticの入力・出力モデルの役割は理解できている。

⸻

⑦ 本日の学習評価

学習項目	評価
Gitのコマンド選択・記述	○
Gitの引数・オプションの正確性	△
SELECT・fetchone	◎
HTTPExceptionによる404処理	○
DELETE文の自力記述	◎
cursor.executeの括弧・カンマ	◎
commit・close・return	◎
DELETE関数の総合記述	◎
DELETE関数の実動作確認	未実施
Pydanticの入力・出力	◎
Fieldの数値制限	◎
FastAPIのresponse_model	◎

※ ◎は今回の演習での正答・成功を意味する。実務レベルの習熟や長期記憶への定着を保証するものではない。

⑧ 本日の成果

1. 前日まで苦戦していたcursor.execute()の括弧・カンマを正確に記述できた。
2. SELECTによる存在確認から404処理、DELETE、commit、returnまでつなげられた。
3. DELETE関数をJupyterで一通り自力記述した。
4. コードの修正後、関数定義をエラーなく実行できた。
5. Pydanticの入力・出力モデル、Fieldの数値条件を正確に説明できた。
6. FastAPIのresponse_modelの役割を理解できていることを確認した。

⑨ 今後の課題

優先度：高

① DELETE関数の実動作確認

テスト用の学生データを使用して削除処理を実行し、データが正しく削除されたか確認する。

存在しない学生IDを指定した際の404処理も検証する。

② Gitコマンドの検索練習

特に次のコマンドを復習する。

git branch
git switch master
git merge feature-search
git remote -v
git push

用途だけでなく、引数・オプションを含めて自力で記述する。

優先度：中

③ CRUD全体の総合演習

POST・GET・PUT・DELETEを組み合わせ、データの作成から削除までの一連の流れを実装する。

④ FastAPI・Pydanticのコード記述

用語の理解だけでなく、BaseModelによるモデル定義とFastAPIのエンドポイントを自力で書く練習を進める。

⸻

⑩ 次回の学習予定

次のセットを実施する場合、Git・GitHubの新規学習へ進む。

第2セット：GitHubのPull Request（45分）

* Gitブランチの短い検索練習
* 新しい開発ブランチの作成
* コード変更・commit
* 開発ブランチをGitHubへpush
* GitHub上でPull Requestを作成
* 変更内容を確認し、mergeする

余力があれば、別セットでCRUDの実動作テストと総合実装にも取り組む。

⑪ 本日の総合評価

学習到達段階：CRUDのDELETE関数を、一通り自力で記述できる段階。

10月27日は、新しい知識を増やすよりも、既習内容を自分の力で再現する練習に重点を置いた。

特にDELETE処理については、前日まで繰り返していたSQLの引数指定や括弧の誤りが改善され、関数全体を組み立てられるようになった。

一方で、Gitコマンドの正確な想起にはまだ課題がある。また、DELETE関数は定義まで成功したものの、実際の削除テストは未実施である。

次の目標は、CRUDの動作検証を完了させることと、GitHubのPull Requestを学習すること。

プログラミング学習レジュメ｜2026年10月28日

学習テーマ：Git・GitHubの復習、ノート整理、Pull Requestの新規学習

① 本日の学習目標

これまで学習したGit・GitHubのコマンドをノートに整理し、検索練習で記憶への定着を確認する。

さらに、GitHubのPull Request（PR）を新しく学習し、ブランチでの開発からGitHub上での統合まで実践する。

本日はGit・GitHubに集中し、Python・SQL・FastAPIの実装練習は行わなかった。

⸻

② Gitコマンドのノート整理

以前のノートはgit log --onelineまで記録していたため、その続きから整理した。

GitHub連携・リモート操作

コマンド・設定	役割
.gitignore	Gitで追跡しないファイルを指定する設定
git remote -v	登録済みの接続先URLを確認
git remote add origin URL	GitHubの接続先を登録
git remote set-url origin URL	接続先URLを変更
git push -u origin master	初回push・追跡先設定
git push	GitHubに変更を送信
git clone URL	リポジトリを複製
git pull	リモートの変更を取得・統合

ブランチ操作

コマンド	役割
git branch	ブランチ一覧を確認
git switch -c feature-search	ブランチを作成して切り替え
git switch master	masterへ切り替え
git merge feature-search	別ブランチの変更を統合

以前学んだ内容のうち、未記入だった部分をノートにまとめた。

また、git log --onlineではなく、正しくはgit log --onelineであることを確認した。

⸻

③ Git検索練習

ノートを閉じて、コマンドを自力で思い出す練習を実施した。

問題①：ブランチの統合

質問：feature-searchの変更をmasterへ統合するコマンドは？

自分の回答：

git merge

正解：

git merge feature-search

評価：部分正解

git mergeの役割は思い出せたが、統合対象のブランチ名が抜けていた。

問題②：GitHub接続先の確認

質問：登録済みのGitHub接続先を確認するコマンドは？

自分の回答：

git branch

正解：

git remote -v

評価：不正解

git branchはブランチ一覧を確認するコマンドであり、GitHubの接続先を確認するコマンドではない。

検索練習の課題

コマンドの意味を説明されれば理解できるが、自力で選択すると混同することがある。

特に、コマンド名だけでなく、必要な引数やオプションまで正確に記述する練習が必要。

⸻

④ 新規学習：GitHubのPull Request

Pull Requestとは

Pull Request（PR）は、別ブランチで変更したコードを確認・レビューしてもらい、元のブランチへの統合を提案するGitHubの機能。

Gitのmergeとは役割が異なる。

操作	役割
git add	commitする変更を準備
git commit	変更を履歴として記録
git push	GitHubへ送信
Pull Request	変更内容の確認・レビュー・統合の提案
Merge	変更を実際に統合

Pull Requestについて、「git addと同じように中間段階の役割なのか」と質問した。

その理解はおおむね正しく、特に次の違いが重要。

* addはcommit前の準備
* Pull Requestはmerge前の確認・提案

会社の開発では、開発者がPull Requestを作成し、別のエンジニアがコードをレビューしてから統合することがある。

今回は個人リポジトリで、自分自身が変更内容を確認して統合した。

⸻

⑤ 新規ブランチでの開発

作業場所：

C:\Users\81903\git-practice-clone

最初にgit statusを実行し、masterにいることと、未コミットの変更がないことを確認した。

その後、新しいブランチを作成した。

git switch -c feature-practice

実行結果：

Switched to a new branch 'feature-practice'

コードの変更

hello.pyを開き、6行目に以下を追加した。

print("Pull Request practice")

変更後、次のコマンドで差分を確認した。

git diff hello.py

結果として、追加したコードが緑色の+付きで表示された。

git diffは、コードの変更箇所を確認するためのコマンド。

⸻

⑥ git add・git commitの復習

git add

質問：変更したhello.pyをcommitする準備に登録するには？

自分の回答：

git pull

正解：

git add hello.py

評価：不正解

git pullとgit addを混同した。

その後、正しいコマンドを実行し、git statusで以下を確認した。

Changes to be committed:
    modified: hello.py

これにより、ステージングが成功した。

git commit

質問：メッセージを「Add pull request practice」にしてcommitするには？

自分の回答：

git commit -m hello.py

正解：

git commit -m "Add pull request practice"

評価：部分正解

git commit -mまでは思い出せたが、ファイル名とcommitメッセージを混同した。

正しいコマンドを実行し、commitに成功した。

[feature-practice a7c857b] Add pull request practice
1 file changed, 1 insertion(+)

commit ID：a7c857b

今回の重要事項：

* git add hello.py：ファイル名を指定
* git commit -m "..."：変更内容を説明するメッセージを指定

⸻

⑦ GitHubへのブランチ送信

新しいブランチをGitHubに送るため、次のコマンドを実行した。

git push -u origin feature-practice

実行結果：

[new branch] feature-practice -> feature-practice

さらに、GitHub側のブランチとの追跡関係が設定された。

学習したこと

-uは今後のpush先を設定するためのオプション。

一度設定したブランチでは、通常は次回からgit pushだけで変更を送信できる。

この時点では、GitHub上にfeature-practiceが作成されたが、masterには統合されていない。

⸻

⑧ 初めてのPull Requestを作成

GitHubのPR作成画面を開き、次の内容を確認した。

統合先： master

変更元： feature-practice

PRタイトル：

Add pull request practice

説明文：

hello.py に Pull Request の練習用コードを1行追加しました。

「Create pull request」をクリックし、Pull Requestの作成に成功した。

Pull Request番号：#1

変更内容の確認

GitHubの「Files changed」タブを開き、次の変更が表示されることを確認した。

+print("Pull Request practice")

変更されたファイルはhello.pyの1つで、追加したコードは1行だった。

これにより、Pull Request上でコードの差分を確認する方法を学んだ。

⸻

⑨ GitHub上でのmerge

Pull Requestには以下の表示があった。

No conflicts with base branch
Merging can be performed automatically.

これは、統合先との競合がなく、自動的に統合できる状態であることを意味する。

その後、「Merge pull request」を押し、最終確認画面で「Confirm merge」を実行した。

結果：

Pull request successfully merged and closed

GitHub上でMergedと表示され、masterへの統合に成功した。

merge commit ID：5e75a5e

これで初めてのPull Requestの作成・確認・統合を完了した。

⸻

⑩ PC側への変更反映

GitHub上のmasterは更新されたが、PC側のmasterは自動更新されない。

そこで、以下を実行した。

git switch master
git pull

実行結果：

Updating df47840..5e75a5e
Fast-forward
hello.py | 1 +
1 file changed, 1 insertion(+)

最後に、

notepad hello.py

でファイルを開き、6行目に次のコードがあることを確認した。

print("Pull Request practice")

GitHub上のmasterとPC側のmasterの両方に変更を反映できた。

⸻

⑪ 本日の学習評価

学習項目	評価
Gitコマンドのノート整理	◎
git mergeの自力記述	△
git remote -vの自力想起	△
git addの自力想起	△
git commitの自力記述	△
新規ブランチ作成	◎
git diffによる差分確認	◎
git add・commitの実行	◎
新規ブランチのpush	◎
Pull Requestの作成	◎
Files changedの確認	◎
GitHub上でのmerge	◎
git pullによるPC側の更新	◎

※ ◎は今回の演習における操作成功を意味する。ノーヒントで再現できるかは次回確認する。

⸻

⑫ 本日の成果と課題

成果

1. Git・GitHubの未記入コマンドをノートに整理した。
2. Pull Requestの目的とmergeとの違いを理解した。
3. 新しいブランチでコードを変更・commitできた。
4. 新規ブランチをGitHubへpushできた。
5. 初めてPull Requestを作成した。
6. GitHub上でコードの変更差分を確認した。
7. Pull Requestをmergeし、masterに変更を統合できた。
8. GitHubの変更をPCへ取り込み、動作の流れを最後まで確認できた。

課題

最優先：Gitコマンドの自力想起

特に次の使い分けを定着させる。

git add      → commitの準備
git commit   → 変更を履歴に記録
git push     → GitHubへ送信
git pull     → GitHubから変更を取り込む
git merge    → ブランチの統合
git remote -v → 接続先の確認

また、git mergeの後にはブランチ名、git commit -mの後にはメッセージを書くことを忘れないようにする。

⑬ 次回の学習予定

第1優先：Git検索練習

実際の開発場面を提示し、必要なコマンドをノーヒントで回答する。

コマンドの名前だけでなく、ファイル名・ブランチ名・オプションまで含めて記述する。

第2優先：CRUDの動作確認

10月27日に完成させたDELETE関数について、テスト用データで実際の削除処理を検証する。

存在しない学生IDを指定した場合の404エラーも確認する。

第3優先：GitHubとCRUDの連携

今後は、Python・FastAPIのコードをGitで管理する実践にも進む。

単独のGit操作から、実際の開発プロジェクトで使うGit・GitHubへ発展させる。

⸻

⑭ 本日の総合評価

学習到達段階：GitHubのPull Requestを使った基本的な開発フローを、一通り実践できた段階。

10月28日は、これまで学習してきたGitのコマンドを組み合わせ、GitHub上でのPull Request作成から統合まで成功した。

特に、ブランチで変更したコードをGitHubへ送信し、PRで差分を確認してからmasterへ統合する一連の流れを実際に経験できたことは重要な成果である。

一方で、操作を説明されれば実行できるものの、コマンドを自力で選択・記述する能力はまだ十分に定着していない。

今後は新しいGit機能を増やすだけでなく、既習コマンドの反復とPython・FastAPIへの応用を重視する。

次回の最優先目標：Gitコマンドの自力再現と、CRUD DELETE関数の実動作確認。

プログラミング学習レジュメ｜2026年10月29日

学習テーマ：Git・GitHub検索練習、SQLiteデータベース調査、DELETE関数の動作テスト準備

① 本日の学習目標

前日までに学習したGitコマンドをノーヒントで思い出せるか確認する。

また、10月27日に自力で作成したdelete_student()関数について、実際にデータを削除できるか検証するための安全なテスト環境を準備する。

本日は既習内容の定着と、データベースの調査・検証を重視した。

⸻

② Git・GitHub検索練習

実際の開発場面を想定し、4問のコマンド記述問題に取り組んだ。

問題	自分の回答	評価
変更をcommitする準備	git add hello.py	◎
変更をメッセージ付きで記録	git commit -m "Add student search"	◎
feature-searchをmasterに統合	git merge feature-search	◎
GitHubの接続先を確認	思い出せず	×

結果：4問中3問正解。

今回の成果

10月28日には以下の間違いがあった。

* git addとgit pullを混同
* git commit -mの後にファイル名を記述
* git mergeの後のブランチ名を忘れる

今回は3つとも、ノーヒントで正確に記述できた。

継続課題

GitHubの接続先確認コマンドは思い出せなかった。

git remote -v

remoteはリモート接続先を表し、-vで登録されているURLなどの情報を表示する。

今後も検索練習で繰り返し確認する。

⸻

③ DELETE関数の確認

10月27日に作成したdelete_student()をJupyter Notebookで開いた。

関数の構成は次のとおり。

1. SQLiteデータベースへ接続
2. SELECTで学生の存在確認
3. 存在しない場合は404エラー
4. scoresテーブルから削除
5. studentsテーブルから削除
6. commit・close・return

これまでに関数の定義は成功しているが、実際の削除処理は未実施。

今回は既存データを誤って削除しないよう、まずDBファイルを調査した。

⸻

④ データベースの存在確認

新しくPython標準ライブラリのpathlibを使用した。

from pathlib import Path
print(Path.cwd())
print(Path("students.db").exists())

発生した間違い

最初は次のように記述した。

from path import Path

その結果、ModuleNotFoundErrorが発生した。

正しくは、

from pathlib import Path

である。

また、データベース名をstudent.dbと記述していたため、students.dbとの違いを調査することになった。

作業フォルダ

C:\Users\81903

DBの存在確認結果

student.db: True
students.db: True

両方のファイルが存在していることが判明した。

ただし、Trueはファイルの存在を示すだけで、正しいテーブルやデータが含まれているとは限らない。

⸻

⑤ DB内のテーブルを調査

SQLiteのsqlite_masterを利用して、各DBに含まれるテーブルを確認した。

import sqlite3
for db in ["student.db", "students.db"]:
    conn = sqlite3.connect(
        f"file:{db}?mode=ro",
        uri=True
    )
    tables = conn.execute(
        "SELECT name FROM sqlite_master WHERE type='table'"
    ).fetchall()
    print(db, tables)
    conn.close()

実行結果

student.db []
students.db [('students',), ('scores',)]

判明したこと

student.db

テーブルが存在しない。

students.db

studentsとscoresの2つのテーブルが存在する。

そのため、以前作成したDELETE関数が参照しているstudents.dbが、今回の学生管理用データベースであると確認できた。

⸻

⑥ テスト用データベースの作成

既存のstudents.dbを直接変更せず、コピーを作って動作を検証する方針とした。

新しくshutilを利用した。

import shutil
from pathlib import Path
test_db = Path("students_test.db")
if not test_db.exists():
    shutil.copy2("students.db", test_db)
    print("テスト用DB作成成功")
else:
    print("テスト用DBは既に存在します")

実行結果

テスト用DB作成成功

students_test.dbの作成に成功。

これにより、元のデータベースを変更せずに削除処理を検証するための環境を用意できた。

⸻

⑦ テーブル構造の確認

新しくPRAGMA table_info()を使用し、コピーしたデータベースの列名とデータ型を調査した。

conn = sqlite3.connect(
    "file:students_test.db?mode=ro",
    uri=True
)
print(conn.execute(
    "PRAGMA table_info(students)"
).fetchall())
print(conn.execute(
    "PRAGMA table_info(scores)"
).fetchall())
conn.close()

studentsテーブル

列名	型	特徴
id	INTEGER	主キー
name	TEXT	NULL不可

scoresテーブル

列名	型	特徴
student_id	INTEGER	主キー
score	INTEGER	NULL不可

これにより、DELETE関数で使用している次の列名が正しいことを確認できた。

DELETE FROM scores WHERE student_id = ?;
DELETE FROM students WHERE id = ?;

⸻

⑧ 新しく登場したPython・SQLiteの知識

本日は以下の用語を初めて学習した。

用語	意味	学習優先度
PRAGMA	SQLiteの設定・テーブル構造などを調査	低
shutil	ファイルのコピー・移動などに使用	低
mode=ro	データベースを読み取り専用で開く	中
Path	ファイルの場所・存在などを扱う	中
sqlite_master	SQLiteのテーブルなどの定義情報を参照	低

現段階の学習方針

これらの用語は、今すぐ構文を完全暗記する必要はない。

役割を理解し、必要になったときに調べて使用できればよい。

優先すべきなのは、既習のPython・SQL・FastAPIを使ってCRUDを自力実装できるようになること。

そのため、これらの新しい用語は当面、検索練習の対象にはしない。

⸻

⑨ 本日の学習評価

学習項目	評価
git addの自力記述	◎
git commitの自力記述	◎
git mergeの自力記述	◎
git remote -vの自力想起	×
pathlibの使用	○（修正あり）
DBファイルの存在確認	◎
SQLiteのテーブル調査	◎
テスト用DBの作成	◎
PRAGMAによる構造確認	◎
DELETE関数の実動作	未実施
404エラーの実動作	未実施

※ データベース調査の◎は、手順に従って操作を成功させた評価であり、新しい構文を自力で再現できる段階という意味ではない。

⸻

⑩ 本日の成果

1. Git検索練習で4問中3問正解した。
2. 前日間違えていたgit add・commit・mergeを正確に思い出せた。
3. 2つのDBファイルの存在を確認した。
4. 本来使用しているDBがstudents.dbであると特定した。
5. students_test.dbのコピーを作成した。
6. students・scoresのテーブル構造を確認した。
7. データベースを安全に調査する方法を経験した。

⑪ 残った課題

① DELETE関数の実動作テスト

テスト用DBは準備できたが、DELETE関数の接続先を変更して実行するところまでは進まなかった。

② Gitコマンドの記憶定着

git remote -vは引き続き思い出せなかった。

その他のコマンドも、一度正解しただけで完全に定着したとは判断せず、定期的に復習する。

③ FastAPIの実装練習

今日はデータベース調査が中心となったため、FastAPIのエンドポイントを実際に書く練習は行わなかった。

⸻

⑫ 次回の学習予定

第1部：DELETE関数をテスト用DBに接続

現在の関数は次のDBを参照している。

conn = sqlite3.connect("students.db")

テスト用に以下へ変更する。

conn = sqlite3.connect("students_test.db")

その後、Jupyterでセルを再実行し、関数を再定義する。

第2部：テストデータの登録

テスト用DBに練習用の学生と点数を登録する。

既存の学生データと重複しないIDを使用する。

第3部：DELETE・404の動作検証

登録したテスト学生を削除し、次の3点を確認する。

1. {"delete_id": ...}が返ること
2. students・scoresの両方から削除されていること
3. 存在しない学生IDの場合に404エラーが発生すること

第4部：FastAPI・Git復習

時間があれば、DELETE処理をFastAPIのエンドポイントと接続する練習に進む。

⸻

⑬ 本日の総合評価

学習到達段階：DELETE関数の動作検証に必要なデータベースの調査とテスト環境の準備が完了した段階。

10月29日は、Gitコマンドの自力想起が前日より改善した。

また、単にSQLを書くのではなく、実際のDBファイルの場所・構造を確認し、コピーを利用して安全に検証する流れを経験できた。

一方、DELETE処理そのものはまだ実行していないため、関数の動作が正しいかは未確認である。

新しく登場したPRAGMA・shutil・mode=roなどは、現時点では役割の理解にとどめ、暗記は優先しない。

次回の最優先目標：students_test.dbを使ったDELETE関数の動作確認と404エラーの検証。

プログラミング学習レジュメ｜2026年10月30日

学習テーマ：Git検索練習・SQLite DELETE関数の実動作確認・Jupyterデバッグ

① 本日の学習目標

前日に学習したGitコマンドをノーヒントで復習する。

その後、10月29日に準備したstudents_test.dbを使用し、以前自力で作成したdelete_student()関数を実際に動作させる。

特に以下を目標とした。

* DELETE関数の正常な実行
* students・scoresの削除結果確認
* 存在しない学生IDでの404処理確認
* 実際のエラーを調査・修正する経験を積む

⸻

② Git・GitHub検索練習

最初に、Gitコマンドをノートなしで思い出す練習を行った。

問題	自分の回答	評価
GitHubの接続先URLを確認	git remote -v	◎
GitHubからPCへ最新の変更を取り込む	git pull	◎

結果：2問中2問正解。

特にgit remote -vは、前日まで何度か思い出せなかったコマンドだったが、今回は正確に回答できた。

Gitコマンドの自力想起が改善している。

ただし、長期的な定着を判断するには今後も反復が必要。

⸻

③ DELETE関数をテスト用DBに接続

前日に作成したテスト用データベースを使用した。

DBファイル	役割
students.db	元の学生管理DB
students_test.db	動作確認用コピー
student.db	テーブルのない別DB

DELETE関数の接続先を次のように変更した。

conn = sqlite3.connect("students_test.db")

発生した問題

最初に修正していたセルが、以前完成させた関数とは異なる不完全なコードだった。

そのコードには関数定義・DELETEの順序・存在確認などに問題があった。

その後、正しいdelete_student()のセルを探し、テスト用DBへの接続に修正した。

学習事項：Jupyterでは、同じ名前の関数を複数回定義できるため、現在どの定義が有効なのか確認する必要がある。

⸻

④ テスト用学生データの登録

SQLiteのINSERT文を使い、テスト用DBに学生と点数を登録した。

使用した主なコード：

conn = sqlite3.connect("students_test.db")
cursor = conn.cursor()
cursor.execute(
    "INSERT INTO students (name) VALUES (?)",
    ("DELETE_TEST",)
)
test_id = cursor.lastrowid
cursor.execute(
    "INSERT INTO scores (student_id, score) VALUES (?, ?)",
    (test_id, 80)
)
conn.commit()
conn.close()

実行結果

最初に学生ID15が登録された。

その後、INSERTのセルを繰り返し実行したため、ID16・17・18も登録された。

この操作自体はテスト用DBで行っていたため、元の学生管理データには影響しない。

学習事項

cursor.lastrowidは、直前に追加した行のIDを取得するために使用する。

また、INSERTセルを再実行すると、新しい学生が追加されるため、関数の定義セルとデータ登録セルを区別する必要がある。

⸻

⑤ DELETE関数の実行と404エラー

最初に次のコードを実行した。

delete_student(test_id)

しかし、次のエラーが発生した。

NameError:
name 'HTTPException' is not defined

原因

FastAPIのHTTPExceptionがインポートされていなかった。

次のコードを実行し、解消した。

from fastapi import HTTPException

その後、DELETEを再実行したところ、

HTTPException: 404: Student not found

が発生した。

調査で分かったこと

データベースを直接SELECTすると、テスト学生は存在していた。

そのため、データがないのではなく、DELETE関数の現在の実行状態に問題がある可能性が高いと判断した。

⸻

⑥ SELECTによるデータの調査

テスト学生の存在を確認するため、読み取り専用接続でSQLを実行した。

conn = sqlite3.connect(
    "file:students_test.db?mode=ro",
    uri=True
)
print(conn.execute(
    "SELECT id, name FROM students WHERE id = 17"
).fetchone())
conn.close()

実行結果：

(17, 'DELETE_TEST')

学生ID17が存在することを確認できた。

また、ID15・16もSELECTで存在を確認した。

SQLのスペルミス

途中でSELECTをSELETEと記述し、SQLiteの構文エラーが発生した。

正しいスペルに修正して実行に成功した。

学習事項：エラーメッセージの内容と行番号を確認し、まず問題の発生箇所を特定する。

⸻

⑦ Jupyterの関数再定義

404エラーの調査中、Jupyterの実行番号が重要な手掛かりとなった。

エラー画面には古い関数定義の実行番号In[2]が表示されていた。

そこで、正しいDELETE関数のセルに戻り、Shift + Enterで再実行した。

新しい関数定義の実行番号は[32]となった。

古い関数定義が有効だったことが、404エラーの原因だった可能性が高い。

今回理解したこと

Jupyterでは、コードを画面上で修正しただけでは実行中の関数は更新されない。

変更した関数を使うには、その定義セルをもう一度実行する必要がある。

また、INSERTセルを誤って実行するとデータが増えるため、セルの内容を確認してから実行することが重要。

⸻

⑧ DELETE関数の実行成功

関数を再定義した後、テスト学生ID17で再実行した。

delete_student(17)

実行結果

{'delete_id': 17}

DELETE関数がエラーなく実行され、削除ID17を返すことに成功した。

関数内には次の処理が含まれている。

cursor.execute(
    "DELETE FROM scores WHERE student_id = ?",
    (student_id,)
)
cursor.execute(
    "DELETE FROM students WHERE id = ?",
    (student_id,)
)
conn.commit()
conn.close()
return {"delete_id": student_id}

正常な返却結果まで確認できた。

ただし、studentsとscoresの実際のレコード消失はまだ確認していない。

⸻

⑨ 現在の到達状況

検証項目	状態
テスト用DBの作成	完了
テスト学生の登録	完了
DELETE関数の修正	完了
HTTPExceptionのインポート	完了
Jupyterでの関数再定義	完了
delete_student(17)の実行	成功
{'delete_id': 17}の返却	成功
studentsテーブルの削除確認	未実施
scoresテーブルの削除確認	未実施
削除済みIDでの404確認	未実施

DELETE関数の正常な呼び出しには成功したが、テスト全体はまだ完了していない。

⸻

⑩ 本日の学習評価

学習内容	評価
git remote -vの自力想起	◎
git pullの自力想起	◎
INSERTによるテスト学生登録	◎（手順を参照）
lastrowidによるID取得	◎（手順を参照）
DELETE関数の接続先変更	○
HTTPExceptionエラーへの対応	○
SQLの構文エラー修正	○
Jupyterのセル操作	△
DELETE関数の実行	◎
削除データの検証	未実施

※ ◎は今回の操作や回答が成功したことを意味し、すべて自力で記述できることを示す評価ではない。

⸻

⑪ 本日の成果

1. Git検索練習で2問とも正解した。
2. テスト用の学生データを登録できた。
3. SQLiteのSELECTで特定の学生の存在を確認できた。
4. NameErrorと404エラーの原因を段階的に調査できた。
5. Jupyterで関数を再定義する重要性を学んだ。
6. DELETE関数を実際に動かし、削除IDを正しく返せた。

今回の最大の成果は、SQL文の記述練習から、実際のデータベースを使用した関数の動作確認へ進んだことである。

⸻

⑫ 今後の課題

優先度①：DELETEの完全な動作確認

学生ID17について、以下のSQLで本当に削除されているか確認する。

SELECT * FROM students WHERE id = 17;
SELECT * FROM scores WHERE student_id = 17;

どちらも結果が空であれば、両テーブルから削除できたことになる。

その後、削除済みのID17でもう一度DELETEを呼び出し、404エラーを確認する。

優先度②：Jupyterの操作

* 関数定義セルと実行セルを区別する
* 修正した関数は再実行する
* INSERTセルを不用意に複数回実行しない
* 実行番号とエラー表示を確認する

優先度③：CRUD・FastAPIの自力実装

今後は基本のDELETE処理だけでなく、POST・GET・PUT・DELETEを一つの学生管理APIとしてつなげる練習に進む。

SQL、DB関数、FastAPI、Pydanticの関係を理解し、自力記述の割合を増やす。

⸻

⑬ 新しい知識の暗記について

今回使用したmode=ro、PRAGMA、shutilなどは、現時点では構文の完全暗記を優先しない。

特に重視するのは次の内容。

自力記述を目指す： SELECT・INSERT・UPDATE・DELETE、WHERE、fetchone・fetchall、commit・close、HTTPException。

必要なときに調べて使う： PRAGMA、shutil、Path、mode=roなど。

新しい技術を増やしすぎるのではなく、基本的なCRUDを確実に実装できるようになることを優先する。

⸻

⑭ 次回の学習予定

第1部：Git・SQL検索練習（5〜10分）

直近で学習したGitコマンドやSQLの基本構文を復習する。

第2部：DELETE関数の検証完了（10〜15分）

students・scoresからID17が削除されたことを確認し、2回目のDELETEによる404エラーを検証する。

第3部：FastAPI実装練習（20〜25分）

DELETE関数とFastAPIのエンドポイントをつなぐ練習を行う。

時間が余ればPOST・GET・PUTの復習を取り入れる。

⸻

⑮ 本日の総合評価

学習到達段階：DELETE関数の実動作に成功し、デバッグと動作検証の基礎を経験した段階。

10月30日は、作成済みのDELETE関数を実際のSQLiteデータベースで動かすことに成功した。

途中でエラーが続いたものの、エラーメッセージを確認し、データベースの状態とJupyterの関数定義を調べながら問題を解決した。

今後は、コードがエラーなく動くことだけでなく、期待した結果がデータベースに反映されているかまで検証する習慣を身につける。

次回の最優先目標：ID17の削除確認と404テストを完了し、FastAPIの実装練習に戻ること。

プログラミング学習レジュメ｜2026年11月1日

学習テーマ：Python・SQL基礎復習／CRUD DELETE／検索練習

① 本日の学習目標

これまで学習してきたPython・SQL・CRUDの知識を、ノートを見ずに思い出す練習を行う。

本日はPCを使用できないため、スマートフォンで回答できる短い問題を中心とした。

新しい構文を学習するのではなく、既習内容の記憶定着を優先した。

② SELECT文の復習

前回、学生ID17のDELETE処理を実行したため、削除結果を調べるSQLを復習した。

SELECT *
FROM students
WHERE id = 17;

最初の穴埋め問題では、空欄に入る数字を尋ねられ、「id、17」と回答した。

正しくは17のみである。

SELECT * の意味

*（アスタリスク）は、すべての列を指定する記号。

SELECT * FROM students;

この場合、studentsテーブルのすべての列を取得する。

一方、

SELECT name FROM students;

であれば、name列だけを取得する。

今回、SELECT * の意味を忘れていたため、再確認した。

③ WHERE句の復習

次のSQLについて、取得するデータを説明した。

SELECT *
FROM scores
WHERE score >= 80;

自分の回答：

「80点以上のスコア」

評価：正解。

より正確には、scoresテーブルからscoreが80以上の行を探し、該当する行のすべての列を取得する。

重要事項

* WHERE：検索条件を指定
* >=：以上
* *：すべての列

④ DELETEと404エラーの復習

次のコードについて、404エラーが発生する理由を説明した。

row = cursor.fetchone()
if row is None:
    conn.close()
    raise HTTPException(
        status_code=404,
        detail="Student not found"
    )

質問：

一度削除した学生ID17を、もう一度削除しようとすると、なぜ404エラーになるのか。

自分の回答：

「いないから」

評価：正解。

処理の流れ

1. SELECTで学生ID17を検索する。
2. 削除済みなら該当する学生が存在しない。
3. fetchone()がNoneを返す。
4. if row is None:が成立する。
5. HTTPExceptionによって404エラーを発生させる。

ただし、実際に学生ID17が削除されているかは、本日まだ検証していない。

⑤ fetchoneとfetchallの違い

次の2つの違いについて検索練習を行った。

cursor.fetchone()
cursor.fetchall()

自分の回答

① fetchone：一行を取得

② fetchall：全てを取得

結果：2問とも正解。

正確な意味

メソッド	役割
fetchone()	検索結果から次の1行を取得する
fetchall()	残っている検索結果をすべて取得する

fetchone()は該当行がなければNoneを返す。

fetchall()は残りの行がなければ空のリスト[]を返す。

⑥ 本日の学習評価

学習項目	評価
SELECT文のWHERE条件	◎
SELECT * の意味	△ → 復習完了
>= の意味	◎
404エラーの理由	◎
fetchone()	◎
fetchall()	◎
DELETEの実動作確認	未実施

今回の評価は、短い検索練習での理解度を示すものであり、複数行のSQL・Pythonコードを自力で実装できることまでは保証しない。

⑦ 本日の成果

1. SQLのSELECT *がすべての列を取得する意味だと再確認した。
2. WHERE score >= 80の検索条件を正しく説明できた。
3. 削除済みデータに対して404エラーが発生する理由を理解していた。
4. fetchone()とfetchall()の違いを正しく回答できた。
5. PCを使わずに、スマホで基礎知識の検索練習を継続できた。

⑧ 今後の課題

優先度①：SELECT文の定着

SELECT *、列名指定、WHERE句を組み合わせた短い問題を継続する。

特に、コードを見て意味を説明するだけでなく、指定された条件からSQLを自力で書けるようにする。

優先度②：DELETE関数の最終検証

10月30日に実行したdelete_student(17)について、以下を確認する。

SELECT * FROM students WHERE id = 17;
SELECT * FROM scores WHERE student_id = 17;

両方とも検索結果が空であれば、両テーブルから削除されたことを確認できる。

その後、削除済みID17でDELETE関数を再実行し、404エラーになるか検証する。

優先度③：FastAPIの実装復習

DELETE関数の検証完了後、FastAPIのDELETEエンドポイントを自力で記述する練習へ戻る。

⑨ 次回の学習予定

第1部：Git・SQL検索練習（5〜10分）

既習内容から、少しずつ問題を変えて出題する。

第2部：DELETEの動作検証（10〜15分）

PCを使用できる場合、学生ID17の削除結果と404エラーを確認する。

第3部：FastAPI・Pydanticの復習（残り時間）

入力モデル・出力モデル、FastAPIのエンドポイント、CRUDとの接続を復習する。

PCを使えない場合は、スマホでのコード穴埋め・自力記述に切り替える。

⑩ 本日の総合評価

学習到達段階：SQLの検索条件、fetchone・fetchall、DELETEの404処理の基本的な意味を説明できる段階。

11月1日は10分間の短時間学習だったが、既習内容を思い出す練習を行い、理解できている部分と忘れている部分を確認した。

特にSELECT文のアスタリスクについて忘れていたため、今後の復習対象とする。

一方、fetchone・fetchallの違いや404エラーの基本的な仕組みは正しく説明できた。

次回の最優先目標：SELECT文の自力記述と、DELETE関数の最終動作検証。

11月2日｜Python・SQL・FastAPI・Git 学習レジュメ

① 今日の学習内容

今日は、SQLiteのDELETE処理が正しく動いているかを確認し、FastAPIから削除処理を呼び出すところまで進めた。

また、Pythonの関数・引数・returnの復習と、FastAPI・Python・SQLがどのようにつながっているのかを整理した。

今日の重要な課題は、コードの書き方だけでなく、プログラム全体の仕組みを理解すること。

⸻

② Pythonの関数・引数・return

関数の基本

def double(number):
    return number * 2
result = double(5)

* def：関数を定義する
* number：引数を受け取る変数
* double(5)：関数を呼び出し、5を渡す
* return：処理結果を呼び出し元に返す
* result：返された値を受け取る

この場合、result は 10 になる。

printとreturnの違い

def calculate():
    x = 5
    print(x * 3)
result = calculate()

画面には 15 が表示されるが、result には None が入る。

理由は、print() は表示する命令であり、関数の結果を返す命令ではないため。

def calculate():
    x = 5
    return x * 3

こちらの場合は、呼び出し元に 15 が返される。

覚えること：printは表示、returnは呼び出し元に値を返す。

また、* は掛け算、** は累乗を表す。

⸻

③ SQL・SQLiteの復習

SQLiteはデータベースを管理する仕組みであり、SQLはデータを操作するための言語。

SELECT（取得）

SELECT name
FROM students
WHERE id = 5;

ID5の学生の名前だけを取得する。

SELECT *
FROM students
WHERE id = 5;

* は全列を意味する。

今日の復習では、名前だけを取得する問題で * と回答したため、用途による使い分けを復習した。

DELETE（削除）

DELETE FROM scores
WHERE student_id = 17;
DELETE FROM students
WHERE id = 17;

学生17の点数情報と学生情報を削除する。

今回のデータ構造では、scores と students の2つのテーブルを扱っている。

Python側ではSQLを実行した後、conn.commit() で変更を確定する。

⸻

④ DELETE処理の動作確認

今回は元のデータを保護するため、students_test.db を使ってテストした。

削除できたか確認

import sqlite3
conn = sqlite3.connect("students_test.db")
print(conn.execute(
    "SELECT * FROM students WHERE id = 17"
).fetchall())
print(conn.execute(
    "SELECT * FROM scores WHERE student_id = 17"
).fetchall())
conn.close()

実行結果：

[]
[]

[] は検索結果が空であることを意味する。

つまり、学生17のデータが両方のテーブルから削除されていることを確認できた。

404エラーの確認

削除済みの学生17をもう一度削除しようとすると、404エラーになった。

これは正常な動作。

404は、要求されたデータが存在しないことを表すHTTPステータスコード。

⸻

⑤ FastAPIのDELETE処理

今日、自力で記述できたコード。

@app.delete("/students/{student_id}")
def delete_student_api(student_id: int):
    return delete_student(student_id)

それぞれの役割：

* @app.delete(...)：DELETEリクエストとURLを関数に対応させる
* def delete_student_api(...)：FastAPIから呼び出されるPython関数
* student_id: int：URLから学生IDを整数として受け取る
* delete_student(student_id)：データベース処理を担当する別の関数を呼び出す
* return：その関数の結果を呼び出し元へ返す

重要なのは、FastAPIの関数そのものがSQLでデータを削除しているわけではないということ。

FastAPI側の関数がDB処理用のPython関数を呼び出し、その関数がSQLを実行する。

⸻

⑥ FastAPIの動作テスト

今回は TestClient を使って、HTTPリクエストを再現した。

from fastapi.testclient import TestClient
client = TestClient(app)
response = client.delete("/students/17")
print(response.status_code)
print(response.json())

実行結果：

404
{"detail": "Student not found"}

すでに削除した学生を指定したため、404が返された。

これにより、FastAPI経由でも404エラーを正しく返せることを確認できた。

なお、FastAPI経由で存在する学生を削除する成功パターンは、まだ確認していない。

⸻

⑦ Webアプリが動く仕組み

今回、最も理解を深める必要がある部分。

処理の全体像

1. クライアント：学生18を削除したいと依頼する。
2. FastAPI：DELETEリクエストを受け取る。
3. PythonのDB関数：学生の存在確認などを行い、SQLを実行する。
4. SQL・SQLite：保存されているデータを実際に削除する。
5. return：処理結果を呼び出し元へ返し、最終的にクライアントへ応答する。

役割の整理：

技術	役割
FastAPI	外部からのリクエストの受付
Python	処理内容の制御
SQL	データの取得・登録・更新・削除
SQLite	データの保存・管理
Pydantic	入出力データの形式や値の検証
Git	コードの変更履歴の管理
GitHub	コードの共有・共同開発

現在作っているのは、一般利用者向けの画面ではなく、Webアプリの裏側にあるバックエンドAPI。

⸻

⑧ 新しいコードについて

今日の作業で使われた以下のコードは、主にデータベースの調査や安全な動作確認のためのもの。

* Path：ファイルの確認
* sqlite_master：テーブルの確認
* PRAGMA：テーブル構造の確認
* shutil.copy2()：ファイルのコピー
* mode=ro：読み取り専用で開く

これらは今すぐ暗記する必要はない。

優先して覚えるのは、Pythonの基本文法、CRUD、FastAPI、returnなど、アプリ開発の中心となる仕組み。

⸻

⑨ Git・GitHubの現在地

基本操作は一通り学習済み。

* git status：変更状況の確認
* git diff：変更内容の確認
* git add：変更をステージング
* git commit：変更履歴を記録
* git push：リモートへ送信
* git pull：リモートの変更を取り込む
* git branch：ブランチの確認
* git merge：変更を統合
* Pull Request：変更を提案・確認して統合する仕組み

今後はGitの基礎だけを繰り返すのではなく、Pythonの成果物をGitHubで管理しながら定着させる。

コンフリクト解決や変更の取り消しなどは、今後の学習課題。

⸻

⑩ 今日分かった弱点

個々のコードは覚え始めているが、それぞれがどのようにつながって動くのか、全体像の理解が十分ではない。

特に次の部分を強化する必要がある。

* Pythonの関数・引数・return
* PythonからSQLiteを操作する仕組み
* FastAPIがPythonの関数を呼び出す仕組み
* クライアントからデータベースまでの処理の流れ

コードを正しく書けたとしても、その意味を説明できなければ、理解が定着したとは判断しない。

⸻

⑪ 今後の学習方針

11月の目標

Python・SQL・SQLite・FastAPI・Pydanticの基礎を理解し直し、Git・GitHubを使った小規模な開発へ発展させる。

学習順序は以下のとおり。

1. Python基礎の復習
2. SQL・SQLiteの仕組みの理解
3. CRUDの自力実装
4. FastAPI・Pydanticとの接続
5. Git・GitHubでの成果物管理

新しい技術を増やすより、既習内容を組み合わせて自分で開発できる状態を目指す。

将来的な目標

2027年10月のEpistra長期インターン開始を目指し、バックエンド開発を基礎から実践まで身につける。

また、友達との共同開発では、趣味・価値観・スキルで人をつなぐ、クラン機能やランキングを備えたコミュニティアプリを構想している。

最初はプロフィール登録・検索・クラン作成などの基本機能から始め、学んだ技術を実際の成果物に応用していく。

長期的には、Hondaを本命としてAI・ロボティクス分野への就職を目指す。

⸻

⑫ 次回の学習

次回は新しい技術に進まず、まずPythonの関数・引数・returnを復習する。

その後、簡単なGET処理を題材に、Python・SQL・FastAPIのつながりを確認する。

学習の進め方は、仕組みの説明 → 動作確認 → 自分の言葉で説明 → 自力記述とする。

今日の結論

コードを書くことと、仕組みを理解することは別。

今後は、書き方の暗記だけでなく、なぜそのコードが必要で、実行すると何が起こるのかを理解しながら学習する。

11月は基礎の定着を優先し、最終的には自力で学生管理APIを組み立てられる状態を目指す。

11月3日｜Python・SQL・FastAPI・Git 学習レジュメ

① 今日の学習概要

今日は、Pythonの基礎からSQL・SQLite・FastAPI・Pydanticまでを復習し、Webアプリのバックエンドがどのような仕組みで動くのかを重点的に学習した。

友達と共同開発を構想しているマッチング・クランアプリを題材に、クランの登録・取得などの処理を考えた。

今日の重点目標

* Pythonの関数・引数・戻り値を理解する
* PythonとSQLiteの接続を理解する
* FastAPIとPydanticの役割を区別する
* データベースへの保存とクライアントへの返却を理解する
* Git・GitHubの基本操作を復習する

⸻

② Python｜関数・引数・return

関数の基本

def get_score(student_id):
    return 80
def show_score(student_id):
    score = get_score(student_id)
    return score + 10
result = show_score(3)

処理の流れ：

1. show_score(3) が呼び出される。
2. student_id に 3 が入る。
3. get_score(3) が呼び出される。
4. get_score() が 80 を返す。
5. score に 80 が入る。
6. score + 10 が計算される。
7. show_score() が 90 を返す。
8. result に 90 が入る。

重要な用語

用語	意味
def	関数を定義する
引数	関数に渡す値
変数	データを保持する名前
return	呼び出し元へ結果を返す
戻り値	関数から返される値
print()	画面などに値を表示する

重要：関数を定義することと、関数を呼び出すことは違う。

また、return は自分自身に値を返すのではなく、関数を呼び出した場所に値を返す。

⸻

③ Python｜辞書・変数・データ型

クラン情報を返す関数を学習した。

def create_clan(clan_id, name):
    return {
        "id": clan_id,
        "name": name
    }
result = create_clan(10, "読書クラブ")

結果：

{
    "id": 10,
    "name": "読書クラブ"
}

変数と型の違い

def create_clan(clan_id: int, name: str):

コード	意味
clan_id	IDを受け取る変数
int	整数型
name	名前を受け取る変数
str	文字列型
"読書クラブ"	文字列の値

辞書の基本

return {
    "name": name,
    "status": "created"
}

* "name"：辞書のキー
* name：変数
* "created"：固定の文字列

今日の重要な復習ポイント：str は文字列そのものではなく、文字列というデータ型を表す。

今日間違えた例

誤り：

return {"name": str}

正解：

return {"name": name}

str は型を表し、name は実際のクラン名を受け取る変数。

今後は、変数・データ型・文字列・辞書のキーを正確に区別する。

⸻

④ SQL｜CRUDの役割

SQLは、データベースに保存されている情報を操作するための言語。

SQL	役割	使用例
SELECT	取得	クラン情報を見る
INSERT	登録	新しいクランを作る
UPDATE	更新	クラン名を変更する
DELETE	削除	クランを削除する

INSERT

INSERT INTO clans (name)
VALUES ('AI研究会');

新しいクラン情報を登録する。

SELECT

SELECT name
FROM clans
WHERE id = 5;

ID5のクラン名を取得する。

新しく保存する場合はINSERT、保存済みのデータを取り出す場合はSELECT。

今日の検索練習では、この違いを正しく回答できた。

⸻

⑤ SQLite｜PythonからDBを操作する

クランを登録する関数

import sqlite3
def save_clan(name):
    conn = sqlite3.connect("clans.db")
    conn.execute(
        "INSERT INTO clans (name) VALUES (?)",
        (name,)
    )
    conn.commit()
    conn.close()
    return {"name": name}

※ clans テーブルが作成済みであることを前提とする。

処理の順番

1. connect()：SQLiteのデータベースに接続する。
2. execute()：SQLを実行する。
3. commit()：変更を確定する。
4. close()：DB接続を閉じる。
5. return：呼び出し元へ結果を返す。

SQLのプレースホルダー

name = "ゲーム制作部"
conn.execute(
    "INSERT INTO clans (name) VALUES (?)",
    (name,)
)

? は、SQLに値を渡す場所を表す。

今回は変数 name の値である "ゲーム制作部" が渡される。

(name,) は、1つの値を持つタプル。

プレースホルダーを使うことで、SQLインジェクションのリスクを抑えられる。

SELECTとfetchone()

cursor = conn.execute(
    "SELECT name FROM clans WHERE name = ?",
    ("ゲーム制作部",)
)
result = cursor.fetchone()

* SELECT：条件に合うデータを検索する。
* fetchone()：検索結果から1行を取得する。
* 該当データがなければ None になる。

今日の問題では、SELECT と fetchone() の役割を正しく説明できた。

⸻

⑥ DBへの保存とreturnの違い

今日、特に重要だった考え方。

conn.execute(
    "INSERT INTO clans (name) VALUES (?)",
    ("AI研究会",)
)
conn.commit()
return {"name": "AI研究会"}

それぞれの仕事は異なる。

処理	目的
INSERT	データを登録する
commit()	DBへの変更を確定する
return	結果を呼び出し元へ返す

returnを削除した場合

commit() が成功していれば、データは保存される。

しかし、関数に明示的な戻り値がないため、戻り値は None になる。

INSERT・commitがない場合

@app.post("/clans")
def create_clan_api():
    return {"message": "登録しました"}

このコードは登録完了というメッセージを返すだけで、データベースへの保存は行わない。

DBへの保存と、クライアントへの返却は別々の処理である。

この違いは今日の問題で正しく理解できた。

⸻

⑦ FastAPI｜APIの基本構造

FastAPIは、WebアプリのバックエンドでHTTPリクエストを受け付け、Pythonの処理を実行して結果を返すためのフレームワーク。

GET

@app.get("/clans/{clan_id}")
def get_clan_api(clan_id: int):
    clan = get_clan_from_db(clan_id)
    return clan

例えば、クライアントが次のリクエストを送る。

GET /clans/5

処理の順番：

1. FastAPIがリクエストを受け取る。
2. clan_id に 5 が入る。
3. get_clan_from_db(5) を呼び出す。
4. DBから取得した情報が clan に入る。
5. return clan で結果を返す。

関数の呼び出しとreturn

clan = get_clan_from_db(clan_id)
return clan

これは次のようにも書ける。

return get_clan_from_db(clan_id)

DB関数を呼び出す処理と、結果を返す処理を区別する。

return がない場合、FastAPIは通常、JSONの null を返す。

⸻

⑧ Pydantic｜入力データの検証

Pydanticは、受け取ったデータの項目や型を定義し、検証するために使う。

モデルの作成

from pydantic import BaseModel
class ClanCreate(BaseModel):
    name: str
    description: str
    members: int

各要素の役割

コード	役割
BaseModel	Pydanticモデルの基底クラス
ClanCreate	入力データの形式を定義したモデル
name	クラン名の項目
description	説明文の項目
members	人数の項目
str	文字列型
int	整数型

データの取り出し

data = ClanCreate(
    name="ゲーム制作部",
    description="みんなでゲームを作る",
    members=5
)

コード	結果
data.name	"ゲーム制作部"
data.description	"みんなでゲームを作る"
data.members	5

data.項目名 で、指定した項目の値を取り出せる。

data.int や data.str ではない。

型検証について

members: int

これは、members に整数を指定するという意味。

Pydanticは通常、変換可能な文字列などを整数に変換できるが、変換できなければ検証エラーになる。

⸻

⑨ FastAPI・Pydantic・SQLiteの接続

今日学習した内容を組み合わせると、次のようになる。

from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class ClanCreate(BaseModel):
    name: str
@app.post("/clans")
def create_clan_api(data: ClanCreate):
    return save_clan(data.name)

※ save_clan() はDBへの保存処理を行う別のPython関数。

各部分の役割

@app.post("/clans")

クラン登録用のPOSTリクエストを受け付ける。

def create_clan_api(data: ClanCreate):

* data：入力データを受け取る変数
* ClanCreate：Pydanticモデル

return save_clan(data.name)

* data.name：クラン名を取り出す
* save_clan()：DB処理を担当する関数を呼び出す
* return：その結果をクライアントへ返す

今日の自力記述での間違い

誤り：

def register_clan_api(date: ClanCreate)
    return save_clan(data.int)

正解：

def register_clan_api(data: ClanCreate):
    return save_clan(data.name)

修正点：

1. date と data のように変数名を混同しない。
2. def の末尾には : を付ける。
3. data.int ではなく、取り出したい項目名を書く。
4. return の行にはインデントを付ける。

⸻

⑩ 実際のWebアプリの処理全体

友達との共同開発を想定した、クラン登録の流れ。

① フロントエンド

利用者がクラン名を入力し、登録ボタンを押す。

↓

② FastAPI

POSTリクエストを受け取る。

↓

③ Pydantic

クラン名などの入力データを検証する。

↓

④ PythonのDB関数

save_clan() が呼び出される。

↓

⑤ SQL・SQLite

INSERT を実行して commit() で保存する。

↓

⑥ return

登録結果をFastAPI経由でクライアントへ返す。

この一連の流れが、バックエンド開発の基本となる。

⸻

⑪ 実践｜不具合の原因を考える

今日はコードの暗記だけでなく、実際のアプリで起こりそうな問題にも挑戦した。

問題1：クランを登録しても、アプリを開き直すと消えている

回答：

conn.commit() が抜けていないか確認する。

正解。

ただし、実際にはINSERTの実行状況や、接続先DBも確認する必要がある。

問題2：DBには登録されているのに、APIの登録結果が返らない

回答：

return がないため、クライアントへ結果を返せない。

正解。

DBの保存処理とAPIの返却処理を区別できていた。

今日の成果

この2問は、コードを暗記するだけではなく、処理の仕組みから原因を考える練習になった。

実際のバックエンド開発では、どの段階で問題が発生しているのかを切り分ける力が重要。

⸻

⑫ Git・GitHub復習

git commit

問題：

ステージングした変更を、Gitの履歴として記録するコマンドは？

回答：

git commit

正解。

一般的には、変更内容を説明するメッセージを付けて使う。

git commit -m "Add clan registration API"

Gitの基本的な流れ

git status
git add .
git commit -m "Add clan registration API"
git push

* git status：現在の変更状況を確認
* git add .：カレントディレクトリ以下の変更をステージング
* git commit：変更を履歴として記録
* git push：リモートリポジトリへ送信

今後は、GitHubで友達と共同開発しながら、ブランチ・Pull Request・mergeなどを実践する。

⸻

⑬ 今日の理解度評価

分野	評価	現状
Python関数・引数・return	○	読解は改善、自力記述は継続練習
辞書・変数・型	△〜○	型と値を混同することがある
SQLのCRUD	◎	各SQLの役割を理解
SQLiteの基本操作	○〜◎	connect・execute・commitを説明できた
FastAPIの処理の流れ	○	関数の呼び出しと返却を理解
Pydantic	△	モデル・変数・項目名の区別に課題
APIの自力記述	△	文法と変数名の修正が必要
不具合の原因調査	◎	commit・returnの不足を特定
Gitの基本操作	○	commitを正しく回答

※ 今日の問題への回答を基にした評価。PCでの実装・動作確認まで達成したという意味ではない。

⸻

⑭ 今後の課題と学習方針

最優先：Pydantic・変数・型の理解

特に以下のコードを正しく読み書きできるようにする。

class ClanCreate(BaseModel):
    name: str
@app.post("/clans")
def create_clan_api(data: ClanCreate):
    return save_clan(data.name)

覚えるポイント：

* ClanCreate：モデル
* data：変数
* name：項目名
* str：型
* data.name：項目の値を取り出す

次の目標：APIの自力実装

これまでの穴埋めや選択問題から、短いコードを自分で組み立てる練習へ進む。

さらにPCで実際に動作させ、入力・DBへの保存・返却結果を一つずつ確認する。

11月の学習方針

1. Python基礎を定着させる
2. SQL・SQLiteの処理を理解する
3. FastAPI・Pydanticを組み合わせる
4. CRUDを自力で実装する
5. Git・GitHubで成果物を管理する

理解が不十分なまま新しい技術を増やさず、既習内容を自分で説明・実装できることを優先する。

⸻

⑮ 将来の開発・キャリアへのつながり

現在はPython・SQL・FastAPIを中心にバックエンドを学習中。

友達との共同開発では、趣味・価値観・スキルで人をつなぐマッチング・コミュニティアプリを構想している。

今後、プロフィール管理、クラン作成、マッチング、ランキングなどを段階的に実装する予定。

さらに、pytestによる自動テスト、Docker、PostgreSQL、GitHubでの共同開発にも発展させる。

2027年10月のEpistra長期インターン開始を目指し、実践的なバックエンド開発経験を積む。

長期的にはHondaでのAI・ロボティクス分野への就職を目標とする。

⸻

⑯ 次回の学習内容

次回はPydanticとFastAPIの接続を重点的に復習する。

ただし、同じ穴埋めを繰り返すのではなく、次の順序で学習する。

1. 関数・変数・データ型の短い復習
2. Pydanticモデルを自分で定義
3. FastAPIのPOSTを自力記述
4. SQLiteへの保存処理を組み合わせる
5. PCで実行・動作確認
6. Gitで変更を記録

今日の結論

Pythonの関数、SQL、SQLite、FastAPI、Pydanticは、それぞれ別々の役割を持ちながら、一つのバックエンドを構成している。

今日の学習では、データベースへの保存とAPIからの結果の返却を区別できるようになり、不具合の原因についても正しく考えられた。

一方、Pydanticの変数・型・項目名や、APIを最初から自力で書く部分には課題が残った。

次回はこの弱点を強化し、コードを理解する段階から、自分で組み立てて動かす段階へ進む。

11/4
## ① VS Codeの基本操作

VS Codeは、Pythonなどのプログラムを作成・編集するためのエディタである。

Pythonのコードは、`main.py` のような拡張子 `.py` のファイルに記述する。

基本的な操作は、**コードを書く → 保存する → 実行する → 結果を確認する**という流れになる。

コードを書いたら `Ctrl + S` で保存し、ターミナルに `python main.py` と入力して実行する。

ターミナルはコマンドを実行する場所であり、PowerShellはWindowsで利用できるコマンド操作環境の一つである。

Pythonコードは基本的に `main.py` に記述し、PowerShellには実行コマンドを入力する。

## ② Pythonの辞書

辞書（dict）は、**キー（key）と値（value）をセットで管理するデータ型**である。

例えば、次のコードでは生徒の名前と点数を管理している。

```python
student = {"name": "Taro", "score": 85}
```

`name` と `score` がキーであり、`Taro` と `85` がそれぞれの値になる。

特定の値を取り出す場合は、`辞書名["キー"]` と記述する。

例えば、`student["score"]` と書くことで、点数の `85` を取得できる。

## ③ 条件分岐（if・elif・else）

条件分岐とは、**指定した条件が成立するかどうかによって、実行する処理を切り替える仕組み**である。

- `if`：最初の条件を判定する。
- `elif`：それまでの条件が成立しなかった場合に、別の条件を判定する。
- `else`：どの条件も成立しなかった場合に実行する。

例えば、次のコードでは80点以上なら合格、それ以外なら不合格と表示する。

```python
student = {"name": "Taro", "score": 85}

if student["score"] >= 80:
    print("合格")
else:
    print("不合格")
```

`>=` は「以上」を意味する比較演算子である。

また、Pythonでは `:` の後にインデント（字下げ）を使い、条件に対応する処理の範囲を示す。

点数を85点から65点に変更すると、条件が成立しなくなるため「不合格」が表示される。

## ④ エラーの原因と対処方法

今回発生したエラーの主な原因は、**PythonのコードとPowerShellのコマンドを混同したこと**である。

`print()` や `if`、`else` などのPythonコードをPowerShellに直接入力しても、通常はPythonとして実行されない。

そのため、Pythonの処理は `main.py` に記述し、ターミナルでは `python main.py` を実行する。

また、`"score" >= 80` と書くと、文字列と整数を比較することになりエラーが発生する。辞書の点数を比較する場合は `student["score"] >= 80` と記述する。

なお、ターミナルに `>>>` が表示されている場合はPythonの対話モードであり、`exit()` と入力すると終了できる。

## ⑤ 今後の学習への活用

今後は、外部モニターにChatGPT、ノートPCにVS Codeを表示して学習を進める。

ChatGPTで問題を確認し、VS Codeで自力でコードを書き、実行結果やエラーをChatGPTに貼り付けて答え合わせをする。

この方法によって、Pythonの基礎文法だけでなく、SQL・FastAPI・CRUD・Gitなどの実践的な開発操作にも慣れていく。

**重要なのは、コードを読むだけでなく、自分で書いて実行し、結果を確認すること**である。

# 11月5日｜Python基礎・VS Code実践 学習レジュメ

## ① 今日の学習概要

今日はVS Codeを使用し、Pythonの変数・データ型・関数・引数・returnの復習と実践を行った。

これまでJupyter Notebookで学習していた内容を、VS Codeで実際にコードを書いて実行する形式に移行した。

**今日の学習目標は、コードの書き方を覚えるだけでなく、実行すると何が起こるのかを理解すること。**

特に、関数の定義・呼び出し・戻り値の違いを重点的に確認した。

---

## ② 変数とデータ型の復習

### 実際にVS Codeで書いたコード

```python
name = "AI研究所"

print(name)
print(type(name))
```

実行結果：

```text
AI研究所
<class 'str'>
```

### それぞれの役割

| コード | 意味 |
|---|---|
| `name` | 変数名 |
| `=` | 値を代入する |
| `"AI研究所"` | 文字列の値 |
| `print(name)` | 変数の中身を表示する |
| `type(name)` | 変数のデータ型を調べる |
| `str` | 文字列型 |

### 重要な理解

変数はデータを保持するための名前であり、データ型は値の種類を表す。

例えば、

```python
age = 24
name = "AI研究所"
```

- `age`：変数名
- `24`：整数の値
- `int`：整数型
- `name`：変数名
- `"AI研究所"`：文字列の値
- `str`：文字列型

**`name` と `str` は役割が異なる。**

---

## ③ VS CodeでPythonを実行する方法

今日は `clan_practice.py` というPythonファイルを使用した。

### 実行手順

1. VS CodeでPythonコードを書く。
2. `Ctrl + S` でファイルを保存する。
3. PowerShellのターミナルを開く。
4. Pythonファイルを実行する。

```powershell
python clan_practice.py
```

### 今日発生した問題

最初はコードを書いて実行したものの、ターミナルに結果が表示されなかった。

その後、ファイルを保存して再実行することで、正常に結果を確認できた。

### 今後の注意点

**VS Codeの編集画面とPowerShellの役割を区別する。**

- VS Codeの編集画面：Pythonコードを書く
- PowerShell：Pythonファイルを実行する
- `Ctrl + S`：編集内容を保存する

コードを変更したら、保存してから再実行する。

---

## ④ Pythonの関数を復習

### 関数の定義

```python
def get_clan_name(name):
    return name
```

各部分の意味：

| コード | 役割 |
|---|---|
| `def` | 関数を定義する |
| `get_clan_name` | 関数名 |
| `name` | 引数を受け取る変数 |
| `return name` | 引数として受け取った値を返す |

### 重要なポイント

**関数を定義しただけでは、関数の中の処理は実行されない。**

例えば、

```python
def get_clan_name(name):
    return name
```

この段階では、関数を用意しただけである。

実際に処理を動かすには、関数を呼び出す必要がある。

---

## ⑤ 関数の呼び出しとreturn

### 今日の実践

最初に書いたコードは次の形だった。

```python
def get_clan_name(name):
    return name

print(name)
```

関数の定義とreturnは正しく書けていた。

しかし、`print(name)` は、関数を呼び出しているわけではない。

そのため、最初に定義した変数 `name` の内容が表示されていた。

### 修正したコード

```python
def get_clan_name(name):
    return name

result = get_clan_name("ゲーム制作部")

print(result)
```

最後に `"ゲーム制作部"` が表示されることを確認した。

### 実行の流れ

1. `get_clan_name("ゲーム制作部")` で関数を呼び出す。
2. 引数 `name` に `"ゲーム制作部"` が入る。
3. `return name` で値を返す。
4. 戻り値が変数 `result` に入る。
5. `print(result)` で結果を表示する。

### 関数・引数・戻り値の違い

| 用語 | 意味 |
|---|---|
| 関数の定義 | 処理を用意する |
| 関数の呼び出し | 用意した処理を実行する |
| 引数 | 関数に渡す入力 |
| `return` | 呼び出し元に値を返す |
| 戻り値 | 関数から返された結果 |

**今日最も重要だったのは、関数の定義と呼び出しを区別すること。**

---

## ⑥ returnとprintの違い

```python
def get_clan_name(name):
    return name
```

`return` は、関数を呼び出した場所に値を返す。

```python
result = get_clan_name("ゲーム制作部")
```

この場合、戻り値が `result` に入る。

一方、

```python
print(result)
```

は、変数に入っている値を画面に表示する処理である。

### 違いの整理

- `return`：関数から値を返す
- `print()`：値を表示する

`return` しただけでは、通常、ターミナルに値が自動表示されるわけではない。

**関数で結果を返すことと、その結果を画面に表示することは別の処理。**

この違いは、今後のFastAPI開発でも重要になる。

---

## ⑦ 今日の間違いと改善点

### 1. 変数とデータ型の混同

復習問題で、`name` を変数名ではなく「データ」と回答した。

正しくは、

```python
name: str
```

- `name`：変数名
- `str`：データ型

### 2. 辞書全体の理解

次の関数を考えた。

```python
def create_clan(name: str):
    return {
        "name": name,
        "status": "created"
    }

result = create_clan("AI研究会")
```

正しい戻り値は、

```python
{
    "name": "AI研究会",
    "status": "created"
}
```

復習問題では `"name": name` の部分のみ回答していた。

**辞書をreturnした場合、指定した辞書全体が戻り値になる。**

### 3. 関数を定義しただけで実行したつもりになった

最初は、

```python
def get_clan_name(name):
    return name

print(name)
```

と書いていた。

しかし、これでは `get_clan_name()` を実行していない。

正しくは、

```python
result = get_clan_name("ゲーム制作部")
print(result)
```

と呼び出す必要がある。

---

## ⑧ 今日の学習成果

| 学習内容 | 評価 | 状況 |
|---|---|---|
| VS CodeでPythonを記述 | ◎ | 自力で記述できた |
| Pythonファイルの実行 | ◎ | 成功 |
| 変数への代入 | ◎ | 自力

# 11月6日｜Python・SQLite・SQL・VS Code 学習レジュメ

## ① 今日の学習概要

今日はVS Codeを使用して、Pythonの関数・辞書・returnの復習から始め、SQLiteのデータベース作成とSQLの基本構造まで学習した。

友達と共同開発を構想しているマッチング・クランアプリを題材に、クラン情報をプログラム内で扱う方法と、データベースに保存する仕組みを確認した。

**今日の重点目標**

- Pythonの関数・引数・returnを復習する
- 辞書を返す関数を自力で作成する
- VS Codeでコードを書き、保存・実行する
- PythonからSQLiteへ接続する
- CREATE TABLEの役割を理解する
- SQLのテーブル構造とデータ登録の違いを理解する

---

## ② Pythonの関数・引数・return

### 復習したコード

```python
def get_clan_name(name):
    return name

result = get_clan_name("ゲーム制作部")
print(result)
```

### 各コードの役割

| コード | 意味 |
|---|---|
| `def` | 関数を定義する |
| `get_clan_name` | 関数名 |
| `name` | 引数を受け取る変数 |
| `get_clan_name("ゲーム制作部")` | 関数を呼び出す |
| `return name` | 呼び出し元へ値を返す |
| `result` | 戻り値を受け取る変数 |
| `print(result)` | 結果を画面に表示する |

### 実行の流れ

1. `get_clan_name("ゲーム制作部")` で関数を呼び出す。
2. 文字列が引数 `name` に渡される。
3. `return name` で値を返す。
4. 戻り値が `result` に入る。
5. `print(result)` で表示する。

**重要：関数の呼び出し・return・printは、それぞれ異なる役割を持つ。**

今日の復習では、returnとprintの役割を説明できた一方、関数を呼び出すことの説明に少し曖昧さが残った。

---

## ③ Python｜辞書を返す関数の作成

今日はVS Codeの `clan_practice.py` を使用して、辞書を返す関数を作成した。

### 最初に書いたコード

```python
def create_clan(name):
    return name
```

このコードは、引数として受け取った名前だけを返す。

しかし、今回の目的はクラン名と状態をまとめた辞書を返すことだった。

### 修正後のコード

```python
def create_clan(name):
    return {
        "name": name,
        "status": "created"
    }

result = create_clan("AI研究所")

print(result)
```

期待される出力：

```python
{'name': 'AI研究所', 'status': 'created'}
```

### 辞書の構造

```python
{
    "name": name,
    "status": "created"
}
```

| コード | 意味 |
|---|---|
| `"name"` | 辞書のキー |
| `name` | クラン名が入っている変数 |
| `"status"` | 辞書のキー |
| `"created"` | 固定の文字列 |
| `{}` | 辞書を表す |

### 今日の重要ポイント

**returnで辞書を返す場合、辞書全体が戻り値になる。**

これまでは文字列だけを返す関数を練習していたが、今日は複数の項目をまとめて返す関数へ発展した。

---

## ④ 辞書から特定の値を取り出す

作成した辞書からクラン名だけを取得する練習を行った。

```python
print(result["name"])
```

実行結果：

```text
AI研究所
```

### コードの意味

- `result`：辞書が入っている変数
- `["name"]`：辞書のキーを指定する
- `print()`：取得した値を表示する

例えば、

```python
clan = {
    "name": "AI研究所",
    "status": "created"
}
```

なら、

```python
print(clan["name"])
```

は「AI研究所」を表示する。

また、

```python
print(clan["status"])
```

は「created」を表示する。

**辞書はキーを指定することで、必要な項目の値を取得できる。**

これは今後、FastAPIでデータを返す際にも活用する。

---

## ⑤ VS Code｜保存と実行の基本

今日は、コードの変更内容が保存されておらず、意図した結果が表示されない場面があった。

### 今後の実行手順

1. VS Codeでコードを書く。
2. `Ctrl + S` で保存する。
3. PowerShellでPythonファイルを実行する。
4. ターミナルの結果を確認する。

```powershell
python clan_practice.py
```

### 今日の問題点

コードを書き換えていても、保存していなければ、実行されるファイルには変更が反映されない。

また、実行するファイル名を間違えると、目的のプログラムが実行されない。

### 対策

**コードを修正したら、保存してから実行することを習慣化する。**

---

## ⑥ SQLite｜データベースへの接続

ここから、新しいファイル `db_practice.py` を使用した。

### 基本コード

```python
import sqlite3

conn = sqlite3.connect("clans_practice.db")

print("データベースに接続しました")

conn.close()
```

### 各部分の役割

| コード | 意味 |
|---|---|
| `import sqlite3` | PythonでSQLiteを使用する |
| `sqlite3.connect()` | SQLiteのデータベースへ接続する |
| `"clans_practice.db"` | 接続するDBファイル |
| `conn` | 接続を扱う変数 |
| `conn.close()` | DB接続を閉じる |

### 今日の理解で修正した部分

最初は、`sqlite3.connect()` を「SQLにPythonファイルをつなげる」と説明した。

正しくは、

**Pythonのプログラムから、SQLiteのデータベースファイルに接続する処理。**

### 3つの違い

| 名前 | 役割 |
|---|---|
| `db_practice.py` | Pythonのコードを書くファイル |
| `clans_practice.db` | データを保存するDBファイル |
| SQL | データベースを操作するための言語 |

SQLは接続先ではなく、データを操作するための命令を記述する言語である。

---

## ⑦ SQL｜CREATE TABLEの学習

今日は、SQLiteの中にクラン情報を保存するためのテーブルを作成した。

### 実行したコード

```python
import sqlite3

conn = sqlite3.connect("clans_practice.db")

conn.execute("""
CREATE TABLE IF NOT EXISTS clans (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
)
""")

conn.commit()
conn.close()

print("clansテーブルを作成しました")
```

### CREATE TABLEの意味

```sql
CREATE TABLE IF NOT EXISTS clans (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);
```

これは、**クラン情報を保存するための表の構造を作成するSQL**である。

### 各部分の意味

| SQL | 意味 |
|---|---|
| `CREATE TABLE` | 新しいテーブルを作る |
| `IF NOT EXISTS` | 同じ名前のテーブルが存在しなければ作る |
| `clans` | テーブル名 |
| `id` | クランを識別する番号の列 |
| `INTEGER` | 整数型 |
| `PRIMARY KEY` | 各行を一意に識別する主キー |
| `name` | クラン名の列 |
| `TEXT` | 文字列を保存する型 |
| `NOT NULL` | NULLという値のない状態を禁止する |

### PRIMARY KEY

```sql
id INTEGER PRIMARY KEY
```

これは、`id` を各クランを識別するための主キーとして設定することを意味する。

SQLiteでは、この定義により、IDを省略して登録した場合に整数のIDを自動的に割り当てられる。

### NOT NULL

```sql
name TEXT NOT NULL
```

クラン名を保存するための列を定義している。

`NOT NULL` によってNULL値は保存できない。

ただし、空文字列まで禁止するわけではない。

---

## ⑧ データベースとテーブルの違い

今回のデータ構造は次のとおり。

```text
clans_practice.db
    └── clans
         ├── id
         └── name
```

- `clans_practice.db`：データベースファイル
- `clans`：その中に作るテーブル
- `id`：クランの識別番号
- `name`：クラン名

Excelに例えると、データベースファイルがブック、テーブルが表に近い。

CREATE TABLEで表を作っただけでは、具体的なクラン情報はまだ登録されない。

---

## ⑨ テーブルの存在確認

今日は、実際に `clans` テーブルが存在するかを確認した。

### 確認用コード

```python
result = conn.execute(
    "SELECT name FROM sqlite_master WHERE type='table' AND name='clans'"
).fetchone()

print(result)
```

※ DB接続が開いている状態で実行する。

### 実行結果

```python
('clans',)
```

この結果から、`clans` テーブルが存在することを確認できた。

### 確認用コードの意味

- `sqlite_master`：SQLiteのテーブルなどの構造情報を管理する仕組み
- `SELECT`：必要な情報を取得する
- `fetchone()`：検索結果から1行取得する

**この確認用コードは、現段階では暗記不要。**

今日の重要な成果は、PythonからSQLiteに接続し、テーブルを作成できたことである。

---

## ⑩ CREATE TABLEとINSERTの違い

今日、理解が不十分だった最も重要な部分。

### CREATE TABLE

```sql
CREATE TABLE IF NOT EXISTS clans (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);
```

これは、データを保存するための表を作る命令。

例えば、次の列を用意する。

| id | name |
|---|---|
| | |

この段階では、まだ具体的なクランは登録されていない。

### INSERT

```sql
INSERT INTO clans (name)
VALUES ('AI研究会');
```

これは、既に作成されたテーブルに新しいデータを登録する命令。

実行して保存すると、例えば次のようになる。

| id | name |
|---|---|
| 1 | AI研究会 |

### 重要な違い

| SQL | 役割 |
|---|---|
| `CREATE TABLE` | テーブルの構造を作る |
| `INSERT` | テーブルにデータを登録する |
| `SELECT` | 登録されたデータを取得する |

今日の最後の問題では、CREATE TABLEによって「AI研究会」が登録されると回答した。

しかし、**CREATE TABLEは表を用意するだけで、実際のデータ登録にはINSERTが必要**である。

この違いは、次回最優先で復習する。

---

## ⑪ 今日の理解度と成果

| 学習内容 | 評価 | 状況 |
|---|---|---|
| 関数・引数・return | ○ | 基本的な役割を復習 |
| 辞書を返す関数 | ○〜◎ | 修正後に実装 |
| 辞書から値を取得 | ◎ | 実行成功 |
| VS Codeでの保存・実行 | ○ | 保存忘れへの対策が必要 |
| SQLiteへの接続 | ○ | 実行成功、仕組みを復習 |
| CREATE TABLEの実行 | ◎ | テーブル作成を確認 |
| INTEGER・TEXTなどの意味 | △ | 学習開始、復習が必要 |
| CREATE TABLEとINSERTの違い | △ | 理解を強化する必要あり |
| INSERTによるデータ登録 | 未実施 | 次回へ持ち越し |
| SELECTによる登録データ確認 | 未実施 | 次回へ持ち越し |

### 今日できるようになったこと

Pythonの関数で辞書を作り、returnで返し、その辞書から必要な値を取り出せた。

さらに、SQLiteに接続してクラン情報を保存するためのテーブルを作成し、実際に存在することを確認できた。

**Pythonのプログラム内でデータを扱う段階から、データベースを準備する段階まで進んだ。**

---

## ⑫ 次回の学習内容

次回は `db_practice.py` と `clans_practice.db` を引き続き使用する。

### 第1段階：CREATE TABLEの復習

- テーブルとは何か
- INTEGER・TEXTの意味
- PRIMARY KEYの役割
- NOT NULLの意味

### 第2段階：INSERT

```sql
INSERT INTO clans (name)
VALUES ('AI研究会');
```

実際にクラン情報を登録する。

### 第3段階：SELECT

```sql
SELECT *
FROM clans;
```

登録されたデータを取得し、本当に保存されたことを確認する。

### 第4段階：PythonとSQLiteの接続を整理

- `connect()`
- `execute()`
- `commit()`
- `fetchone()` / `fetchall()`
- `close()`

それぞれの処理を自分の言葉で説明できるようにする。

### 第5段階：FastAPIへの接続

SQL・SQLiteの仕組みを理解できた段階で、PythonのDB関数をFastAPIから呼び出す練習へ進む。

---

## ⑬ 11月の学習方針

今後もVS Codeを中心に、Python・SQL・SQLite・FastAPI・Pydanticの基礎を定着させる。

特に、**コードを実行できることと、そのコードの意味を理解できることを区別する。**

学習は次の順番で進める。

1. コードの役割を理解する
2. 自分でコードを書く
3. VS Codeで保存する
4. 実際に実行する
5. 実行結果を確認する
6. 自分の言葉で処理を説明する

Git・GitHubも、実際に作ったコードを管理する形で継続的に活用する。

将来的にはpytest・Docker・PostgreSQLへ発展させ、友達とのマッチング・クランアプリの共同開発に応用する。

さらに、2027年10月のEpistra長期インターンを目指し、実践的なバックエンド開発力を身につける。

長期的な進路目標は、HondaでAI・ロボティクスの開発に携わること。

⑭ 今日のまとめ

今日の最大の成果は、VS Codeを使ってPythonからSQLiteに接続し、実際にクラン用テーブルを作成できたことである。

一方で、CREATE TABLEの各構文の意味や、CREATE TABLEとINSERTの違いはまだ十分に理解できていない。

これは次回、実際にデータを登録・取得することで理解を深める。

次回は新しい技術を増やさず、「テーブルを作る → データを登録する → データを取得する」というデータベースの基本的な流れを確実に理解する。

11月8日｜Python・SQL・FastAPI 基礎復習レジュメ

① 今日の学習概要

今日はスマートフォンを使用し、これまで学習したPython・SQL・SQLite・FastAPI・Pydanticの基礎を検索練習（記憶から思い出す練習）で復習した。

特に、前回理解が不十分だった CREATE TABLEとINSERTの違い、Pythonの関数・辞書・return、Pydanticの変数・モデル・項目名の区別を重点的に確認した。

今日の学習目標

* SQLでテーブルを作る仕組みを理解する
* INSERTを自力で書けるようにする
* Pythonの関数と辞書の戻り値を理解する
* Pydanticのモデル・変数・項目名を区別する

⸻

② SQL｜CREATE TABLEの復習

次のSQLについて学習した。

CREATE TABLE IF NOT EXISTS clans (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

各部分の意味

SQL	意味
CREATE TABLE	新しいテーブル（表）を作る
IF NOT EXISTS	同じ名前のテーブルが存在しない場合だけ作る
clans	テーブル名
id	クランを識別する番号の列
INTEGER	整数型
PRIMARY KEY	各行を一意に識別する主キー
name	クラン名を保存する列
TEXT	文字列を保存する型
NOT NULL	NULL値を禁止する

今日の回答

① CREATE TABLE の役割

回答：テーブル・表を作る

正解。

② INTEGER PRIMARY KEY の意味

回答：分からない

正解：整数型の主キーを設定する。

INTEGER は整数型、PRIMARY KEY は各データを一意に識別するための制約。

例えば、クランごとに異なるIDを持たせる。

id	name
1	AI研究会
2	ゲーム制作部
3	読書クラブ

SQLiteでは、id INTEGER PRIMARY KEY と定義すると、IDを省略して登録した際に番号が自動的に割り当てられる。

③ CREATE TABLEで「AI研究会」は登録されるか

回答：登録されない

正解。

前回は間違えていたが、今回は正しく理解できた。

重要なポイント

CREATE TABLEは、データを保存するための表を作る命令。

実際のデータを登録する命令ではない。

⸻

③ SQL｜INSERTとVALUES

新しいクランを登録するSQLの穴埋めを行った。

① INTO clans (name)
② ('AI研究会');

回答：

① INSERT

② VALUES

両方とも正解。

完成したSQL

INSERT INTO clans (name)
VALUES ('AI研究会');

コードの意味

SQL	意味
INSERT INTO	データを登録するテーブルを指定する
clans	登録先のテーブル
(name)	値を登録する列
VALUES	登録する値を指定する
'AI研究会'	登録する文字列

このSQLを実行し、変更を確定すると、データベースに新しいクランが保存される。

CREATE TABLEとINSERTの違い

* CREATE TABLE：表の構造を作る
* INSERT：表に新しいデータを登録する
* SELECT：登録されたデータを取得する

今日はINSERTとVALUESを自力で思い出せた。

⸻

④ Python｜関数・引数・returnの復習

次のコードについて、処理結果を予測した。

def get_clan(name):
    return {
        "name": name,
        "status": "active"
    }
result = get_clan("ゲーム制作部")

今日の回答

① name に入る値

"ゲーム制作部"

正解。

② result に入る辞書

{
    "name": "ゲーム制作部",
    "status": "active"
}

正解。

処理の流れ

1. get_clan("ゲーム制作部") で関数を呼び出す。
2. 引数 name に "ゲーム制作部" が入る。
3. return で辞書全体を返す。
4. 戻り値が result に入る。

重要な理解

コード	役割
def	関数を定義する
name	引数を受け取る変数
return	呼び出し元へ値を返す
{}	辞書を作る
"name"	辞書のキー
"active"	固定の文字列
result	戻り値を受け取る変数

これまで間違えやすかった、変数と辞書を組み合わせてreturnする処理を正しく回答できた。

⸻

⑤ FastAPI・Pydanticの復習

次のコードについて学習した。

class ClanCreate(BaseModel):
    name: str
@app.post("/clans")
def create_clan_api(data: ClanCreate):
    return save_clan(data.name)

今日の回答

問題	回答	評価
data の意味	データ	△
ClanCreate の意味	入力	○
data.name の意味	名前を入れる	△

正しい理解

① data

入力データを受け取る変数。

② ClanCreate

Pydanticのモデル。

どのような項目・データ型を受け取るかを定義する。

③ data.name

入力データから、name という項目の値を取り出す。

例えば、次のデータを受け取る。

{"name": "AI研究会"}

この場合、

data.name

で "AI研究会" を取得できる。

変数・モデル・項目名・型の違い

コード	役割
data	入力データを受け取る変数
ClanCreate	Pydanticモデル
name	データの項目名
str	文字列型
data.name	name 項目の値を取得

今日の重要な課題

data.name は「名前を入れる」という意味ではなく、既に受け取ったデータから名前を取り出す処理。

この違いは、引き続き復習する必要がある。

⸻

⑥ FastAPIからDB関数を呼び出す仕組み

@app.post("/clans")
def create_clan_api(data: ClanCreate):
    return save_clan(data.name)

このコードでは、次の流れで処理する。

1. FastAPIがPOSTリクエストを受け取る。
2. Pydanticが入力データを検証する。
3. data.name でクラン名を取得する。
4. save_clan() にクラン名を渡す。
5. DB関数の処理結果を return で返す。

※ DBへの保存は、save_clan() の中に適切なSQL処理が実装されていることが前提。

重要なポイント

FastAPI・Pydantic・SQLは、それぞれ役割が違う。

* FastAPI：HTTPリクエストの受付とレスポンスの返却
* Pydantic：入力データの形式や値の検証
* PythonのDB関数：データベース処理の制御
* SQL：実際のデータ操作
* SQLite：データの保存・管理

⸻

⑦ 今日の理解度評価

学習内容	評価	状況
CREATE TABLEの役割	◎	正しく説明できた
INTEGER PRIMARY KEY	△	復習が必要
CREATE TABLEとINSERTの違い	◎	前回から改善
INSERT・VALUESの記述	◎	自力で正解
Pythonの関数・引数	◎	正しく回答
辞書とreturn	◎	辞書全体を記述できた
Pydanticのモデル	○	基本的な役割は把握
変数と項目名の区別	△	まだ曖昧
FastAPIとDBの接続	復習中	今後の実装で確認

今日の成果

最も大きな進歩は、CREATE TABLEとINSERTの違いを理解し、INSERTのコードを自力で思い出せたこと。

また、Pythonの関数で辞書を返す問題にも正確に回答できた。

一方、PRIMARY KEYの意味とPydanticの項目の取り出し方には課題が残った。

⸻

⑧ 次回の学習内容

次回はVS Codeを使用し、前回作成した db_practice.py と clans_practice.db の続きから学習する。

優先順位

1. INTEGER PRIMARY KEY の復習
2. INSERT で「AI研究会」を実際に登録する
3. SELECT で保存されたデータを確認する
4. Pythonの execute()・commit()・fetchall() を復習する
5. Pydanticの変数・型・項目名の違いを確認する
6. 進捗に応じてFastAPIとGit・GitHubを実践する

次回の目標

「表を作る → データを登録する → 保存された内容を取得する」という一連の流れを、VS Codeで自力実装すること。

コードを実行するだけでなく、なぜその処理が必要なのかを説明できる状態を目指す。

⸻

⑨ 今後の学習方針

11月はPython・SQL・SQLite・FastAPI・Pydanticの基礎強化を継続する。

VS Codeで実際にコードを書き、動作確認しながら理解を深める。

また、Git・GitHubを活用してコードの変更履歴を管理し、将来的にはpytest・Docker・PostgreSQLへ発展させる。

友達とのマッチング・クランアプリ共同開発では、Python・FastAPI・SQLを中心とするバックエンドを担当できるようになることを目指す。

2027年10月のEpistra長期インターンに向けて実践経験を積み、長期的にはHondaのAI・ロボティクス開発職への就職につなげる。

⸻

⑩ 今日のまとめ

今日の学習では、SQLのテーブル作成とデータ登録の違い、Pythonの関数・辞書・returnの理解が進んだ。

特に、以前間違えていた内容を正しく思い出せた点は成果だった。

一方、PRIMARY KEYやPydanticの変数・モデル・項目名の区別は、まだ十分に定着していない。

次回はこの弱点を復習しながら、VS Codeで実際にクラン情報を登録・取得する練習へ進む。

11月は新しい技術を急いで増やさず、既習内容を自分で説明・実装できる状態にすることを最優先とする。

# 11月11日｜Python・TARS-mini 学習レジュメ

## ① 今日の学習概要

今日は、AI・ロボティクス開発に向けた最初の成果物「TARS-mini」を題材に、Pythonでロボットを移動させる基本的な処理を学習した。

これまで学んだ変数・条件分岐・関数・引数・returnを、ロボットの座標操作に応用した。

**今日の目標は、ロボットの移動命令をPythonで表現し、その処理の仕組みを理解すること。**

---

## ② ロボットの座標（x・y）

TARS-miniでは、2つの変数を使ってロボットの位置を表す。

```python
x = 2
y = 1
```

- `x`：左右方向の位置
- `y`：上下方向の位置

今回のプログラムでは、右と上が正の方向になる。

| 移動方向 | 座標の変化 |
|---|---|
| 右（right） | `x = x + 1` |
| 左（left） | `x = x - 1` |
| 上（up） | `y = y + 1` |
| 下（down） | `y = y - 1` |

### 例：右に1マス移動

```python
x = 2
y = 1

x = x + 1

print(x, y)
```

実行結果：

```text
3 1
```

X座標だけが1増えている。

**左右の移動はx、上下の移動はyを変更する。**

---

## ③ ifによる条件分岐

ロボットに移動命令を与えるため、`if` を復習した。

```python
command = "up"

if command == "up":
    y = y + 1
```

### 各コードの役割

| コード | 意味 |
|---|---|
| `command` | 移動命令を保持する変数 |
| `"up"` | 上方向という命令 |
| `if` | 条件を確認する |
| `==` | 2つの値が等しいか比較する |
| `:` | 条件分岐の処理開始を表す |
| `y = y + 1` | Y座標を1増やす |

### 今日の間違い

最初は次のように書いた。

```python
if command == "up"
    y = y + 1
```

修正：

```python
if command == "up":
    y = y + 1
```

**if文の最後にはコロン `:` が必要。**

また、`=` は代入、`==` は比較という違いも重要。

---

## ④ 左右の座標を間違えない

左へ移動する問題で、次のように回答した。

```python
if command == "left":
    y = y - 1
```

条件は正しいが、変更する変数が違っていた。

正しくは、

```python
if command == "left":
    x = x - 1
```

今回のルールでは、`y = y - 1` は下方向の移動になる。

### 座標の計算練習

初期位置：

```python
x = 4
y = 3
```

右 → 上 → 左の順に移動すると、

| 処理 | 座標 |
|---|---|
| 初期位置 | (4, 3) |
| 右に1マス | (5, 3) |
| 上に1マス | (5, 4) |
| 左に1マス | (4, 4) |

最終座標は `(4, 4)`。

**今日、この問題は自力で正解できた。**

---

## ⑤ ifとelifの違い

複数の移動方向を扱うため、`elif` を復習した。

```python
if command == "right":
    x = x + 1
elif command == "left":
    x = x - 1
elif command == "up":
    y = y + 1
elif command == "down":
    y = y - 1
```

### if

条件が正しいか確認し、成立した場合に処理を実行する。

### elif

前の条件が成立しなかった場合に、別の条件を確認する。

例えば、

```python
command = "up"
```

なら、上方向の条件が成立し、Y座標が1増える。

今日の問題では、この仕組みを正しく説明できた。

---

## ⑥ ロボットの移動を関数にする

今日は、移動処理を関数にまとめる練習を行った。

### 上方向に移動する関数

```python
def move_up(x, y):
    y = y + 1
    return (x, y)
```

この関数は、受け取った座標のYを1増やし、変更後の座標を返す。

### 実行例

```python
x = 2
y = 3

x, y = move_up(x, y)

print(x, y)
```

実行結果：

```text
2 4
```

### 処理の流れ

1. `move_up(2, 3)` を呼び出す。
2. 引数 `x` に2、`y` に3が入る。
3. `y = y + 1` によりY座標が4になる。
4. `return (x, y)` で `(2, 4)` を返す。
5. 戻り値を `x` と `y` に代入する。

**今日、関数内の `y = y + 1` と `return (x, y)` は自力で正しく書けた。**

---

## ⑦ move()関数の作成

次に、複数の移動方向に対応する `move()` 関数を学習した。

```python
def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "up":
        y = y + 1

    return x, y
```

### 各引数の意味

| 引数 | 役割 |
|---|---|
| `x` | 現在のX座標 |
| `y` | 現在のY座標 |
| `command` | 移動方向 |

### move()とは？

`move()` は自分で定義した関数。

Pythonに最初から用意されているロボット移動機能ではない。

関数の中に座標を変更する処理を書いたことで、指定した方向に1マス移動した座標を返せる。

### 今日の自力記述

右方向と上方向の条件分岐は正しく書けた。

ただし、指定されていた `elif` ではなく、2つの `if` を使用していた。

今回の条件ではどちらでも正しく動くが、1つの移動命令から1方向を選択する処理には `if / elif` が適している。

---

## ⑧ 関数を連続して呼び出す

今日、最も重要だった復習ポイント。

```python
x = 0
y = 0

x, y = move(x, y, "right")
x, y = move(x, y, "up")

print(x, y)
```

### 正しい実行結果

```text
1 1
```

### 処理の順番

**初期位置**

```python
x = 0
y = 0
```

座標は `(0, 0)`。

**1回目の関数呼び出し**

```python
x, y = move(x, y, "right")
```

右へ1マス移動するため、座標は `(1, 0)` になる。

**2回目の関数呼び出し**

```python
x, y = move(x, y, "up")
```

更新された `(1, 0)` を使い、上へ1マス移動する。

座標は `(1, 1)` になる。

### 今日の間違い

最初は、1回目も2回目も `(0, 0)` と回答した。

これは、**関数が返した値を変数に代入して、次の処理へ引き継ぐ仕組み**の理解がまだ不十分だったため。

### 最も重要なコード

```python
x, y = move(x, y, "right")
```

このコードには2つの処理が含まれる。

1. `move()` を呼び出して新しい座標を計算する。
2. 返された座標を `x` と `y` に代入する。

**関数を呼び出すだけでなく、戻り値を受け取って更新することが重要。**

---

## ⑨ 最終問題

```python
x = 2
y = 2

x, y = move(x, y, "up")

print(x, y)
```

回答：

```text
2 3
```

**正解。**

`move()` を呼び出すと、関数内で指定された処理が実行されることを確認した。

ただし、`move()` という名前自体に「1マス移動する」という特別な意味があるわけではない。

関数の中に `+ 1` と書いているため、1マス分の座標変化が起きる。

---

## ⑩ 今日の理解度評価

| 学習内容 | 評価 | 状況 |
|---|---|---|
| X・Y座標 | ◎ | 基本的な計算を理解 |
| ifによる条件分岐 | ◎ | 条件式を正しく書けた |
| ifの文法 | ○ | コロン忘れが1回 |
| 上下左右の移動 | ○ | 左移動で座標を混同 |
| if・elif | ○ | 違いを学習 |
| 関数の定義 | ◎ | 基本構造を理解 |
| 引数・return | ◎ | move_upを正しく記述 |
| move()の仕組み | ○ | 関数の役割を理解 |
| 関数の連続呼び出し | △〜○ | 初回は誤答、最後は正解 |
| VS Codeでの実行 | 未実施 | 次回の課題 |

### 今日の成果

これまで学習したPythonの関数・変数・条件分岐を、ロボットの移動プログラムとして考えられるようになった。

特に、`move_up()` の処理を自力で書けたことは成果。

一方、関数を連続して呼び出す際の座標の更新については、まだ練習が必要。

---

## ⑪ 今後のTARS-mini開発

### STEP 1：上下左右への移動

Pythonで4方向に移動できる関数を作る。

### STEP 2：複数回の移動

移動命令を順番に実行し、座標を更新する。

### STEP 3：マップの導入

2次元のマップを用意して、ロボットの位置を管理する。

### STEP 4：障害物判定

障害物がある場所には移動できないようにする。

### STEP 5：経路探索

目的地までの移動経路を計算する。

### STEP 6：C++・ROS2への発展

Pythonで理解した移動・判断の仕組みを、C++やROS2を使ったロボットプログラミングへ発展させる。

最初から高度な自律移動を目指すのではなく、動作する小さなプログラムを積み重ねる。

---

## ⑫ 次回の学習内容

次回は、今日の `move()` 関数を復習するところから始める。

**優先課題**

1. 関数の連続呼び出しと戻り値の復習
2. VS CodeでTARS-miniのファイルを作成
3. 上下左右4方向の移動を自力実装
4. 実行結果を確認し、誤りを修正
5. Git・GitHubで変更を記録

学習は、完成コードを最初から提示せず、必要な部分を自分で書く形式を継続する。

---

## ⑬ 今日のまとめ

今日の最も重要な理解は、**自分で定義した `move()` 関数を使い、ロボットの座標を更新できること**。

関数に現在の座標と移動命令を渡し、関数内で計算した新しい座標をreturnで返す。

そして、返された値を変数に代入することで、次の移動にも更新結果を引き継げる。

今後はこの仕組みをVS Codeで実装し、障害物判定・経路探索などへ段階的に発展させる。

**最終的には、TARS-miniをGitHubに公開できるPythonのロボットシミュレーターとして完成させることを目指す。**

# 11月12日｜Python・TARS-mini開発 学習レジュメ

## ① 今日の学習概要

今日は、AI・ロボティクス開発に向けた最初の成果物「TARS-mini」の制作を進めた。

前回学習したPythonの関数・引数・return・条件分岐を復習し、VS Codeで上下左右に移動できるプログラムを実装した。

また、ファイル名の間違いによる実行エラーを解決し、実際にプログラムが動くことを確認した。

**今日の主な成果は、Pythonでロボットの座標を3回連続して更新できたこと。**

---

## ② 関数・return・座標更新の復習

まず、前回作成した `move()` 関数の処理を復習した。

```python
def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "up":
        y = y + 1

    return x, y
```

この関数は、現在の座標と移動方向を受け取り、移動後の座標を返す。

### 座標の計算

```python
x = 2
y = 3

x, y = move(x, y, "right")
x, y = move(x, y, "up")

print(x, y)
```

正しい処理結果：

| 処理 | 座標 |
|---|---|
| 初期位置 | (2, 3) |
| 右へ移動 | (3, 3) |
| 上へ移動 | (3, 4) |

最終的な座標は `(3, 4)` になる。

### 今日の間違い

最初は、1回目を `(3, 4)`、2回目を `(4, 5)` と回答した。

しかし、`move()` は1回につき指定した方向の座標だけを1増減させる。

右方向ならX座標だけ、上方向ならY座標だけが変化する。

**今後も、どの座標が変化するのかを確認する必要がある。**

---

## ③ 関数の戻り値と代入

今日の重要な復習ポイント。

```python
x, y = move(x, y, "right")
```

このコードには2つの役割がある。

1. `move()` を呼び出して、新しい座標を計算する。
2. `return` された値を変数 `x` と `y` に代入する。

例えば、関数が `(3, 3)` を返した場合、

```python
x = 3
y = 3
```

と同じように変数が更新される。

一方、

```python
move(x, y, "right")
```

と呼び出すだけでは、今回の関数では外側の変数 `x` と `y` は更新されない。

### 復習問題

```python
x = 5
y = 2

x, y = move(x, y, "up")
```

回答：`(5, 3)`

**正解。**

また、戻り値を代入しなければ元の変数は更新されないことも正しく回答できた。

---

## ④ TARS-miniの移動関数を自力実装

今日はVS Codeで、上下左右4方向に対応した `move()` 関数を完成させた。

### 実装したコード

```python
def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "up":
        y = y + 1
    elif command == "left":
        x = x - 1
    elif command == "down":
        y = y - 1

    return x, y
```

### 各方向の動作

| 移動命令 | 処理 |
|---|---|
| `"right"` | X座標を1増やす |
| `"left"` | X座標を1減らす |
| `"up"` | Y座標を1増やす |
| `"down"` | Y座標を1減らす |

今回、`left` と `down` の処理を自力で正しく記述できた。

### ifとelifの役割

- `if`：最初の条件を確認する。
- `elif`：それまでの条件が成立しなかった場合、次の条件を確認する。

移動命令が1つの場合、対応する方向の処理だけが実行される。

**今回は4方向すべての条件分岐を正しく記述できた。**

---

## ⑤ ロボットの連続移動を実装

次に、作成した関数を3回呼び出し、ロボットを連続して移動させた。

### 実装したコード

```python
x = 2
y = 3

x, y = move(x, y, "right")
x, y = move(x, y, "up")
x, y = move(x, y, "left")

print(x, y)
```

### 実行の流れ

| 順番 | 移動方向 | 座標 |
|---|---|---|
| 初期位置 | — | (2, 3) |
| 1回目 | right | (3, 3) |
| 2回目 | up | (3, 4) |
| 3回目 | left | (2, 4) |

### 実際の実行結果

```text
2 4
```

**VS Codeで実行に成功した。**

この結果から、関数が正しく動作し、戻り値を次の処理へ引き継げていることを確認できた。

---

## ⑥ VS Codeでの実行方法

今回使用したファイル名：

```text
tars_mini.py
```

PowerShellから実行する場合は、

```powershell
python tars_mini.py
```

と入力する。

### 基本的な実行手順

1. VS CodeでPythonコードを作成する。
2. コードの変更内容を保存する。
3. VS Codeのターミナルを開く。
4. `python tars_mini.py` を入力する。
5. 実行結果を確認する。

コードを変更した場合、保存してから再実行することが重要。

---

## ⑦ 今日発生したエラーと原因

今日はプログラムの実行時に、次のエラーが発生した。

```text
can't open file
[Errno 2] No such file or directory
```

Pythonが指定されたファイルを見つけられないという意味。

当初は保存操作の問題だと考えていたが、実際の原因はファイル名だった。

### 原因：ファイル名の間違い

誤り：

```text
tars_mini,py
```

正解：

```text
tars_mini.py
```

**カンマ（`,`）とピリオド（`.`）を間違えていた。**

そのため、Pythonが指定されたファイルを見つけられなかった。

ファイル名を修正することで、正常に実行できた。

### 今後の対策

- ファイル名と拡張子を確認する。
- `.py` と `,py` を混同しない。
- 実行エラーが出た場合は、まずエラーメッセージを読む。
- ファイルの保存場所と、PowerShellが実行するフォルダを確認する。

### GitのUについて

VS Codeのファイル名の横に表示される `U` は、Gitでまだ追跡されていないファイルを意味する。

未保存という意味ではない。

新しいファイルをGitで管理する場合は、今後 `git add` や `git commit` を使用する。

---

## ⑧ 今日の理解度評価

| 学習内容 | 評価 | 状況 |
|---|---|---|
| X・Y座標の基本 | ○ | 座標計算を一部間違えた |
| 関数の引数 | ○ | 基本的な仕組みを理解 |
| return・戻り値 | ○ | 代入の必要性を復習 |
| if・elif | ◎ | 正しく自力記述 |
| 上下左右の移動 | ◎ | 4方向を実装 |
| 関数の連続呼び出し | ◎ | 実行成功 |
| VS Codeでの実装 | ◎ | 自力で記述 |
| PowerShellでの実行 | ○ | ファイル名の問題を解決 |
| Git・GitHub | 未実施 | 次回へ持ち越し |

### 今日の成果

これまでChatGPT上で練習していたPythonの移動処理を、VS Codeで実際に動かせた。

また、実行エラーの原因を確認し、ファイル名を修正する経験もできた。

**Pythonの基礎学習から、小さなプログラムの制作へ一歩進んだ。**

---

## ⑨ TARS-miniの現在の開発状況

### 完了した内容

- ロボットのX・Y座標の管理
- 上下左右4方向への移動
- if・elifによる移動方向の判定
- 関数による移動処理
- returnによる座標の更新
- 3回連続の移動
- VS Codeでの動作確認

### これから実装する内容

1. 複数の移動命令をリストで管理する
2. for文で移動命令を順番に処理する
3. 2次元マップを作成する
4. 障害物を配置する
5. 障害物との衝突を判定する
6. 目的地までの経路探索を実装する
7. GitHubで成果物を管理・公開する

将来的にはC++・ROS2・Gazeboを活用し、より本格的なロボットシミュレーションへ発展させる。

---

## ⑩ 次回の学習内容

次回は、今日作成した `tars_mini.py` の続きから始める。

### 最優先課題

**複数の移動命令を自動的に処理する仕組みを作る。**

現在は、

```python
x, y = move(x, y, "right")
x, y = move(x, y, "up")
x, y = move(x, y, "left")
```

と1行ずつ書いている。

次回は、リストとfor文を活用して、移動命令をまとめて処理する方法を学習する。

その後、学習状況に応じて障害物判定へ進む。

また、Gitの基本操作を復習し、`tars_mini.py` の変更履歴を記録する練習も行う。

---

## ⑪ 今日のまとめ

今日は、**TARS-miniの上下左右への移動と連続移動を、VS Codeで実装・実行することに成功した。**

特に、if・elifを用いた4方向の移動処理を自力で記述できた点は大きな成果。

一方、関数を連続して呼び出した場合の座標計算には、引き続き復習の余地がある。

また、ファイル名の間違いによるエラーを経験し、Pythonプログラムを実行する際のファイル管理についても学べた。

**今後はTARS-miniを段階的に発展させ、単にコードを書くことから、ロボットの動作を自分で設計・実装できる状態を目指す。**

11月13日｜Python・TARS-mini 学習レジュメ

① 今日の学習概要

今日はスマートフォンを使用し、AI・ロボティクス開発に向けた作品「TARS-mini」のPython基礎を復習した。

前回VS Codeで実装した move() 関数を題材に、複数回の移動処理、リストとfor文による自動化、障害物判定の仕組みを学習した。

今日の重点目標

* 関数の戻り値を使って座標を更新する
* リストとfor文で移動命令を繰り返す
* 条件分岐で障害物との衝突を防ぐ
* Pythonのコードを読み、処理結果を予測する

今日はスマホでの検索練習・コード読解を実施し、VS Codeでの新しい実装は行っていない。

⸻

② move()関数の復習

前回作成した移動関数を使用した。

def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "up":
        y = y + 1
    elif command == "left":
        x = x - 1
    elif command == "down":
        y = y - 1
    return x, y

関数の役割

move() は、ロボットの現在位置と移動方向を受け取り、移動後の座標を返す関数。

引数	意味
x	X座標（左右）
y	Y座標（上下）
command	移動方向

今回のルールでは、右へ移動するとX座標が1増え、左では1減る。上へ移動するとY座標が1増え、下では1減る。

move() という名前自体に移動機能があるわけではなく、関数の中に書いた処理によって座標が変化する。

⸻

③ 関数を連続して呼び出す

復習したコード

x = 1
y = 2
x, y = move(x, y, "right")
x, y = move(x, y, "down")
print(x, y)

実行結果の予測

処理	座標
初期位置	(1, 2)
右に1マス	(2, 2)
下に1マス	(2, 1)

今日の回答：

① 1回目の移動後：(2, 2)

② 2回目の移動後：(2, 1)

両方とも正解。

前回は関数を連続して呼び出した場合の座標計算に間違いがあったが、今回は正しく回答できた。

⸻

④ 関数の戻り値と代入

今日、特に復習したコード。

x, y = move(x, y, "right")

このコードでは、次の2つの処理が行われる。

1. move() を実行して移動後の座標を計算する。
2. return された座標を、変数 x と y に代入する。

例えば、関数が (2, 2) を返すと、

x = 2
y = 2

と同じように変数が更新される。

今日の回答

x, y = は「変数に代入して処理するため」と回答した。

正解。

より正確には、関数から返された新しい座標を変数に代入し、その後の処理でも使用できるようにするため。

重要な違い

move(x, y, "right")

これだけでは、今回の関数では外側の x と y は更新されない。

x, y = move(x, y, "right")

こちらは移動後の座標を受け取り、変数を更新する。

連続移動では、前の移動結果を次の処理へ引き継ぐことが重要。

⸻

⑤ リストとfor文による移動の自動化

今日は、移動命令を1行ずつ書く方法から、リストとfor文を使う方法へ発展した。

これまでの書き方

x, y = move(x, y, "right")
x, y = move(x, y, "up")
x, y = move(x, y, "left")

この方法では、移動するたびに関数呼び出しを記述する必要がある。

リストとfor文を使う方法

commands = ["right", "up", "left"]
for command in commands:
    x, y = move(x, y, command)

各部分の役割

コード	意味
commands	移動命令を保存する変数
[]	リスト
"right"	右への移動命令
for	繰り返し処理
command	取り出した1つの移動命令
in commands	リストから順番に要素を取り出す
move()	指定された方向へ移動後の座標を計算する

for文の処理

for command in commands:
    x, y = move(x, y, command)

これは、リストの中から移動命令を1つずつ取り出し、順番に move() を実行する処理。

例えば、

commands = ["right", "up", "up"]

なら、右 → 上 → 上の順番で移動する。

リストとfor文を組み合わせることで、複数の移動命令をまとめて処理できる。

⸻

⑥ for文を使った座標計算

今日の問題

x = 2
y = 2
commands = ["left", "up", "right"]
for command in commands:
    x, y = move(x, y, command)
print(x, y)

回答

① for文の役割：「順番に繰り返している」

② 最終座標：(2, 3)

両方とも正解。

実行の流れ

順番	命令	座標
初期位置	—	(2, 2)
1回目	left	(1, 2)
2回目	up	(1, 3)
3回目	right	(2, 3)

今回、移動命令を順番に処理する仕組みを理解し、最終座標も正しく計算できた。

今日の重要な成果

前回までは関数を連続して呼び出す仕組みに課題があったが、今回はfor文を使った連続移動でも正しい結果を導けた。

関数の戻り値と繰り返し処理を組み合わせる理解が進んだ。

⸻

⑦ 障害物判定の基礎

今日は、TARS-miniが障害物に衝突しないようにする処理を学習した。

今回の状況

* ロボットの現在位置：(2, 2)
* 障害物の位置：(3, 2)
* 移動命令：右へ1マス

右へ移動すると障害物と同じ位置になるため、移動を禁止する必要がある。

学習したコード

x = 2
y = 2
obstacle = (3, 2)
next_x = x + 1
next_y = y
if (next_x, next_y) != obstacle:
    x = next_x
    y = next_y
print(x, y)

各部分の意味

コード	役割
obstacle	障害物の座標
next_x	移動予定のX座標
next_y	移動予定のY座標
!=	2つの値が等しくないか確認
if	条件が成立した場合に処理を実行

処理の流れ

1. 現在位置は (2, 2)。
2. 右へ1マス進んだ場合の座標を計算する。
3. 移動予定の座標は (3, 2) になる。
4. 障害物の座標 (3, 2) と比較する。
5. 同じ位置なので、移動を実行しない。
6. 現在位置 (2, 2) を維持する。

移動する前に、移動先が安全かどうか確認している。

⸻

⑧ 比較演算子 == と != の違い

等しい場合

a == b

a と b が等しい場合は True になる。

等しくない場合

a != b

a と b が異なる場合は True になる。

今回の例

next_position = (3, 2)
obstacle = (3, 2)

比較結果：

next_position == obstacle
# True
next_position != obstacle
# False

今日の間違い

問題では、最終座標を (2, 2) と正しく回答した。

しかし、理由を「等しくないから」と説明した。

正しくは、移動先と障害物の座標が等しいため、!= がFalseになり、移動処理が実行されなかったということ。

今後の課題

== と != の違いを確実に覚える。

* ==：等しい
* !=：等しくない

特に、条件式がTrueになる場合とFalseになる場合を正しく判断できるようにする。

⸻

⑨ 今日の理解度評価

学習内容	評価	状況
X・Y座標の計算	◎	全問正解
関数の連続呼び出し	◎	正しく理解
returnと代入	◎	役割を説明できた
リストの基本	○〜◎	移動命令の管理方法を理解
for文	◎	繰り返し処理を説明できた
for文による連続移動	◎	最終座標を正しく回答
障害物判定	○	最終座標は正解
==と!=	△	比較の意味を混同
VS Codeでの実装	未実施	次回の課題

今日の主な成果

1. 関数の戻り値を次の移動へ引き継ぐ仕組みを正しく理解できた。
2. for文で複数の移動命令を処理するコードを読めた。
3. 連続移動の座標を正しく計算できた。
4. 障害物判定の基本的な仕組みを学習した。

一方、比較演算子の条件判定には復習が必要。

⸻

⑩ TARS-miniの開発進捗

これまでに実装・動作確認した機能

* X・Y座標による位置管理
* 上下左右4方向への移動
* if・elifによる移動方向の判定
* move()関数による移動処理
* returnによる座標更新
* 関数を3回連続して呼び出す移動

今回、新しく学習した内容

* 移動命令をリストで管理する考え方
* for文で移動処理を繰り返す仕組み
* 移動予定座標の計算
* 障害物との座標比較
* 衝突を防ぐための条件分岐

今後実装する機能

1. リストとfor文による連続移動
2. 障害物の配置
3. 障害物との衝突判定
4. マップの境界判定
5. 目的地の設定
6. 経路探索
7. GitHubでの成果物管理

今回はスマホでの学習だったため、新しい機能の実装は次回に持ち越す。

⸻

⑪ 次回の学習内容

次回はVS Codeで tars_mini.py の続きを開発する。

第1段階：比較演算子の復習

== と != の違いを確認する。

第2段階：for文の実装

移動命令をリストにまとめ、複数回の移動を自動で実行する。

第3段階：障害物判定の実装

移動先に障害物が存在する場合、その位置へ移動しないようにする。

第4段階：動作確認

障害物がない場合と、障害物がある場合の両方をテストする。

第5段階：Git・GitHub

進捗に応じて、作成したコードをGitで管理する。

⸻

⑫ 今後の学習方針

学習の中心は、TARS-miniを使ったPython・AIロボティクスのソフトウェア実装とする。

進め方は従来どおり、

1. 既習事項の検索練習
2. 処理の仕組みを理解
3. 自力でコードを記述
4. VS Codeで実行
5. 結果を確認
6. 間違いを修正

という順番を継続する。

Pythonの実装力が安定してきた段階で、C++・Linux・ROS2・Gazebo・OpenCVなどを段階的に導入する。

2027年秋の東京ロボティクスなどの長期インターンに向けて、GitHubで説明できる成果物を増やしていく。

長期的には、HondaなどのAI・ロボティクス開発職への就職を目指す。

⸻

⑬ 今日のまとめ

今日は、関数・return・リスト・for文を組み合わせ、複数の移動命令を処理する仕組みを理解できた。

特に、前回まで課題だった連続移動の座標計算を正しく回答できた点は成果だった。

新しく学んだ障害物判定では、最終座標は正しく求められたものの、!= の条件が成立するかどうかの判断に課題が残った。

次回は、まず比較演算子を復習し、VS Codeでfor文と障害物判定を実装する。

TARS-miniを、単純な移動プログラムから、周囲の状況に応じて行動を判断できる小さな自律移動シミュレーターへ発展させていく。

# 2026年11月17日｜Python・TARS-mini開発 学習レジュメ

## ① 今日の学習概要

今日は、AI・ロボティクス開発に向けた作品「TARS-mini」のPython学習を進めた。

前回の学習では、コードを読んで理解することはできても、何も見ずに書けるかは別の問題だと分かった。

そのため、今回は**完成コードを最初から見ずに、自分の記憶を使ってPythonの処理を組み立てること**を重点目標とした。

### 今日の学習内容

1. `move()` 関数の自力実装
2. `if`・`elif` による条件分岐
3. リストによる移動命令の管理
4. `for` 文による連続移動
5. 関数の引数と戻り値
6. 障害物判定と比較演算子

今回はコードの記述練習と読解を行い、VS Codeでの動作確認は実施していない。

---

## ② move()関数の自力実装

### 問題

次の仕様を満たす `move()` 関数を、何も見ずに書く。

- 引数：`x`、`y`、`command`
- `right`：X座標を1増やす
- `left`：X座標を1減らす
- `up`：Y座標を1増やす
- `down`：Y座標を1減らす
- 最後に更新した座標を返す

### 最初に自力で書いたコード

```python
def move(x, y, command):
    x = x + 1 "right"
    x = x - 1 "left"
    y = y + 1 "up"
    y = y - 1 "down"
return x, y
```

### 自力でできたこと

- `def` を使用した関数の定義
- 引数 `x`、`y`、`command` の指定
- 上下左右の座標計算
- `return x, y` の記述

### 間違えたこと

条件分岐の `if`・`elif` を書き忘れた。

例えば、

```python
x = x + 1 "right"
```

はPythonとして正しい構文ではない。

「右という命令の場合にX座標を増やす」と表現するには、条件式を記述する必要がある。

```python
if command == "right":
    x = x + 1
```

また、最初の回答では `return` の字下げも正しくなかった。

関数の中で実行する処理は、関数定義よりも内側に字下げする。

### 評価

**関数の基本構造と座標計算は記憶できていたが、条件分岐を含めた自力実装は未完成だった。**

---

## ③ if・elifの修正練習

最初の回答を修正するため、右方向の条件分岐を例として確認した。

```python
if command == "right":
    x = x + 1
```

その後、残りの3方向を自力で記述した。

### 自力で修正したコード

```python
elif command == "left":
    x = x - 1
elif command == "up":
    y = y + 1
elif command == "down":
    y = y - 1
```

3方向とも正しく記述できた。

### 完成形

```python
def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "left":
        x = x - 1
    elif command == "up":
        y = y + 1
    elif command == "down":
        y = y - 1

    return x, y
```

### ポイント

- `if`：最初の条件を確認する
- `elif`：それまでの条件が成立しなかった場合、次の条件を確認する
- `==`：左右の値が等しいか比較する
- `return`：関数の処理結果を返す

今回のように移動方向が4種類ある場合は、`if` と `elif` を組み合わせることで、指定された方向の処理を実行できる。

### 評価

**最初は条件分岐を忘れたが、基本形のヒントを確認した後は残り3方向を自力で書けた。**

今後は、ヒントなしで最初から `if`・`elif` を使えるか確認する。

---

## ④ リストとfor文による連続移動

次に、複数の移動命令をまとめて処理するコードを書いた。

### 問題の条件

- 初期座標：`(0, 0)`
- 移動命令：右 → 上 → 上 → 左
- 移動命令をリストに保存する
- `for` 文を使って移動する
- 最終座標を表示する

### 最初の回答

```python
(0, 0)

command = [right, up, ,up, left]

for move in move:

print(x, y)
```

### 最初の回答で間違えたこと

**1. 初期座標を変数に代入していなかった**

```python
(0, 0)
```

だけでは、変数 `x` と `y` に値は保存されない。

正しくは、

```python
x = 0
y = 0
```

とする。

**2. リストの文字列に引用符がなかった**

```python
command = [right, up, ,up, left]
```

では、`right` や `up` が文字列として扱われない。また、カンマが1つ余分にある。

正しくは、

```python
commands = ["right", "up", "up", "left"]
```

とする。

**3. for文の繰り返し対象を間違えた**

```python
for move in move:
```

では、何のリストから命令を取り出すのか正しく指定できていない。

今回の処理では、`commands` というリストから移動命令を取り出す必要がある。

---

## ⑤ for文の修正練習

説明を受けた後、初期座標とリスト、for文をもう一度記述した。

### 修正後の自力回答

```python
x = 0
y = 0

commands = ["right", "up", "up", "left"]

for command in commands:
    move(command)
```

### 正しく修正できた部分

- 初期座標を変数に代入できた
- 文字列を使ってリストを作成できた
- `for command in commands:` を記述できた
- for文の中に関数呼び出しを書けた

### 残った問題

```python
move(command)
```

では、関数に必要な引数が足りない。

今回の `move()` 関数は、

```python
def move(x, y, command):
```

と定義されている。

したがって、呼び出す際には現在の座標と移動命令の3つを指定する必要がある。

さらに、移動後の座標を次の処理に引き継ぐため、戻り値を変数に代入する。

### ヒントを受けて回答した内容

```python
x, y = move(x, y, command)
```

引数の `x`、`y`、`command` はすべて正しく回答できた。

### 評価

**リストとfor文は修正段階で自力記述できたが、関数の引数と戻り値を組み合わせる部分にはヒントが必要だった。**

---

## ⑥ 完成した連続移動コード

今日の学習内容をまとめると、次のようになる。

```python
x = 0
y = 0

commands = ["right", "up", "up", "left"]

for command in commands:
    x, y = move(x, y, command)

print(x, y)
```

このコードは、前述の `move()` 関数を定義した後に実行する。

### 実行の流れ

| 順番 | 命令 | 座標 |
|---|---|---|
| 初期位置 | — | (0, 0) |
| 1回目 | right | (1, 0) |
| 2回目 | up | (1, 1) |
| 3回目 | up | (1, 2) |
| 4回目 | left | (0, 2) |

予想される最終出力は、

```text
0 2
```

となる。

### 重要な仕組み

```python
for command in commands:
```

で、リストから命令を1つずつ取り出す。

```python
x, y = move(x, y, command)
```

で、現在位置と移動命令を関数へ渡し、返された新しい座標を保存する。

この2行を組み合わせることで、複数の移動命令を順番に実行できる。

**ただし、今回はこの完成コードを最初からヒントなしで書けたわけではない。**

---

## ⑦ 障害物判定の学習

続いて、ロボットが障害物に衝突しないようにする条件分岐を学習した。

### 問題の設定

```python
x = 2
y = 2

obstacle = (3, 2)

next_x = x + 1
next_y = y
```

ロボットは右へ1マス移動しようとしている。

現在位置は `(2, 2)`、移動予定の位置は `(3, 2)`。

障害物も `(3, 2)` にあるため、移動を禁止する必要がある。

### 最初の回答

```python
command == "left"
command != "right"
```

### 間違いの原因

比較演算子は使用できていたが、比較する対象を間違えた。

今回必要なのは、移動方向が左か右かの判定ではない。

**移動予定の座標と障害物の座標が同じかどうかを判定すること**が目的だった。

---

## ⑧ 障害物判定の修正

移動予定の座標と障害物を比較することを確認した。

```python
if (next_x, next_y) ① obstacle:
```

①に入る比較演算子を考える問題では、

```python
!=
```

と正しく回答した。

### 完成したコード

```python
if (next_x, next_y) != obstacle:
    x = next_x
    y = next_y
```

### 処理の意味

`!=` は「等しくない」という比較演算子。

今回の場合、

```python
(3, 2) != (3, 2)
```

は `False` になる。

移動先と障害物が同じ位置にあるため、if文の中は実行されない。

結果としてロボットは元の位置にとどまる。

### 評価

**条件式の比較対象は自力で選べなかったが、対象を示された後は `!=` を正しく選択できた。**

次回は、比較対象と比較演算子の両方を自分で考える必要がある。

---

## ⑨ True・Falseの確認

最後に、比較演算子の理解を確認した。

### 問題

```python
if (4, 2) != (3, 2):
```

この条件は `True` と `False` のどちらになるか。

### 回答

`True`

**正解。**

理由は、2つの座標が異なるため。

### 比較演算子の整理

| 演算子 | 意味 | 例 |
|---|---|---|
| `==` | 等しい | `3 == 3` → True |
| `!=` | 等しくない | `3 != 4` → True |

障害物判定では、移動先と障害物が異なる場合だけ移動できるようにする。

---

## ⑩ 今日の理解度評価

今回は、単純な正答率ではなく、ヒントなしで書けたかどうかを基準に評価した。

| 学習内容 | 評価 | 自力実装の状況 |
|---|---|---|
| `def` による関数定義 | ○ | 最初から記述できた |
| X・Y座標の増減 | ◎ | 4方向とも正確 |
| `if`・`elif` | △ | 最初は忘れ、ヒント後に修正 |
| `return` | ○ | 内容は正解、字下げに課題 |
| 変数への代入 | ○ | 修正後に自力記述 |
| リスト | ○ | 修正後に自力記述 |
| `for` 文 | ○ | 基本構文を自力で修正 |
| 関数の引数 | △ | ヒントが必要 |
| 戻り値の代入 | △ | ヒントが必要 |
| 障害物判定 | △ | 比較対象を間違えた |
| `!=` の意味 | ○ | 最後の確認問題は正解 |

### 現在の実力

**比較的できていること**

- 関数の基本的な定義
- 座標の増減計算
- 変数への代入
- リストの作成
- 基本的なfor文の構文
- True・Falseの簡単な判定

**まだ定着していないこと**

- 条件分岐を最初から自力で書く
- for文と関数を組み合わせる
- 引数と戻り値を正しく扱う
- 障害物判定の条件式をゼロから組み立てる
- 複数の処理をまとめて完成コードにする

現段階では、既習コードの一部は自力で再現できるが、複数の要素を組み合わせた実装には支援が必要。

---

## ⑪ TARS-miniの現在の進捗

### VS Codeで実装済み

- 上下左右4方向の `move()` 関数
- X・Y座標の更新
- 3回連続の移動
- `print()` による座標表示

以前の学習では、実際に `(2, 4)` と表示されることを確認した。

### 学習したが、実装・動作確認は未実施

- 移動命令をリストにまとめる
- for文で移動を自動化する
- 障害物の位置を設定する
- 障害物との衝突を防ぐ条件分岐

### 今後追加する機能

1. リストとfor文による連続移動
2. 障害物との衝突判定
3. マップの境界判定
4. 2次元マップの表示
5. 目的地の設定
6. 経路探索
7. GitHubでの成果物管理

---

## ⑫ 次回の学習方針

次回は新しい文法を増やすより、**既習内容をヒントなしで再現する練習**を優先する。

### 第1段階：move()関数の再現

完成コードを見ずに、上下左右の条件分岐を含む関数を作成する。

**完了条件：**

- `def`・`if`・`elif`・`return` を正しく使用する
- 座標の増減を正しく記述する
- 字下げが正しい

### 第2段階：for文の再現

初期座標と移動命令のリストを設定し、for文で連続移動させる。

**完了条件：**

- リストを正しく作成する
- for文を自力で書く
- `move(x, y, command)` に必要な引数を渡す
- 戻り値を `x, y` に代入する

### 第3段階：障害物判定

移動予定の座標と障害物を比較し、移動の可否を判断する。

**完了条件：**

- 比較する対象を自分で選べる
- `==` と `!=` を使い分ける
- 条件がTrue・Falseのどちらになるか説明できる

### 第4段階：VS Codeで実行

上記のコードを実装し、動作を確認する。

エラーが発生した場合は、原因を考えて修正する。

---

## ⑬ 今後の学習方法の改善

今回の学習から、**コードを理解する能力と、自分で書く能力を分けて評価する必要がある**と分かった。

今後は、次の4段階で記録する。

| 段階 | 到達度 |
|---|---|
| レベル1 | コードを読めば理解できる |
| レベル2 | ヒントがあれば書ける |
| レベル3 | 何も見ずに書ける |
| レベル4 | 自分で応用・設計できる |

現在は、基礎的な処理ではレベル2〜3に到達している部分がある一方、複数の処理を組み合わせる課題ではレベル1〜2の部分が残っている。

最終目標はレベル4。

そのため、次回以降は次の学習サイクルを採用する。

1. まず何も見ずにコードを書く
2. 間違えた箇所だけヒントを確認する
3. 自力で修正する
4. VS Codeで実行する
5. 翌日以降にもう一度、何も見ずに書く

**一度正しく書けただけで習得済みとは判断せず、別の日にも再現できるか確認する。**

---

## ⑭ 今日の総括

11月17日は、TARS-miniの既習コードを自力で再現する練習を行った。

最初の回答では、関数の条件分岐やfor文の書き方に間違いがあった。

一方、ヒントを確認すると、`elif` による座標更新、リストの作成、for文の構文を正しく修正できた。

障害物判定では比較する対象を間違えたものの、比較対象を確認した後は `!=` を正しく選択でき、最後のTrue・Falseの問題にも正解した。

### 今日の結論

**Pythonの各文法について一定の理解はあるが、複数の要素を組み合わせたコードを何も見ずに書く実装力は、まだ発展途上にある。**

今後は学習範囲を急いで広げず、関数・条件分岐・for文・戻り値を自分で組み合わせられるようにする。

TARS-miniを継続して制作しながら、将来のC++・ROS2・自律ロボット開発につながる基礎的な実装力を身につける。

# 2026年11月18日｜Python・TARS-mini開発 学習レジュメ

## ① 今日の学習概要

今日は、自律移動ロボットの基礎プログラム「TARS-mini」の開発に向けて、Pythonの自力実装練習を行った。

前回に引き続き、完成したコードを読んで理解するだけでなく、**何も見ずに自分でコードを組み立てられるようになること**を重点目標とした。

### 学習した内容

1. `move()` 関数の自力実装
2. `if`・`elif` による条件分岐
3. Pythonのインデント（字下げ）
4. リストとfor文による連続移動
5. 関数の戻り値と代入
6. 障害物判定と比較演算子
7. 現在座標と移動予定座標の違い

今回はチャット上でコードを記述・修正する練習を行った。VS Codeでの実装や動作確認は行っていない。

---

## ② move()関数の自力実装

### 問題

上下左右に移動するPythonの関数 `move()` を、何も見ずに記述する。

仕様は以下のとおり。

- 引数は `x`、`y`、`command`
- `right`：X座標を1増やす
- `left`：X座標を1減らす
- `up`：Y座標を1増やす
- `down`：Y座標を1減らす
- 最後に更新した座標を返す

### 最初の回答

```python
def move(x, ,y ,command):
  if command == "right"
   x = x + 1
  elif command == "left"
   x = x - 1
  elif command == "up"
   y = y + 1
  elif comand == "down"
   y = y - 1
return x,y
```

### 正しく書けた部分

- `def` による関数定義
- `if` と `elif` を使った条件分岐
- 上下左右4方向の座標計算
- `return` を使うという発想

特に、11月17日は最初の回答で条件分岐を書き忘れていたが、今日はヒントなしで `if`・`elif` を思い出せた。

これは前回からの明確な進歩だった。

### 間違えた部分

**① 引数のカンマ**

```python
def move(x, ,y ,command):
```

`x` と `y` の間にカンマが余分にあった。

正しくは、

```python
def move(x, y, command):
```

となる。

**② 条件式の末尾のコロン**

`if` や `elif` の最後に `:` を付け忘れた。

```python
if command == "right":
```

Pythonでは、条件式の後にコロンが必要。

**③ 変数名のスペルミス**

```python
elif comand == "down"
```

`comand` ではなく、`command` と書く。

**④ インデント**

`return x, y` の位置が関数の外側になっていた。

Pythonでは、インデントによって処理の所属が決まる。

---

## ③ move()関数の修正練習

間違いを指摘された後、もう一度関数を自力で書き直した。

### 修正後の回答

```python
def move(x,y,command):
  if command == "right":
  x = x + 1
  elif command == "left":
  x = x - 1
  elif command == "up":
  y = y + 1
  elif command == "down":
  y = y - 1
  return x,y
```

この段階で、引数、コロン、変数名、returnの位置は改善した。

ただし、`if`・`elif` の内側の処理が正しく字下げされていなかった。

### 正しい完成コード

```python
def move(x, y, command):
    if command == "right":
        x = x + 1
    elif command == "left":
        x = x - 1
    elif command == "up":
        y = y + 1
    elif command == "down":
        y = y - 1

    return x, y
```

### インデントの整理

- `def`：最も外側
- `if`・`elif`：関数の内側
- 座標の更新処理：if・elifのさらに内側
- `return`：if・elifと同じ位置

### 評価

**条件分岐と座標計算は自力で再現できたが、Pythonの文法を完全に正しく記述する力には課題が残った。**

特にインデントは次回も復習が必要。

---

## ④ リストとfor文による連続移動

次に、`move()` 関数を繰り返し呼び出すコードを書いた。

### 問題の条件

- 初期座標：`(1, 1)`
- 移動方向：右 → 右 → 上 → 左
- 移動命令をリストに保存する
- for文で順番に処理する
- 最後に座標を表示する

### 自力で書いたコード

```python
x = 1
y = 1

commands = ["right", "right", "up", "left]
for command in commands:
      move(x, y, command)

print(x,y)
```

### 正しく書けた部分

- `x = 1`、`y = 1` による初期化
- リストの基本的な構造
- `for command in commands:` の記述
- `move()` に3つの引数を渡す処理
- `print(x, y)` による表示

### 間違えた部分

**① 文字列を閉じる引用符**

```python
commands = ["right", "right", "up", "left]
```

最後の `"left"` を閉じる引用符が不足していた。

正しくは、

```python
commands = ["right", "right", "up", "left"]
```

となる。

**② 関数の戻り値を受け取っていない**

```python
move(x, y, command)
```

この書き方では関数を呼び出すだけなので、今回のプログラムでは外側の `x` と `y` が更新されない。

正しくは、

```python
x, y = move(x, y, command)
```

とする。

### 評価

**リストとfor文の基本構造はヒントなしで書けたが、戻り値を変数に代入する処理を忘れていた。**

---

## ⑤ returnと代入の違い

今回、特に混同した内容。

### 修正問題

```python
for command in commands:
    # ここに移動処理を書く
```

関数の戻り値を受け取るコードを書くように求められたが、最初は次のように回答した。

```python
return x, y
```

これは、関数の中から結果を返す処理。

今回必要なのは、すでに作成した関数の戻り値を受け取る処理だった。

### 正しいコード

```python
for command in commands:
    x, y = move(x, y, command)
```

### 役割の違い

| コード | 役割 |
|---|---|
| `return x, y` | 関数から結果を返す |
| `move(x, y, command)` | 関数を呼び出す |
| `x, y = move(...)` | 返された値を変数に代入する |

例えば、

```python
x = 1
y = 1

x, y = move(x, y, "right")
```

とした場合、`move()` は右へ1マス進んだ座標 `(2, 1)` を返す。

その結果を受け取ることで、

```python
x = 2
y = 1
```

に更新される。

### 今日の再確認

説明を受けた後、

```python
① = move(x, y, command)
```

の空欄に `x, y` と正しく回答できた。

### 評価

**説明を受ければ理解できるが、何も見ずに自力で記述する段階では、returnと代入を混同することがある。**

今後の重点課題とする。

---

## ⑥ 連続移動コードの完成形

今日の学習内容を正しいコードにまとめると、次のようになる。

```python
x = 1
y = 1

commands = ["right", "right", "up", "left"]

for command in commands:
    x, y = move(x, y, command)

print(x, y)
```

※ 前述の `move()` 関数を定義した後に使用する。

### 座標の変化

| 順番 | 移動命令 | 座標 |
|---|---|---|
| 初期位置 | — | (1, 1) |
| 1回目 | right | (2, 1) |
| 2回目 | right | (3, 1) |
| 3回目 | up | (3, 2) |
| 4回目 | left | (2, 2) |

予想される最終出力は、

```text
2 2
```

となる。

このコードは学習内容を整理した完成例であり、今日VS Codeで実行したものではない。

---

## ⑦ 障害物判定の自力実装

続いて、移動先に障害物が存在する場合、移動を禁止する処理を考えた。

### 問題

```python
x = 2
y = 2

obstacle = (3, 2)

next_x = x + 1
next_y = y
```

ロボットは右へ1マス移動しようとしている。

障害物は `(3, 2)` にあるため、移動先と重なる。

### 最初の回答

```python
if command != "right"
   x = x + 1
```

### 間違えた原因

今回は移動方向を判断する問題ではなく、**移動先と障害物の座標を比較する問題**だった。

`command != "right"` は「移動命令がrightではない」という意味になる。

しかし、今回のコードでは `command` は定義されていない。

また、条件式の末尾に `:` が必要だった。

### 正しい考え方

比較する対象は、

```python
(next_x, next_y)
```

と、

```python
obstacle
```

である。

この2つが異なる場合だけ移動する。

---

## ⑧ 障害物判定の修正練習

次のコードの空欄を埋める問題に取り組んだ。

```python
if (next_x, next_y) ① obstacle:
    x = ②
    y = ③
```

### 回答

- ① `!=`
- ② `x + 1`
- ③ `y + 1`

①の比較演算子は正解。

しかし、②と③では、移動予定の座標を代入するという処理を理解できていなかった。

### 正しいコード

```python
if (next_x, next_y) != obstacle:
    x = next_x
    y = next_y
```

### 処理の流れ

1. 次に移動する位置を計算する
2. 移動先と障害物の位置を比較する
3. 異なる場合だけ移動を許可する
4. 現在の座標を移動先の座標で更新する

### 重要なポイント

```python
x = next_x
```

は、計算済みの移動予定座標を現在の座標へ代入する処理。

```python
x = x + 1
```

は、現在のX座標を1増やす処理。

今回の問題では、すでに `next_x` と `next_y` が用意されているため、その値を使用する。

### 評価

**比較演算子の選択はできたが、現在座標と移動予定座標の関係を十分に理解できていなかった。**

---

## ⑨ 座標更新に関する間違い

次に、代入の意味を確認する問題に取り組んだ。

### 問題

```python
x = 2
y = 2

next_x = 2
next_y = 3

obstacle = (5, 5)

if (next_x, next_y) != obstacle:
    x = next_x
    y = next_y

print(x, y)
```

### 自分の回答

`(4, 5)`

理由は「元の座標 `(2, 2)` に移動予定座標 `(2, 3)` を足すから」と考えたため。

### 正しい答え

`(2, 3)`

今回のコードでは、現在位置に移動予定座標を足しているわけではない。

```python
x = next_x
y = next_y
```

によって、変数の値を置き換えている。

### 足し算と代入の違い

```python
x = next_x
```

は代入。

```python
x = x + next_x
```

は足し算をしてから代入する処理。

これらはまったく異なる。

### 評価

**代入と加算の違いを混同していたことが、今回の学習で明確になった。**

---

## ⑩ 代入の再確認

最後に、代入を理解できたか確認した。

### 問題

```python
x = 5
next_x = 8

x = next_x

print(x)
```

### 回答

`8`

**正解。**

`x = next_x` により、`x` の値が5から8に更新される。

5と8を足して13になるわけではない。

この確認問題では正しく理解できた。

ただし、翌日以降に再びヒントなしで回答できるか確認する必要がある。

---

## ⑪ 今日の理解度評価

| 学習内容 | 評価 | 状況 |
|---|---|---|
| 関数の基本構造 | ○ | ヒントなしで再現 |
| if・elif | ○ | 前回より改善 |
| 上下左右の座標計算 | ◎ | 正確に記述 |
| インデント | △ | 修正後も間違いが残った |
| リスト | ○ | 引用符のミスあり |
| for文 | ○ | 基本構文を自力記述 |
| 関数の引数 | ○ | 3つの引数を指定できた |
| 戻り値の代入 | △ | returnと混同 |
| 障害物判定 | △ | 比較対象にヒントが必要 |
| 比較演算子 `!=` | ○ | ヒント後に正答 |
| 座標の更新 | △ | 加算と代入を混同 |
| 単純な代入 | ○ | 最後の問題は正解 |

### 前回から改善した点

11月17日には最初の回答で `if`・`elif` を忘れていたが、今日は最初から使用できた。

また、リストとfor文をほぼ自力で書けた。

### 現在の課題

- インデントを正しく書く
- `return` と戻り値の代入を区別する
- 現在座標と移動予定座標を区別する
- 条件式で何を比較すべきか判断する
- 複数の処理をヒントなしで組み合わせる

**コードの構造を思い出す力は改善しているが、処理の意味を正確に理解して組み立てる部分には課題が残る。**

---

## ⑫ TARS-miniの開発状況

### これまでにVS Codeで実装した機能

- `move()` 関数
- 上下左右4方向への移動
- 座標の更新
- 複数回の移動
- `print()` による結果表示

以前の学習では、実際に `(2, 4)` と表示されることを確認した。

### 学習済み・実装未確認

- 移動命令のリスト管理
- for文による連続移動
- 障害物の位置設定
- 移動予定座標の計算
- 障害物との衝突判定

今回の学習では、これらのコードを自力で書く練習をしたが、VS Codeへの追加実装はまだ行っていない。

### 今後の開発予定

1. リストとfor文を実装
2. 障害物判定を実装
3. 2次元マップを作成
4. マップの境界判定を実装
5. 目的地を設定
6. 経路探索を実装
7. GitHubで成果物を管理
8. C++・ROS2などへ段階的に発展

---

## ⑬ 次回の学習方針

次回も新しい文法の追加より、既習事項の定着を優先する。

### 優先順位①：代入とreturnの復習

次の違いを説明し、自力で書けるようにする。

```python
return x, y
```

```python
x, y = move(x, y, command)
```

```python
x = next_x
```

### 優先順位②：インデントの復習

`def`、`if`、`elif`、`for` の内側に、処理を正しく配置する。

### 優先順位③：move()関数の自力実装

ヒントなしで上下左右4方向の関数を書き、文法上の間違いをなくす。

### 優先順位④：連続移動の実装

リストとfor文を使用し、戻り値を正しく受け取る。

### 優先順位⑤：障害物判定

移動先と障害物を比較する条件式を、自分で考えて記述する。

---

## ⑭ 今後の学習方法

今後も、以下の順番で学習する。

1. 既習事項を何も見ずに思い出す
2. 自分でコードを書く
3. 間違えた箇所を確認する
4. ヒントを使って修正する
5. 完成コードを理解する
6. 別の日にもう一度自力で再現する

評価は次の4段階に分ける。

| レベル | 状態 |
|---|---|
| 1 | コードを見れば理解できる |
| 2 | ヒントがあれば書ける |
| 3 | 何も見ずに書ける |
| 4 | 自分で設計・応用できる |

現在は基礎文法の一部でレベル3に近づいているが、関数・繰り返し・条件分岐を組み合わせる部分ではレベル2の段階にある。

今後は、ヒントを減らしながらレベル3を安定させ、最終的に自分で処理を設計できるレベル4を目指す。

---

## ⑮ 今日の総括

11月18日は、TARS-miniのPythonコードを自力で再現する練習を行った。

前回と比較して、`if`・`elif` を最初から書けるようになり、リストとfor文の基本構造もほぼ自力で記述できた。

一方、`return` と代入の違い、インデント、障害物判定、現在座標と移動予定座標の関係には課題が残った。

特に、`x = next_x` を足し算だと考えてしまったことで、代入の仕組みを改めて確認する必要があると分かった。

最後の代入問題では正解できたが、一度の正答だけで習得したとは判断しない。

### 今日の結論

**Pythonの基本的な文法を思い出す力は向上している。しかし、複数の処理を組み合わせ、何も見ずに正しく実装する能力はまだ発展途上である。**

今後は学習範囲を急いで広げず、関数・条件分岐・for文・戻り値・代入の理解を優先する。

TARS-miniを継続して開発しながら、将来のC++・ROS2・自律ロボットシステム開発に必要な実装力を段階的に身につけていく。

11月25日｜Python・TARS-mini 学習レジュメ

① 今日の学習内容

Pythonの基礎を復習し、TARS-miniの移動処理と障害物判定について学習した。

学習テーマ

* 関数の定義と呼び出し
* 引数・return・代入
* 座標の更新
* 障害物判定

② 学習成果と課題

できたこと

* move_up() でY座標を1増やす処理を記述できた。
* return x, y を正しく書けた。
* 障害物がある場合に移動しない理由と最終座標を正しく回答できた。

課題

* 関数に不要な if や引数を追加してしまった。
* x, y = move_up(x, y) を最初から自力で書けず、ヒントが必要だった。
* 関数の定義・呼び出し・戻り値の代入をさらに定着させる必要がある。

③ 今後の学習方針

Python基礎40％・TARS-mini制作60％を目安に並行して進める。

学習の基本的な流れは次のとおり。

1. Pythonの基礎文法を学ぶ。
2. 小さな問題を自力で解く。
3. TARS-miniで実際に使用する。
4. VS Codeで実行・デバッグする。
5. 後日、ヒントなしで再現する。

今後は関数・条件分岐・繰り返し処理・クラスなどを段階的に学び、TARS-miniの障害物回避や経路探索へ発展させる。

④ 次回の目標

* move_up() を定義から呼び出しまで自力で書く。
* return と代入を正しく使い分ける。
* for文による連続移動を復習する。

最終目標は、Python基礎を定着させながらTARS-miniを自力で制作し、その経験をC++・ROS2によるロボティクス開発につなげること。
　
11月30日｜Python・TARS-mini 学習レジュメ

① 今日の学習内容

最新版ロードマップに沿って、Python基礎の自力実装を練習した。

学習テーマ

* 関数の定義と呼び出し
* 引数・return・戻り値の代入
* 関数を複数回呼び出す処理
* ロボットの座標更新

② 関数の自力実装

ロボットを右に1マス移動させる move_right() 関数を、ヒントなしで正しく記述できた。

def move_right(x, y):
    x = x + 1
    return x, y

評価：◎

関数の定義・引数・座標更新・return・インデントを正しく書けた。

③ 関数の呼び出しと戻り値

右へ2回移動するコードの作成に取り組んだ。

最初は関数の定義を繰り返したり、未定義の next_x を使用したりして、呼び出し方を正しく書けなかった。

その後、ヒントを使って次のコードを記述できた。

x, y = move_right(x, y)

ただし、2回呼び出す課題では for 文を不要に追加したり、x = x + 2 と関数呼び出しを組み合わせたりした。

正しい完成コード

x = 2
y = 3
x, y = move_right(x, y)
x, y = move_right(x, y)
print(x, y)

実行した場合の出力は 4 3。

評価：△

戻り値を代入する基本形は書けたが、関数を目的に応じて呼び出す力はまだ定着していない。

④ 連続移動の理解

最後に、move_right() を3回呼び出すコードの最終座標を考えた。

初期座標 (1, 1) から3回右へ移動するため、最終座標は (4, 1)。

ヒントなしで正解できた。

関数を繰り返した場合の座標計算は理解できている。

⑤ 今日の理解度評価

学習項目	評価
関数の定義	◎ 自力で正解
引数の指定	◎
return	◎
インデント	◎
関数の呼び出し	△
戻り値の代入	△
連続移動の座標計算	◎

今回はスマホでのコード記述練習であり、VS Codeでの実行確認は行っていない。

⑥ 次回の学習方針

1. 関数の定義と呼び出しを区別する。
2. x, y = move_right(x, y) をヒントなしで書く。
3. 関数を複数回呼び出す処理を自力実装する。
4. 習得状況に応じて、for文や障害物判定に応用する。

今日の総括

関数の定義をヒントなしで正しく記述できたことは成果だった。一方、関数を呼び出し、戻り値を受け取って次の処理へつなげる部分には課題が残った。

今後もPython基礎とTARS-mini制作を並行し、単なるコードの理解ではなく、自分で考えて実装できる力を身につけていく。


12月2日｜Python・TARS-mini 学習レジュメ

① 学習内容

* 関数の呼び出しと戻り値の代入
* 連続移動による座標更新
* if文によるマップの境界判定
* 比較演算子（<・>）の復習

② 学習成果

* x, y = move_down(x, y) をヒントなしで正しく記述できた。
* 関数を2回呼び出す連続移動に成功。
* Y座標が0未満にならない仕組みを理解できた。
* if x < 9: の処理結果を正しく予測できた。

③ 今後の課題

* if文の条件式を自力で組み立てる力が不足している。
* 比較する変数と数値を正しく選ぶ練習が必要。
* 境界判定をTARS-miniに実装する必要がある。

④ 次回の学習予定

10×10マップを題材に、上下左右の境界判定を自力で記述する。その後、障害物判定と組み合わせ、ロボットがマップ外や障害物へ移動しない処理を実装する。

総括： 関数の呼び出しと戻り値の代入は前回から改善した。一方、条件式の自力実装は引き続き課題。Python基礎とTARS-mini制作を並行して進める。

# 12月3日｜Python・TARS-mini開発 学習レジュメ

## ① 今日の学習内容

PCを使用して、TARS-miniの10×10マップにおける境界判定を実装した。

**学習テーマ**
- 関数・引数・returnの復習
- `if` と比較演算子（`<`・`>`）
- 上下左右の移動処理
- マップ外への移動防止
- VS Code・PowerShellでの動作確認

## ② 実装した機能

10×10マップの座標範囲を `0〜9` として、上下左右の移動関数を作成した。

```python
def move_right(x, y):
    if x < 9:
        x = x + 1
    return x, y

def move_left(x, y):
    if x > 0:
        x = x - 1
    return x, y

def move_up(x, y):
    if y < 9:
        y = y + 1
    return x, y

def move_down(x, y):
    if y > 0:
        y = y - 1
    return x, y
```

## ③ 動作確認の結果

| 移動方向 | 通常移動 | 境界で停止 |
|---|---|---|
| 右 | 成功 | 成功 |
| 左 | 成功 | 成功 |
| 上 | 成功 | 成功 |
| 下 | 成功 | 未確認 |

右・左・上方向は、マップの端で座標が変化しないことを確認できた。

下方向は `(4, 1)` → `(4, 0)` の移動に成功した。

## ④ 今日の成果と課題

**成果**
- `move_left()` と `move_down()` の条件式を自力で記述できた。
- 関数の呼び出しと戻り値の代入を実践できた。
- VS CodeからPythonプログラムを実行できた。
- 境界判定の基本的な仕組みを理解できた。

**課題**
- `<` と `>` の使い分けに一部ヒントが必要だった。
- インデントの正確さをさらに高める。
- 下端で停止するテストが未完了。
- 障害物判定・ゴール判定は未実装。

## ⑤ 次回の学習予定

1. 下端 `(4, 0)` で停止するか確認する。
2. 上下左右の移動関数を整理する。
3. 障害物判定を追加する。
4. GitHubに変更内容をコミットする。

## ⑥ 総括

**TARS-mini v0の上下左右の移動関数を作成し、右・左・上方向の境界判定と下方向の通常移動を確認できた。**

以前課題だった関数の呼び出しや戻り値の代入にも改善が見られた。一方、条件式の自力実装には引き続き復習が必要。

今後はPython基礎の復習とTARS-mini制作を並行し、障害物判定・ゴール判定・pytestの実装へ進む。

# 12月4日｜Python・TARS-mini開発レジュメ

## ① 今日の学習内容
- Pythonの関数・条件分岐・戻り値の復習
- 10×10マップの境界判定
- 障害物との衝突防止処理の実装
- Git・GitHubによるコード管理

## ② 実装成果

上下左右4方向の境界判定をすべて動作確認した。

右移動の `move_right()` に障害物判定を追加し、以下の3つのテストに成功。

- 障害物がある場合：`(2, 2)` で停止
- 障害物がない場合：`(3, 2)` へ移動
- マップ右端の場合：`(9, 2)` で停止

`and` と `!=` を使い、境界と障害物の両方を確認する処理を実装した。

## ③ GitHubへの反映

`git add` → `git commit` → `git pull --rebase` → `git push` を実行。

最初のpushは失敗したが、リモートの更新を取り込んで解決し、**GitHubへの反映に成功した。**

## ④ 成果と課題

**成果**
- 移動関数の自力実装力が向上。
- 関数の呼び出しと戻り値の代入を実践。
- 境界判定と障害物判定を組み合わせられた。
- GitHubへのコミット・pushを完了。

**課題**
- `<`・`>` の使い分けに復習が必要。
- 現在座標と移動予定座標の区別を定着させる。
- 障害物判定のコードは一部ヒントを使って完成した。

## ⑤ 次回の学習予定

1. 左・上・下にも障害物判定を追加する。
2. 移動関数の重複を整理する。
3. 10×10マップの表示とゴール判定を実装する。
4. pytestによる自動テストの入門を進める。

**総括：** TARS-mini v0の基本移動・境界判定を完成させ、右方向の障害物判定まで実装できた。GitHubへの反映も完了。次回は障害物判定を4方向に拡張する。


## 12月6日｜Python・TARS-mini学習レジュメ

**学習時間：90分（45分×2）**

### 学習内容
- 左・上・下方向の障害物判定を実装・確認。
- 上下左右4方向の移動・障害物・境界判定テストに成功（12/12）。
- `if`、`and`、`!=`、`<`、`>=` の使い方を復習。
- GitHubへのcommit・push完了。

### 成果と課題
関数の定義、座標計算、条件分岐、戻り値の処理をほぼ自力で実装できた。一方、境界条件の比較演算子には復習が必要。

### 次回
ゴール到達判定の実装と動作確認。

## 12月7日｜Python・TARS-mini学習レジュメ

**学習時間：45分**

### 学習内容
- pytest 9.2.0をインストール。
- `assert` による期待値と実行結果の比較を学習。
- 障害物判定と境界判定の自動テストを2本作成。
- pytestで2本とも成功（2 PASSED）。
- GitHubへのcommit・push完了。

### 成果と課題
12月の目標であるpytest入門と自動テスト2本を達成。課題は、移動先と期待される最終座標の区別を定着させること。

### 次回
pytestの自力実装を復習し、TARS-miniのゴール到達判定を実装する。

## 12月9日｜Python・TARS-mini学習レジュメ

**学習時間：45分**

### 学習内容
- `for` 文と `range()` による繰り返し処理を復習。
- ロボットを右方向に4回移動させる処理を自力実装。
- 障害物がある場合の停止動作を確認。
- pytestで6本の自動テストすべて成功。
- GitHubへのcommit・push完了。

### 成果と課題
`for` 文を使った連続移動を自力で実装できた。

課題は、座標の変化を正確に予測することと、`assert` でタプルを比較する際の括弧の付け方。

### 次回
`for` 文とゴール判定を組み合わせ、`break` による繰り返しの終了処理を学習する。


## 12月10日｜Python・TARS-mini学習レジュメ

**学習時間：45分**

### 学習内容
- `break` による繰り返し処理の終了を学習。
- `for` 文と `check_goal()` を組み合わせ、ゴール到着時の自動停止を実装。
- `if result:` による条件分岐を復習。
- pytestで7本の自動テストすべて成功。
- GitHubへのcommit・push完了。

### 成果と課題
ゴールに到着したら自動停止する機能を実装できた。

課題は、関数の戻り値（座標と真偽値）の違い、`if` の条件式、Pythonのインデントを正確に書くこと。

### 次回
リストを使った複数方向の移動命令を実装し、pytestで動作を確認する。

12月17日｜Python・TARS-mini学習レジュメ

学習時間：45分

学習内容

* リストとfor文による繰り返し処理を復習。
* if・elif・elseの違いを学習。
* 右・上・左の3方向への連続移動を実装。
* 関数の定義と呼び出しの違いを復習。

成果と課題

リストを使った移動処理を実装できた。課題は条件分岐の書き方と関数の呼び出し方の定着。変更後の移動結果は再確認が必要。

次回

移動結果の確認、下方向の追加、pytestによる自動テスト、GitHubへの保存。

## 12月18日｜Python・TARS-mini学習レジュメ

**学習時間：45分**

### 学習内容
- リストと`for`文を使った連続移動を復習。
- `if`・`elif`による上下左右4方向の移動を完成。
- 移動後の座標計算と文字列の比較を確認。
- pytestで8本の自動テストすべて成功。
- GitHubへのcommit・push完了。

### 成果と課題
4方向の移動命令をリストで管理し、正しく実行できた。課題は座標計算の正確さと、条件分岐・関数の呼び出し方の定着。

### 次回
複数の障害物をリストで管理する機能を実装し、pytestで動作を検証する。
