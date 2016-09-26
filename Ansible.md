### 文档
[ansible入门](https://www.gitbook.com/book/ansible-book/ansible-first-book/details)


### 原理

1） 将本地的文件复制到远端所有服务器； 2） 需要在远程服务器中执行一个个命令；

### 使用方法

##### copy模块
使用copy模块，可以将本地文件一键复制到远程服务器； -a后跟上参数，参数中指定本地文件和远端路径；

```
ansible myservers -m copy -a "src=/opt/app/bin/transfer.tar dest=~/"
```

**warning**

ansible通过ssh登录到远程服务器后，并不执行.bash_profile来设置用户自定义的环境变量；如果我们需要管理的目标服务器的路径不同，就不能直接写绝对路径，也不能写变量替换的路径；

比如：针对服务器A的目标复制路径为 /opt/app/user1/bin ,服务器B的目标复制路径为/opt/app/user2/bin; 这两个路径在各自的服务器中的路径变量都设置为$bin; 但在copy模块中，我们不能直接使用dest = $bin/； 路径设置一般放在.bashrc /.bash_profile文件，但ansible模块登录后并不加载这两个文件；

解决方法： 针对这种情况，可以将dest路径设置为~/，都复制到用户目录，后续再通过远程脚本处理；

##### 远程命令
远程执行命令的模块有command、shell、scripts、以及raw模块；

`command 模块`

command模块为ansible默认模块，不指定-m参数时，使用的就是command模块；

comand模块比较简单，常见的命令都可以使用，但其命令的执行不是通过shell执行的，所以，像这些 "<", ">", "|", and "&"操作都不可以，当然，也就不支持管道；

```
显示远程路径：

ansible myservers  -a 'pwd'
10.6.143.38 | success | rc=0 >>
/home/rduser
10.6.143.53 | success | rc=0 >>
/home/rduser
10.6.143.37 | success | rc=0 >>
/home/rduser

```

缺点：不支持管道，就没法批量执行命令；


`shell 模块`

如果需要使用自定义的环境变量，就需要在最开始，执行加载自定义脚本的语句；

* 语句较少

```
ansible myservers  -a ". .bash_profile;ps -fe |grep sa_q" -m shell

```

* 语句较多

```
如果在远程待执行的语句比较多，可写成一个脚本，通过copy模块传到远端，然后再执行；但这样就又涉及到两次ansible调用；对于这种需求，ansible已经为我们考虑到了，script模块就是干这事的；

```


`scripts 模块`

使用scripts模块可以在本地写一个脚本，在远程服务器上执行：

```
ansible myservers  -m script -a "/opt/app/target.sh"

```

`执行playbooks`

远程批量命令执行的另外一种方式是用playbooks；


##### playbooks

Playbooks are Ansible’s configuration, deployment, and orchestration language. DSL

playbooks采用yml文件格式配置

* 配置yml文件
> yml一种类似于xml的标签语言，有良好的可读性，和语言的良好交互，使用语言的数据类型，易于实现。  

`格式`

```
模块明: 参数  <==>  -m 模块名  -a "参数名"
```

配置方法
webservers.yml

  name: install nginx
  apt: name=nginx

* ansible任务执行过程

1. 相同任务并发执行
2. 下一个任务执行前会等到所有上一次的任务执行结束后再开始
3. ansible会按照配置任务的顺序来执行

##### python 中使用playbooks
...
