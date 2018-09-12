[[cms]] 

> SSlリダイレクト対応

1.baserCMSの管理画面で「システム管理＞サイト基本設定」より
管理画面SSL設定　●SSL通信を利用する
2.httpd.confにhttpsのリダイレクト設定追加

 ### SSL http to https  2018.9.5###
 RewriteEngine on
 RewriteCond %{HTTPS} off
 RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]

3.httpdのリスタート
service httpd restart
