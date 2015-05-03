## 计划
~ ~~五周~~4周半(=.=)规划, 通过日报持续增补

## 待实现功能
- **功能0: 导出豆列内容**
  - input: 豆列链接
  - process:
  - output: 本地文件保存豆列中内容(txt, etc) 
    - 加强版可以深度挖取书籍内容页面等, 导出 ISBN, tag 等信息.
- **功能1: 对比两个/多个豆列内容**
  - 输入: 两个豆列链接 A B
  - 输出: AB的交/并,(A-B)等
  - 其它
- **功能2: 导入内容到豆列**
  - 输入: 功能0导出的数据格式+目标豆列链接
  - 输出: 添加内容后的豆列内容
  - 注解:
    - 原则上可以实现，最坏情况下要模拟重复性的鼠标键盘操作，这个坑比较大。 
    - 稍好情况则是发现豆瓣添加新内容的接口，简化程序输出内容，如果能简化为一个链接即添加，那么输出只要十行代码就可以了。
    - 因此，如何输出，还需要依赖对网站(豆瓣) 架构的理解，可能需要呼叫支援。
    - 不过我对此比较乐观，猜想可以google到类似问题的解决方案。
- **功能3: 豆列内容去重**
- **功能4: 豆列内容...**

### Week0
~ 技术验证

- 目标:
  - 完成小组协作熟悉和分工
  - 功能0初探: 功能0是本项目核心,要有技术验证
- 困难:
  - 技术困难0:
     - 抓取信息到 process 模块
     - 对策:查阅相关库,优先用已有轮子完成
  - 技术困难1:
     - 多页豆列抓取
     - 对策: unknown
  - ...
- 规划:
  - 周日: 过了..
  - 周一: 过了..
  - 周二: 马上也过了..
  - 周三: 用最基本网页测试 input 模块; output 假定已抓好,解决输出到文件.
  - 周四: input 模块用实际单页豆列测试QC; 如未解决全组共同尝试; process 开始
  - 周五: input/process/output 完善
  - 周六: 本周测试总结 QC;确定下周目标是否可以拓展到功能1,2,n...
  - 周日: 总结本周进展, 确定下周开发内容.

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
        - i: 用户的命令行输入: url 给出适当的提示 / 高阶版: 图形界面的输入框
        - p: 新建一个字符串变量 `input_doulist = http://www.douban.com/doulist/38390646/`
        - o: `input_doulist`
      - input: 
        - i: 单个合法豆瓣豆列 url `http://www.douban.com/doulist/38390646/`
        - p: 抓取豆列中的书籍的 urls `http://book.douban.com/subject/1139336/, http://book.douban.com/subject/25724948/`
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

### Week2
~ 功能填充

- 目标:
    - 探索功能2(导入到豆列), 周三晚质控决定功能2是否需要调整
    - 完成功能1的一些延伸; 如有余时间, 考虑添加 GUI
    - 发布 MVP(minimal valuable product)更新, 主要包括功能0/1

### Week3
~ 测试调整

- 目标:
    - 根据 week2 结果进行功能2的实现
    - 完成功能 0/1 的一些延伸; 
    - 初步测试已有功能
    - 考虑直接把某些可用功能整合内置于产品
    - 发布 MVP(minimal valuable product)更新, 主要包括功能0/1, 加入功能2基本版本
    
### Week4
~ 演示筹备

- 目标:
    - 优化各个功能细节, UI 等
    - 进行中等规模产品测试
    - 准备演示

## 资源
- [日报入口](https://github.com/Frank-the-Obscure/iDoulist/wiki/Daily-report)
- [仓库入口](https://github.com/Frank-the-Obscure/iDoulist)
- 参考:
    - [文档链接](https://github.com/Frank-the-Obscure/iDoulist/blob/master/README.md)
    - ....