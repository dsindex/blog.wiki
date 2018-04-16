- [nginx unit](http://unit.nginx.org/)

- simple instruction(centos 7)
```
git clone https://github.com/nginx/unit
sudo yum install php-devel php-embedded
cd unit
./configure
./configure php
./configure python
make all
DESTDIR=/data1/user/unit/install/ make install

mkdir conf
mkdir www
vi conf/start.json conf/wsgi.json

cd install/sbin
./unitd --modules ../build --state ../build

cd ../
curl -X PUT -d @/data1/user/unit/conf/start.json --unix-socket /data1/user/unit/install/sbin/control.unit.sock http://localhost/

curl --unix-socket /data1/user/unit/install/sbin/control.unit.sock http://localhost:8300

http://localhost:8300/

```

- [nginx unit example](https://github.com/timtegeler/nginx-unit-example)