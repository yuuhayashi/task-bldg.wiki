Welcome to the task-bldg wiki!

# Plateau 3D都市データをOSMに反映させるための「タスク管理」ポータル

[http://surveyor.mydns.jp/task-bldg/](http://surveyor.mydns.jp/task-bldg/)

![task-bldg_01](https://user-images.githubusercontent.com/4383607/183314618-e509e5c9-b6ad-48b7-b072-cd36c8569894.png)


## ポータルサイトの使い方

まずは、 [タスク管理ポータル](http://surveyor.mydns.jp/task-bldg/) にアクセスしてください。


### 1. アカウントの登録

![task-bldg_login](https://user-images.githubusercontent.com/4383607/183314994-30184ac0-2b39-4e97-8929-6fab902b1263.png)

ログイン画面が表示されるので「新規登録はこちら」をクリック

![task-bldg_register](https://user-images.githubusercontent.com/4383607/183315121-88cd87b8-5fe9-4f8f-b14a-95801384a44d.png)

- 「マッパー名」にOpenStreetMapでのユーザ名を入力してください。
- 「パスワード」には任意のパスワードを入力してください。（タスク管理ポータル内でのパスワードになります。）
- 「メールアドレス」にはOpenStreetMapに登録しているメールアドレスを入力してください。（OSMアカウントの存在確認に使用します。タスク管理ポータルではメールアドレスを表示することはありません）

### 2. ログイン

登録したマッパー名とパスワードでログインしてください。

### 3. Plateauデータをダウンロードする

![task-bldg_selectCity](https://user-images.githubusercontent.com/4383607/183315516-8b738b4a-db3d-4b0b-beac-c6fc60336a36.png)

- 地図上のアイコンまたは自治体リストから興味のある地区を選択します

![task-bldg_selectMesh](https://user-images.githubusercontent.com/4383607/183315580-bfd9e5c6-423c-45f6-af96-865516515874.png)

- 地図上のアイコンまたはメッシュリストから興味のあるメッシュを選択します

![task-bldg_tasks](https://user-images.githubusercontent.com/4383607/183315658-80179fe5-eac5-46e7-a17f-64aab20c5486.png)

- 「ダウンロード」で選択したメッシュのPLATEAUデータを取得できます。

------

このサイトではPlateauで配布されているファイル単位を「タスク」とし、それぞれのタスクの作業進捗を管理するものです。

タスクの基本的な進行は、「タスク予約」→「編集完了」→「検証(OK)」というフェーズで進めます。

![TaskStatus](https://user-images.githubusercontent.com/4383607/183530449-a6b6a074-0202-4528-8326-ca1e16e8caa7.png)

### 4. 担当する地区を登録する

- 編集を行う前に「タスク予約」で宣言を行います。

![task-bldg_reserve](https://user-images.githubusercontent.com/4383607/183425767-cd5fd3b1-f3bf-4cb5-973e-55d228b26941.png)

- コメントを入力することもできます。

### 5. OSMの編集を行う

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

