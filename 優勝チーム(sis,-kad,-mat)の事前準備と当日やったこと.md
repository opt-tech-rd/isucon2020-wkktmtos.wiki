# LGTMだったチューニングポイント：
### ・indexを貼ったらよくなった（理由は？）
`→mysql -uisucon torb -e 'ALTER TABLE reservations ADD KEY event_id_and_sheet_id_user_id_idx (event_id, sheet_id, user_id)'`
- 3つのidを合わせたものをプライマリーキーとして、ユニークな値で検索すると早くなる？

***

### ・getEventsの実装を改善した
select * from sheets, select * from reservationを↓のようなクエリに変更
`SELECT　s.id,s.rank,s.num,s.price,r.id,r.event_id,r.sheet_id,r.user_id,r.reserved_at,r.canceled_at FROM sheets s　LEFT JOIN (SELECT * FROM reservations r WHERE event_id=? AND canceled_at is null) r on s.id = r.sheet_id`

### ・CSV出力が遅い時は、DBから直接CSV吐けば良さそう
/admin/api/reports/events/:id/sales のCSV出力が遅いので、CSV出力をDBからCSVとして直接吐くように変更しようと思って時間不足

### ・スロークエリを排除したらよさそう
　どうやってスロークエリどうか判断する？
　リクエスト数が大量になりそうなものは要注意（ボトルネック）

### ・行ロックも不必要なのはなくした（行ロックとは）

### ・MySQLの設定変更するとISUしそう（具体的な内容はわからない）


***

その他
・getEventsの最適化でGoと死ぬかもしれない
・飯は簡単なものがいい
***
