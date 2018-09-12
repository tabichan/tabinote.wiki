> redmine のPermission と 500 error の対応メモ

http://www.to-software.net/?p=28


cd /usr/share/redmine/

rake db:migrate RAILS_ENV="production"
rake tmp:cache:clear
rake tmp:sessions:clear 