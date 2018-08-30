Welcome to the NettyStudy wiki!
# 创建项目
首先创建了netty-parent项目，项目有Client和Server两个子模块
添加了相关依赖后，还需要添加exec-maven-plugin插件才能通过命令行执行项目
添加插件时，pom.xml的自动提示不是很好，从http://www.springframework.org/dtd/spring-beans-2.0.dtd下载了dtd文件，添加到XML Catalog中

配置完后，先在根目录下运行mvn clean package构建项目
然后分别在Server和Client文件夹下运行mvn exec:java
运行成功

##将项目上传到github上
先在根目录下git init 
```
 playcrab@bogon  ~/code/JavaCode/NettyPractice  git init
Initialized empty Git repository in /Users/playcrab/code/JavaCode/NettyPractice/.git/
 playcrab@bogon  ~/code/JavaCode/NettyPractice   master  git add .
 playcrab@bogon  ~/code/JavaCode/NettyPractice   master ✚  git commit -m "netty practice first commit"
```
然后在github上创建项目
拷贝ssh路径
在终端执行
playcrab@bogon  ~/code/JavaCode/NettyPractice   master  git remote add origin git@github.com:PennShawn/NettyStudy.git
 playcrab@bogon  ~/code/JavaCode/NettyPractice   master  git push -u origin master
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
因为换电脑了，ssh没加上去
vi id_rsa.pub时文件内空格去不掉，或者有特殊字符，sshkey格式不对，
之后用cat id_rsa.pub复制后添加
 ✘ playcrab@bogon  ~/code/JavaCode/NettyPractice   master  git push -u origin master
To github.com:PennShawn/NettyStudy.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:PennShawn/NettyStudy.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
。。。
是因为远程库有README文件
git pull --rebase origin master后就可以push了