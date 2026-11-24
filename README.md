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

个人盘提供的是厂商公布的接入路径，不沿用学校盘的实测结果。要确认**你的手机**也连通了，用指令卡里的「手机验证.txt」小测试：在文件里写一个没告诉过 GPT 的词，让手机新聊天读出来。

## 参考与转发

- [OpenAI：SharePoint 支持的账号、权限和设置](https://help.openai.com/en/articles/12143177-sharepoint-app-and-setup-in-chatgpt)
- [OpenAI：在不同设备上使用插件](https://learn.chatgpt.com/docs/plugins)
- [Composio：在 ChatGPT 中连接 OneDrive](https://composio.dev/toolkits/one_drive/framework/chatgpt)

欢迎转发本说明和指令卡，或复制到自己的 ChatGPT 使用。插件、商标和外部服务属于各自的提供方。
