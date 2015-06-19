# iDoulist 教程: 如何导出到本地?

输出到本地命令行/.md 文件

应用实例:

导入豆列 http://www.douban.com/doulist/38390646/  
导入后, iDoulist 显示两本图书已存(20150619访问)
![Book listed in iDoulist](https://github.com/Frank-the-Obscure/iDoulist/blob/master/misc/output-CLI.png)

点击`输出到命令行`, 命令行输出为:
```
$ python iDoulist.py
iDoulist: 导出的豆列包含以下书籍
http://book.douban.com/subject/1139336/
http://book.douban.com/subject/25724948/
```

点击`输出到文件`, 命令行输出提示:
```
iDoulist: 书籍列表已被导出为 iDoulist.md
```
生成 iDoulist/iDoulist.md, 内容为:
```
# iDoulist: 导出的豆列包含以下书籍 

http://book.douban.com/subject/1139336/

http://book.douban.com/subject/25724948/

```