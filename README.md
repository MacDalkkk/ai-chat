# AI 对话

一个单文件的极简 AI 对话页面：输入框 + 发送按钮 + 回复展示，带流式输出、深浅色主题。

## 用法

打开页面后点右上角齿轮（或空状态里的「填入 API Key」），粘贴你自己的 API Key 即可对话。
Key 只保存在你自己浏览器的 localStorage 里，不会写入文件，也不会上传到本仓库。

## 换成别家服务

编辑 `index.html` 顶部的两行：

```js
const URL = 'https://api.deepseek.com/chat/completions';
const MODEL = 'deepseek-chat';
```

任何 OpenAI 兼容接口都可以，只要该服务允许浏览器跨域直连；否则需要一个自己的转发服务（key 放服务端）。
