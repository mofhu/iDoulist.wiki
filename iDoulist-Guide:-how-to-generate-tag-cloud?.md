# iDoulist 教程: 如何生成豆列标签云?

一图胜千言, 豆列内容的可视化可以让我们快速了解一个豆列的主题.    
加载书籍列表之后, 点击`输出豆列标签云`按钮, iDoulist 将会按照书籍列表中每本书被全部豆瓣网友标记的标签数量之和作图.

输出图片为 `iDoulist/iDoulist_tag_cloud.png`

实例:

1. 豆列 [开智群暗号](http://www.douban.com/doulist/37824197/)

    - ![tag-cloud-openmind](https://github.com/Frank-the-Obscure/iDoulist/tree/master/misc/tag-cloud-openmind.png)

2. 豆列 [『只读经典』思考的技术与艺术（原“学会思考”）](http://www.douban.com/doulist/127649/)

    - ![tag-cloud-pongba](https://github.com/Frank-the-Obscure/iDoulist/tree/master/misc/tag-cloud-pongba.png)

使用细节:
- 需要替换 `iDoulist/output/output_tag_cloud.py` 中的字体目录(line 66)和字体名称(line 74)
- `/Users/FrankHu/Library/Fonts/WeibeiSC-Bold.otf` 替换成自己的字体目录 (OS X 下/Users/`username`/Library/Fonts/)和字体文件(支持 otf/ttf)