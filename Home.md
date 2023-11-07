Welcome to the task-bldg wiki!

|<img width="720" alt="task-bldg-top" src="https://github.com/yuuhayashi/task-bldg/assets/4383607/77c2f95f-454d-41d7-9402-8cd27164da4f">|
|:-:|

# Plateau 3D都市データをOSMに反映させるための「タスク管理」ポータル

[http://surveyor.mydns.jp/task-bldg/](http://surveyor.mydns.jp/task-bldg/)

|<img width="720" alt="task-bldg_01" src="https://user-images.githubusercontent.com/4383607/183314618-e509e5c9-b6ad-48b7-b072-cd36c8569894.png">|
|:-:|

このサイトではPlateauで配布されているファイル単位を「タスク」とし、それぞれのタスクの作業進捗を管理するものです。

タスクの基本的な進行は、「タスク予約」→「編集完了」→「検証(OK)」というフェーズで進めます。

![TaskStatus](uml/TaskStatus.png)

---

## ポータルサイトの使い方

このサイトの使い方は、

→ [サイトの利用方法](HowToUse) にアクセスしてください。


## 起動方法

- `task-bldg-0.0.0.war` を起動

	```
	java -jar task-bldg-0.0.0.war
	```

- Webブラウザから `http://localhost:8083/task-bldg/` にアクセスする。


## システム構築

### リバースプロキシの設定

- nginxを利用したリバースプロキシの設定例

`/etc/nginx/conf.d/default.conf`

	```
	server {
    server_name    surveyor.mydns.jp;

    proxy_set_header    Host    $host;
    proxy_set_header    X-Real-IP    $remote_addr;
    proxy_set_header    X-Forwarded-Host       $host;
    proxy_set_header    X-Forwarded-Server    $host;
    proxy_set_header    X-Forwarded-For    $proxy_add_x_forwarded_for;

	  location / {
	        root /var/www/html;
	        index   index.html index.htm;
	  }
	
	  location /task-bldg/ {
	        proxy_pass    http://192.168.0.203:8083/task-bldg/;
	        proxy_redirect  http://192.168.0.203:8083/task-bldg/ http://surveyor.mydns.jp/task-bldg/;
	  }
	:
	```

## 内部仕様

[内部仕様](Specification)


## 顕在化した問題点

[Issues](https://github.com/yuuhayashi/task-bldg/issues)