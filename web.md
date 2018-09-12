* [[cms]]<br>

> SSlリダイレクト対応

1.baserCMSの管理画面で「システム管理＞サイト基本設定」より<br>
管理画面SSL設定　●SSL通信を利用する<br>

2.httpd.confにhttpsのリダイレクト設定追加<br>
 SSL http to https  2018.9.5<br>
 RewriteEngine on<br>
 RewriteCond %{HTTPS} off<br>
 RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]<br>

3.httpdのリスタート<br>
service httpd restart<br>
