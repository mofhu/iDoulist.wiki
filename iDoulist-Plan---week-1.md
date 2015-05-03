### Week1
~ 原型开发

- 目标:
    - 完成功能0: 导出豆列内容的原型
    - 完成功能1: 对比两个豆列内容的原型
    - 发布 MVP(minimal valuable product) v1.0, 功能0/1的最基本版本
- 困难:
  - 技术困难0: 四个人协作完成同一个产品
    - 对策: 合理的产品分解和协作模式
    - ![prototype](https://github.com/Frank-the-Obscure/iDoulist/blob/master/iDoulist-prototype.png)
    - [iDoulist 协作建议](https://github.com/Frank-the-Obscure/iDoulist/wiki/iDoulist-%E5%8D%8F%E4%BD%9C%E5%BB%BA%E8%AE%AE)
    - 具体到本周的原型: 分为 input/process/output/UI 四个部分实现
    - 对于功能 0 给出具体的实现思路及各部分之间的接口:
      - UI: 
        - i: 用户的命令行输入 url 给出适当的提示 如:`http://www.douban.com/doulist/38390646/` 
        - p: 在用户回车确认输入之后, 新建一个字符串变量 `input_doulist = http://www.douban.com/doulist/38390646/`
        - o1: `input_doulist`
        - o2: 程序运行后, 提示输出为 `iDoulist.md`/输出到命令行
        - 高阶版: 图形界面的输入框, 用按钮来完成确认输入功能
      - input: 
        - i: 单个合法豆瓣豆列 url `input_doulist`
        - p: **抓取**豆列中的书籍的 urls `http://book.douban.com/subject/1139336/, http://book.douban.com/subject/25724948/`
        - o: 输出书籍 urls 至一个列表对象 `list = ['http://www.douban.com/doulist/38390646/', 'http://book.douban.com/subject/25724948/']
      - process: 
        - i: `list`
        - p: 新建一个列表对象 `new_list = list`
        - o: `new_list`
      - output:
        - i: `new_list = ['http://www.douban.com/doulist/38390646/', 'http://book.douban.com/subject/25724948/']
        - p: 输出到命令行和/或本地文件: `iDoulist.md/txt`
        - o: `iDoulist.md` 可实现为`http://www.douban.com/doulist/38390646/, http://book.douban.com/subject/25724948/`

  - 技术困难1:...对策...
  - ...
- 规划:
    - 周一: 进行..
    - 周二: 进行
