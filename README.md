# レッドハウス予約 (大倉山スタジオ レッドハウス)

貸しスタジオの予約通知メールを Gmail から読み込んで、返信済み/未返信を一覧にする身内用ページ。

- URL: https://redhouse.muddys-games.com/ (前の muddys-games.com/redhouse/ からは自動でうつす。検索に出さない)
- ログイン: Google (OAuth クライアントは みつるのアカウントの Google Cloud プロジェクト、テストユーザーに studio.red.house2013@gmail.com)
- 通知: `notify/code.txt` を スタジオのアカウントの Apps Script「予約通知」に貼って使う(30分ごとにチェック)
- 集計: 「集計」タブで、週ごと(月〜日、月の初めと終わりで区切る)と月の、件数・時間・金額を出す。料金は `index.html` の `RATE`
