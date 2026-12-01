---
title: "练习 4 - 监视和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot 云智能体处理了三个旨在改善用户体验和添加功能的独立任务。云智能体虽然能够异步自主工作，但监视这些任务也很重要。

有许多工具可用于管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求（PR）的智能体任务。你可以探索智能体执行的操作，甚至引导正在运行的会话。

本课将：

- 探索智能体页面，监视云智能体任务。
- 引导正在运行的会话，请求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到现在也适合添加浅色模式。由于已经在更新网站样式并添加切换功能，将其一并实现很合理。你将引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

现在查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 访问 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。你应该会看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 工作状态和采用的方法而异。

4. 还要留意右侧显示的拉取请求（PR）区域，可以在此查看 PR 和更改的文件，以便进一步监视。

## 引导云智能体

查看当前正在处理的任务后，现在让 Copilot 在实现高对比度模式时也添加浅色模式切换功能。

1. 选择添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监视会话几分钟，直到它显示设置已完成并开始执行工作。看到类似下文的消息时，就表示已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会开始处理更新后的任务！在你发送消息时，它正在进行当前步骤；完成该步骤后，它会将新请求加入工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监视和引导 GitHub Copilot 云智能体任务的中心位置。在这个任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查工作，也可以在任务执行过程中重新定向任务、调整范围或提供额外指导。

你探索了以下内容：

- 使用任务控制中心和智能体页面监视云智能体任务。
- 引导正在运行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，现在可以继续[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
