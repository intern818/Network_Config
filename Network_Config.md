# 网络配置

## 桥接模式
- 虚拟机直接连接外部物理网络的模式，主机起到了网桥的作用，在这种模式下，虚拟机可以直接访问外部网络，并且对于外部网络是可见的

## NAT 模式
- 虚拟机与主机构建一个专用的网络，并通过虚拟网络地址转换（NAT）设备对IP进行转换，虚拟机通过共享主机IP可以访问外部网络，但是外部网络无法访问虚拟机
  
## 仅主机模式
- 虚拟机与主机共享一个专用网络，与外部网络无法进行通信

## 服务器网络修改为静态IP
> vim /etc/sysconfig/network-scripts/ifcfg-eno1(ifcfg-ens33)    #最后一个文件不同linux系统可能会有所不同。
> ![plain](./Pic/plain.png)  
#最后一项可任意修改，前三项需要与服务器子网地址相同
``` 
BOOTROTO = "static"  # 使用静态ip的模式
ONBOOT = yes        # 开机时是否启用此网络
保存文件
service network restart  # 重启网络
ifconfig # 观看网络配置，看是否成功修改为静态ip
```
## 配置主机名称
- 首先使用`hostname`命令查看主机名，可以使用`hostnamectl set-hostname newname`实现主机名称的实时修改，也可以在`vim/etc/hostname`文件里进行修改(这里修改后需要重启服务器)
> - Linux:使用`vim etc/hosts`命令，在该文件中添加主机IP地址和主机名，方便进行连接。
> - Win:在`C:\Windows\System32\drivers\etc\hosts`文件中添加服务器IP地址和主机名，保存文件文件后，后续主机和服务器可以直接使用 ping <主机名>，方便后续进行远程登陆和连接。

> 接下来可以在`shell`中使用`ssh root@<主机名/IP>`登录服务器。 #`root`是登入身份，也可使用其他用户身份进行登录。
> ![explain](./Pic/explain.png) 
> #在这里输入`yes`,接下来输入密码即可正确登录。

> 以上是使用命令行方式进行登录，为了更简易的操作可以使用`Xshell`软件实现远程连接和`XTFP`软件实现文件传输。
> 如图<img src="./Pic/Congiure.png" alt="con" style="display: block; margin: 0 auto; width: 500px;"/>
> 任意输入想要的名称，主机写入IP地址，或者已经修改好静态IP的主机名。
> 如图<img src="./Pic/fig.png" alt="fig" style="display: block; margin: 0 auto; width: 500px;"/>
> 再从`用户身份验证`中输入用户名和密码后，即可便捷连接服务器。