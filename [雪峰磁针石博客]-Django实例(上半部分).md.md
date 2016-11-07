[TOC]

* 英文书籍： Django by Example - 2015
* 代码地址： https://github.com/guinslym/django-by-example-book
* 基于python3 linux。
* 13章 部署 https://www.packtpub.com/sites/default/files/downloads/Django_By_Example_GoingLive.pdf
* 书评 http://www.judymax.com/archives/1138

## 参考资料

PythonJava单元白盒单元测试群144081101

python开发自动化测试群291184506

商务合作微信：pythontesting

    相关文档下载地址：https://bitbucket.org/xurongzhong/python-chinese-library/downloads

    完稿日期：



## 博客

### 安装

安装django，顺利的话"pip3 install django"即可。

可能没有python3，需要下载安装，以centos为例，rpm安装的python3可能发生No module named '_sqlite3'错误。


```
#!python

# yum install readline-devel tk-devel tcl-devel  openssl-devel   sqlite-devel

# tar xzvf Python-3.5.2.tgz
# cd Python-3.5.2

# ./configure --prefix=/opt/python3.5
```

再配置环境变量，python3就ok了。centos6的pip可能要python版本配置。


校验django安装


```
#!python

[test@public01 ch01]$ python3
Python 3.5.2 (default, Oct 11 2016, 15:46:25)
[GCC 4.8.5 20150623 (Red Hat 4.8.5-4)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import django
>>> django.VERSION
(1, 10, 2, 'final', 0)
```
