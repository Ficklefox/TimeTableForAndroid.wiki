デザインについて<br>
Activityは3つ<br>
・一日画面(DayActivity)今日の時間割について説明。メモ情報も表示。Listviewによって実装？<br>
・一覧画面(TableActivity)一週間の時間割一覧。一覧から編集も可能。Gridviewによって実装？<br>
・編集画面(EditActivity)時間割の編集と教室移動及び休講情報<br>
通知機能Notification<br>
ウィジェット(作れたら)<br>

Binding回りはAdapterが重要<br>
MVVMforAndroidという公開ライブラリみたいなのがあるのでそっち使うのもあり<br>
通知はテンプレ通りに使えばバックグラウンド上には残る？(電源切った後は残らない<br>
SQliteで全情報を書き込んでおかないとタスクキルされて消える<br>