# t10：为整个团队工作的 AI 智能体

**可自托管、多租户的 AI 智能体平台：智能体只以提问者本人的权限行事，它做的事可以确认，也可以撤销。**

[English](README.md)

每个人登录自己公司的**租户**，在浏览器里与智能体文字或语音对话。智能体替他们完成真实的工作：创建和流转任务、根据团队文档回答问题、加入实时通话，而且权限与提问者完全相同。

![t10 中一个工作组的流程：各个阶段、负责人、分支，以及每个阶段上的待办任务](docs/images/work-group-workflow.png)

## 为什么选择 t10

- **智能体的权限不会超过你。** 每次工具调用都使用由本次对话授权签发的短期令牌，工具背后的服务拒绝其他任何令牌，包括你自己的登录令牌。
- **你始终说了算。** 智能体创建的内容列在**已替你完成**下，24 小时内可**撤销**；编辑、评论和发送会等你**确认**，除非你允许它直接执行。
- **为团队设计。** 租户、成员、角色、带流程的工作组，以及作为队友加入团队、以任务形式接活的智能体（完整版）。
- **文字和语音是同一个对话。** 打字、发语音消息，或发起支持打断的实时 WebRTC 通话（完整版）。
- **开放协议。** 工具走 [MCP](https://modelcontextprotocol.io)，模型可用任何 OpenAI 兼容接口或 Anthropic Messages API；你自己的业务应用可作为 MCP 工具接入（[t10-template](https://github.com/xiant10/t10-template)）。
- **有 Docker 就能跑。** 笔记本上用 Compose，集群上用 Kubernetes，都由 [t10-deploy](https://github.com/xiant10/t10-deploy) 从同一个配置文件生成。

## 五分钟上手

需要 Docker（Compose 2.24.4 及以上）和一个支持工具调用的 OpenAI 兼容模型的 API Key。

```sh
git clone https://github.com/xiant10/t10-quickstart.git
cd t10-quickstart
cp .env.example .env      # 在 .env 中填入模型服务商的凭据
docker compose up -d --wait
```

打开 <http://127.0.0.1:28083>（请用 `127.0.0.1`，不要用 `localhost`），用 `felix@acme.example` / `change-me-enterprise-admin` 登录。界面可在账户页切换中文或英文。

不想安装？可以直接试用[在线演示](README.md#try-the-hosted-demo)，账号见英文说明。

## 开源范围

轻量版完全由 Apache 2.0 开源仓库组成：[workbench](https://github.com/xiant10/workbench)、[auth-server](https://github.com/xiant10/auth-server)、[agent-pi](https://github.com/xiant10/agent-pi)、[t10-collab](https://github.com/xiant10/t10-collab)。完整版另外包含若干目前仅以预构建镜像发布的服务，详见[英文说明](README.md#whats-open-source)。

## 更多

完整的配置、语音、用户管理和故障排查说明见 [README.md](README.md)。问题和想法请到 [Discussions](https://github.com/xiant10/t10-quickstart/discussions)；商务合作请联系 [hi@tacten.ai](mailto:hi@tacten.ai)。
