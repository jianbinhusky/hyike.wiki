# 为了还能用上Google搜索
--------
> 某度已经搜索不到相关关键字了，简单记录以备后需

## 买一个国外的VPS
> [目前用的主机提供商Hostdare...](http://hostdare.com/)
## Ubuntu安装Shadowsocks服务
> ### 安装pip
`sudo apt install python3-pip`
> ### 安装Shadowsocks
`pip3 install https://github.com/shadowsocks/shadowsocks/archive/master.zip`  
 
> 安装成功查看版本验证   

`sudo ssserver --version`   
> ### 创建配置文件    

> 创建Shadowsocks配置文件所在文件夹      
`sudo mkdir /etc/shadowsocks`   
   
> 创建配置文件   

`sudo vim /etc/shadowsocks/config.json`   
> 内容格式   
   
{  

    "server":"Your vps server IP",
    "server_port":You want to use pore 8388,
    "local_address": "127.0.0.1(user default)",
    "local_port":1080(use default), 
    "password":"Your client connect password",
    "timeout":300,
    "method":"aes-256-cfb",    
    "fast_open": false
}

> ### 启动服务  
`ssserver -c /etc/shadowsocks/config.json`  

> ### 配置Systemd管理Shadowsocks  

> 新建Shadowsocks管理文件  
  
`sudo vim /etc/systemd/system/shadowsocks-server.service`  
> 复制内容：  
  
[Unit]   
Description=Shadowsocks Server  

After=network.target   

[Service]   

ExecStart=/usr/local/bin/ssserver -c /etc/shadowsocks/config.json 
  
Restart=on-abort   

[Install]   

WantedBy=multi-user.target   


> 设置开机启动Shadowsocks  
   
`sudo systemctl enable shadowsocks-server`   

> 启动Shadowsocks  

`sudo systemctl start shadowsocks-server`
    
## 下载安装shadowsocks客户端

### 这里搜集了win/mac/android 三种客户端   
### 在客户端里配置与服务端配置文件对应的连接信息  
### 一切都正常情况下就可以尽情Google了
