centos：
yum install python-setuptools && easy_install pip
yum install git

git clone -b manyuser https://github.com/shadowsocksr/shadowsocksr.git

执行完毕后此目录会新建一个shadowsocks目录，其中根目录的是多用户版（即数据库版），子目录中的是单用户版。

根目录即 ./shadowsocksr
子目录即 ./shadowsocksr/shadowsocks