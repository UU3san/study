あかり暗記カード・学習アプリ 高校入試 漢字・4択 追加パッチ
対象: https://github.com/UU3san/study (main)

1. ZIPを解凍する。
2. GitHubのstudyリポジトリのルートで Add file → Upload files。
3. 解凍した kanji-entrance フォルダと subjects.json をアップロード。
   subjects.json は上書き、kanji-entrance/index.html は新規作成。
   既存科目やフォルダは削除しないこと。
   もし現在の subjects.json が更新されている場合は、同梱版で上書きせず
   現在版に id: kanji-entrance の項目だけを追加してください。
4. Commit changes を押す。
5. https://uu3san.github.io/study/ を再読み込みする。
   メニューに表示されない場合はページを更新し、必要なら
   https://uu3san.github.io/study/kanji-entrance/ を直接開く。

既存の保存キーやホームHTML、service-worker.jsには変更を加えません。
新コースの学習記録は独立したlocalStorageキー akari_kanji_entrance_v1 に保存。
既存の復活コード機能には未統合です。コース内のJSON保存・復元を利用してください。
既存の科目一覧は公開GitHubの確認できた内容を再構成しています。
原PDF68問の問題文・選択肢・下線・正答・全選択肢の漢字を収録。
2014〜2023年度の問題は改題・再構成を含みます。県の二次利用規定をご確認ください。
