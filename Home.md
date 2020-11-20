Welcome to the TLE wiki!

SteamOS:
```
git clone git@github.com:communityus/CommunityUs.git data
cd data
git submodule update --init --recursive
git submodule foreach --recursive git checkout main
```
```
sudo apt install libxml2 memcached expat libexpat-dev libncursesw5-dev openssl libssl-dev mysql-server
mysql-workbench
libmysqlclient-dev?
nginx 
```
jessie backports
```
sudo apt -t jessie-backports install sendmail java8-sdk
```
Moose errors -> just keep rebuilding until all are resolved then builds fine.
```

```
move nginx stuff where it already is
```
/etc/nginx/sites-enabled/default
cp -r * /var/www/html/
```

`game.js` also menu, library, feeds (smd)
- https://github.com/communityus/var/search?q=lacunaexpanse