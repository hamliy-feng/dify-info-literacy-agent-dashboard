# Dify 信息素养 Agent 系统交互仪表盘

这是一个用于展示“Dify 信息素养 9 Agent + 9 知识库”系统构建的高保真静态仪表盘原型。

## 内容

- 当前方案：1 个总控 Agent + 9 个专项 Agent + 9 个专属知识库
- 交互模拟：点击用户问题，查看总控如何路由到对应 Agent
- Inspector：悬停或点击 Agent，查看功能、知识库、资料范围与边界约束
- 新方案：在 ChatDev 式瀑布结构后增加 AutoGen 审稿人 AgentTeam
- 审稿闭环：置信度低于 70 返回对应 Agent 修改，高于 70 可交付

## 使用

直接打开 `index.html` 即可浏览。页面不接入真实 Dify API、图书馆 API 或模型调用，仅用于系统构建展示与共享讨论。
