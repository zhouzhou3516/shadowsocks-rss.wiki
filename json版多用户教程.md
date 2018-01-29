# 基本库安装
centos：  
yum install python-setuptools && easy_install pip  
yum install git  
# 获取源码
git clone -b manyuser https://github.com/shadowsocksr/shadowsocksr.git  

执行完毕后此目录会新建一个shadowsocks目录，其中根目录的是多用户版（即数据库版），子目录中的是单用户版。  

根目录即 ./shadowsocksr  
子目录即 ./shadowsocksr/shadowsocks  

# 服务器端配置
cd ~/shadowsocksr
bash initcfg.sh  

shadowsocksr目录内，对userapiconfig.py里以下内容进行相应修改：  

> API_INTERFACE = 'mudbjson' #修改接口类型  
> SERVER_PUB_ADDR = '127.0.0.1' #修改生成vps对应的公网IP  

接着，通过使用脚本mujson_mgr.py添加端口及相应的加密、协议、混淆等配置，具体方法通过执行以下命令查看该脚本的说明及提示：
python mujson_mgr.py

Example：
`python mujson_mgr.py -a -u user_02 -p 10002 -k password -m aes-256-cfb -O origin -t 200  `
-t 200 可用200G流量  