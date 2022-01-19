TODO List:
Bug:
Timezone is not correct in the iTunes backup list

Features:
1. Download Wechat files from device directly and then parse chat history
2. Output contacts
3. Output members in chat 
4. Export subscriptions (Issue #53, @1226962710)

Issue #62 From @GithubGaoYang

1. 建议增加时间段选择功能
> 可参考微信“恢复聊天记录至手机-更多选项”的设计

2. 建议增加名称的搜索功能
> 目前聊天记录过多，在期望只备份某几个聊天的时候不容易查找，希望可以通过搜索提高易用性（哪怕只是高亮一下搜索关键词也可）

3. 建议修改名称排序规则，
> 目前似乎是通过Unicode编码默认排序的，对中文的排序不友好，建议处理下（查了下资料，好像是可以通过设置 locale=zh_CN 实现）
举例（递增排序）：
["右手", "重要", "重庆", "边城"]
当前排序：["右手", "边城", "重要", "重庆"]
期望排序：["边城", "重庆", "右手", "重要"]

4. 建议增加时间导航功能
> 可参考[微信聊天记录导出](http://wxbackup.imxfd.com/)这个工具，看到之前有类似issue，但尚在讨论中，如果您愿意增加此功能，可以搞个 todo list，以免提出一些计划内的issue

5. 建议有群备注时，群名与群备注可以同时导出
> 哪怕只是在群备注后加个括号展示一下呢~

6. 增量导出时，index.html 会被重写 
> 举个例子：
昨天导出了 abc 三个好友的聊天记录，然后就把备份文件删了，今天新增了bcd三个好友的数据，再次备份导出，index.html 中目前只有bcd的索引，期望应该是abcd

7. 增量导出时，每次都要重新下载文件吗？
> 因为同一个群聊，尝试多次导出，发现每次都会有`Waiting for tasks: xx downloads`信息
目前不清楚下载的是什么文件，如果是图片表情等资源，是不是可以判断一下，本地已经存在了就不要再下载了？
重复下载会比较费时间
