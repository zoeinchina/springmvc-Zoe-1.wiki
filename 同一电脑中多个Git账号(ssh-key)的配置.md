以Github和OSChina为例

1. 创建第一个密钥
>ssh-keygen -t rsa -C "******@***.***"

2. 连续三次回车，默认保存ssh key 密钥到/.ssh 文件夹中

3. 将密钥内容(.pub文件)添加到github 服务器的SSH配置中

4. 新建文件夹gitOSChina，并创建第二个密钥
>ssh-keygen -t rsa -C "******@***.***"

5. 保存ssh key 密钥到/.ssh/gitOSChina 文件夹中

6. 将密钥内容(.pub文件)添加到gitOSChina 服务器的SSH配置中

7. 在/.ssh 文件夹中新建config 文件（没有后缀名），并添加如下配置：

    > \#github configuration  
    > Host github.com  
    >     HostName github.ibm.com  
    >     IdentityFile ~/.ssh/id_rsa  
    >     User youremailforgithub@xxx.com  
	      
    > \#gitoschina configuration  
    > Host git.oschina.net  
    >     HostName git.oschina.net  
    >     IdentityFile ~/.ssh/gitOSChina/id_rsa  
    >     User youremailforgitoschina@xxx.com  

8. 验证
    > ssh -t git@github.com  
    返回成功信息为： Hi youname! You've successfully authenticated, but Github does not provide shell access.
    
    > ssh -T git@git.oschina.net  
    返回成功信息为： Welcome to Git@OSC, yourname!

好了，这样就可以同时连接多个git服务器而不用担心ssh key的问题了。