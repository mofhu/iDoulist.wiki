# iDoulist 教程: 如何导出到豆列?

由于豆瓣目前不开放豆列的 api, 因此 iDoulist 通过`模拟用户鼠标键盘添加豆列的操作`实现导出到豆列. 使用的模块是 [PyAutoGUI](http://pyautogui.readthedocs.org/en/latest/)

- 需要在当前屏幕中有一个豆瓣页面, 并显示出"添加内容"的绿色按钮(参考 `iDoulist/output/add_button.png`)  
- 如果软件始终无法识别到有效按钮(提示`没有找到有效的"添加内容"按钮, 请检查后再次导出.`), 请在本地截取绿色按钮图片, 覆盖到 `iDoulist/output/add_button.png`
- 运行过程中由于 PyAutoGUI 会进行鼠标键盘操作, 不建议同时进行任何其它操作.
- 长豆列的导出可能会需要几分钟甚至几十分钟
- 如需停止, 可把鼠标移动到屏幕左上角(启动 PyAutoGUI 的[`Fail-Safes`](http://pyautogui.readthedocs.org/en/latest/introduction.html#fail-safes) 功能), 或进入 terminal 按 Ctrl-C 终止脚本运行
- 目前测试仅在 Chrome (42.0.2311.152) 中进行, 不保证其它浏览器可运行(特别是按钮图片在不同浏览器中可能不同. 但原则上, 其它浏览器更改图片后应可运行.)

具体执行原理详见 [iDoulist 开发者文档](https://github.com/Frank-the-Obscure/iDoulist/wiki/iDoulist-for-Developers).

运行实例:

1. [Fork pythoncamp0](http://www.douban.com/doulist/39677588/)
  - 如果不是自己创建的豆列, 就不能修改. 如果我们先使用 iDoulist 把感兴趣的豆列 fork 到自己的豆列, 就可以自由地点评/添加/修改了:)
  - [操作过程视频](http://v.qq.com/page/w/t/7/w0155uqmkt7.html)
2. [长豆列压力测试, fork 开智豆列](http://www.douban.com/doulist/39299361/)
  - 500+ 书的长豆列测试, 顺利完成.
  - 大量重复性操作----人最难做到的, 却是程序做的最好的.
  - 由于模拟鼠标键盘需要等待浏览器响应, 导出长豆列时可能需要较长时间(几分钟到几十分钟)