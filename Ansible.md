### 引用

### 原理
* ssh 复制远离
* 配置yml文件
> yml一种类似于xml的标签语言，有良好的可读性，和语言的良好交互，使用语言的数据类型，易于实现。  

#### yml配置方法
webservers.yml

- name: install nginx
  apt: name=nginx

#### ansible任务执行过程
```
1. 相同任务并发执行
2. 下一个任务执行前会等到所有上一次的任务执行结束后再开始
3. ansible会按照配置任务的顺序来执行

```

	aaa
	bbb
*cc*

**dd**

[reflink](http://www.baidu.com)

[baidu][bd]
[bd]: http://www.baidu.com
### 使用方法

### 

any question contact <bosswanghai@gmail.com>