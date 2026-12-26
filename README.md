# 让自己的 ChatGPT 连上 OneDrive

**只转发一个文件就够了：[下载中文指令卡（TXT）](https://github.com/Garry-Tang-274/chatgpt-onedrive-kit/releases/latest/download/OneDrive-for-ChatGPT.txt)。** 对方把它上传到自己的 ChatGPT，再发下面这句话：

> 按附件帮我连接我的 OneDrive。先用一个我指定的文件验证读取，不要改动现有文件。

不能上传附件时，[打开指令卡原文](OneDrive-for-ChatGPT.txt)，复制到聊天框也可以。想一起保存说明和指令卡，可以[下载完整 ZIP](https://github.com/Garry-Tang-274/chatgpt-onedrive-kit/releases/latest/download/OneDrive-for-ChatGPT-zh-CN.zip)。

## 连哪个盘？

| 你的账号 | 在 ChatGPT 里选什么 |
| --- | --- |
| 学校或单位的 Microsoft 365 账号 | [SharePoint（OpenAI 发布）](https://chatgpt.com/plugins/plugin_connector_1p_dca009ae2c848191ae14df3a47c5e7fd)。用自己的学校或工作账号登录；如果提示「需要管理员批准」，指令卡里有可直接改用的 IT 申请文字。 |
| 个人 Microsoft 账号 | 官方 SharePoint 不支持个人盘。[Composio](https://chatgpt.com/plugins/plugin_asdk_app_6a58503580c08191b78cc5bdaf4eba6e) 是可选第三方：先登录 Composio，再单独连接个人 OneDrive。是否授权，以微软页面列出的权限为准。 |

这是社区整理的接入说明，不是插件安装程序。每个人都使用自己的账号和权限，无需部署服务器，也不需要分享者的电脑在线。

## 能做到什么？

在一个已获组织批准的学校账号上，实测通过了新建、读取、改名、移动和删除测试文件；也试过修改 Word 的一段文字、Excel 的一个单元格、PowerPoint 的一个文本框。三份文件都是从云端下载原件、修改后写回同一文件，再次下载核对。这个方法需要当前 ChatGPT 既能处理 Office 文件，也能通过插件写回。它不等于原生协同编辑，也不是对每个账号的权限承诺。

个人盘提供的是厂商公布的接入路径，学校盘的实测结果不适用于个人盘。

## 手机上读到的是刚保存的那一版吗？

在指定的盘里新建一份 `手机验证.txt`，只写一个随手想的词。别告诉 ChatGPT 这个词，也别把测试文件直接拖进聊天框。手机上打开新聊天，选择对应插件，再发：

> 只读我指定的 OneDrive 里的「手机验证.txt」，只回复里面的词。有同名文件先问我，读不到就说读不到。

第一次答对后，在 OneDrive 网页版改**原来那一份**，把内容换成另一个没说过的词。保存后关闭文件，再打开确认新词已在云端。手机另开一次聊天，选同一个盘，问同一句话。

| 第二次的结果 | 下一步 |
| --- | --- |
| 答出新词 | 这次读取看到了更新。它还不能证明可以写入。 |
| 仍是旧词 | 核对盘、文件夹和文件标识。确认同一份后，区分搜索摘要和实际文件内容。先不要覆盖或重传。 |
| 找到两份 | 只列所在位置和修改时间，选定后再读。不按时间猜哪一份是对的。 |
| 只有文件名，读不到内容 | 检查手机当前账号、插件和这份文件的读取权限。不要改成公开分享。 |

如果验证的是移动或上传，遇到超时也先别点第二次。按原文件标识核对原位置和目标位置；若两边都有，先保留，确认版本后再处理。

## 两个人都在改同一份表，怎么试？

用一份专门为测试新建的表，把 B4 写成 300，C4 写成公式 `=B4*2`。不要拿正在交付的共享文件试。

1. 对 ChatGPT 说：“先读取这份表，告诉我 B4 和 C4 的公式，等我确认再改。”
2. 在另一台设备把 B4 改为 310，等云端保存。然后说：“只有 B4 还是 300 时才把它改成 320；保留 C4 的公式。”
3. 此时应该停在 **310**，并指出数值变了。若工具不能保证有条件地写入，就保留原件，先看修改方案。
4. 只有在你重新同意以 310 为起点后，才试改为 320。重新打开同一云端文件，确认 B4 是 **320**，C4 仍是公式而不是写死的数字。支持重算的表格软件应显示 **640**。

[1.2 指令卡](OneDrive-for-ChatGPT.txt)里也写了重名、版本冲突和上传后未能核验时该怎么处理。上面是给自己账号做的检查，不需要把测试表公开。

## 参考与转发

- [OpenAI：SharePoint 支持的账号、权限和设置](https://help.openai.com/en/articles/12143177-sharepoint-app-and-setup-in-chatgpt)
- [OpenAI：在不同设备上使用插件](https://learn.chatgpt.com/docs/plugins)
- [Composio：在 ChatGPT 中连接 OneDrive](https://composio.dev/toolkits/one_drive/framework/chatgpt)

欢迎转发本说明和指令卡，或复制到自己的 ChatGPT 使用。插件、商标和外部服务属于各自的提供方。
