## ポータルサイトの使い方

まずは、 [タスク管理ポータル](http://surveyor.mydns.jp/task-bldg/) にアクセスしてください。


### １. Plateauデータをダウンロードする

![task-bldg_selectCity](https://user-images.githubusercontent.com/4383607/183315516-8b738b4a-db3d-4b0b-beac-c6fc60336a36.png)

- 地図上のアイコンまたは自治体リストから興味のある地区を選択します

![スクリーンショット 2023-10-07 15 55 53](https://github.com/yuuhayashi/task-bldg/assets/4383607/442dd9d7-1150-484d-ae5a-bece34a266f9)

- 緑色のアイコンはすでに編集済みの地域
- 黄色のアイコンは編集予約されている地域（編集中）
- 白色のアイコンは、まだ編集が行われていない地域
 - 地図上のアイコンまたはメッシュリストから興味のあるメッシュを選択します

![スクリーンショット 2023-10-07 16 00 38](https://github.com/yuuhayashi/task-bldg/assets/4383607/0aafd972-d8a3-4381-aaaf-1b6372829c78)

- 「ダウンロード」で選択したメッシュのPLATEAUデータを取得できます。

------

### 2. 担当する地区を登録する

- 編集を行う前に「タスク予約」で宣言を行います。

![スクリーンショット 2023-10-07 15 28 02](https://github.com/yuuhayashi/task-bldg/assets/4383607/b6cd86a5-2cb8-42ad-9de3-833e97a2733a)

- 「編集予約」ボタンをクリック

![スクリーンショット 2023-10-07 15 30 36](https://github.com/yuuhayashi/task-bldg/assets/4383607/2e1fe57f-dd45-448d-8b66-8a706f68b02b)

- 「編集者」の欄に、編集を行うユーザのOSMアカウント名を入力してください。

- コメントを入力することもできます。

- 入力したら、「編集者登録」ボタンをクリック

![スクリーンショット 2023-10-07 15 36 31](https://github.com/yuuhayashi/task-bldg/assets/4383607/e4fc247a-8304-47cd-8af0-d35462f68219)

- タスクアイコンが黄色の RESERVED に変わります。


### ３. OSMの編集を行う

- 「ダウンロード」したファイルを使ってOpenStreetMapの編集をおこなう。（参照: [citygml-osmの使い方](https://github.com/yuuhayashi/citygml-osm/wiki/How_to_use)）


### 6. 編集完了の登録を行う

- 編集がおわったら「編集完了」で「変更セットNo」を登録します。

![task-bldg_done](https://user-images.githubusercontent.com/4383607/183426818-cc6e027c-480e-4543-968e-8b14f1012d2c.png)

- 「変更セットNo」を入力してください
- 「コメント」を入力することも可能です。

----------------------------------

### 7. 検証を行う

- 他のマッパーが編集したタスクを「検証」することができます。"検証"は、最新の"編集者"と異なるマッパーが実行する必要があります。

- 「検証(NG)」の場合は「コメント」を入力する必要があります。

![task-bldg_ng](https://user-images.githubusercontent.com/4383607/183530173-064c5567-9e9f-4556-a1a6-5f4d9cba1609.png)

- 「検証(NG)」を行うと、タスクは「受付状態」に戻り、タスクの編集を受け付けられる状態になり、検証者が「編集」を行うことができるようになります。

- 「検証(OK)」を行うと、タスクが「完了」したことになります。

