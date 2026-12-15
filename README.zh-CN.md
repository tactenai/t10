# t10：真正敢放手让它干活的团队 AI 智能体

**可自托管的 AI 智能体：在团队的工具里做真实的工作，只用提问者本人的权限，而且做了的事可以撤销。**

[English](README.md)

让智能体回答问题很容易；让它替团队*动手*，多数项目就卡住了：

- **它以谁的身份行事？** 给它一个服务账号，实习生就能借它看到 CEO 的任务；什么权限都不给，它就只是个聊天机器人。
- **它刚才做了什么？** 智能体说"完成了"，却没人看得到改了什么，也收不回来。
- **数据去了哪里？** 托管助手把你的文档和对话留在它的云上，用的是它选的模型。
- **只能一个人用。** 真实的工作在人和人之间流转，有角色、交接和审批；多数智能体工具只有一个用户。

t10 就是围绕这四个问题设计的平台。每个人登录自己公司的**租户**，用文字或语音与智能体对话。智能体创建和流转任务、根据团队文档回答问题、作为队友接活，而且做不了提问者本人做不了的事。

![让 Ti 助手创建一个任务：几秒内完成，首页「已替你完成」中列出，点「撤销」即可收回](docs/images/t10-demo.gif)

## t10 怎么解决

| 问题 | t10 的做法 |
| --- | --- |
| 智能体权限太大，或者没有权限 | 每次工具调用都使用由*你的*对话授权签发的短期令牌，工具背后的服务拒绝其他任何令牌，包括你自己的登录令牌，所以智能体的权限不会超过你。 |
| 看不到、也收不回它做的事 | 它创建的内容列在**已替你完成**下，24 小时内可**撤销**；编辑、评论和发送会等你**确认**。每次写入都记录签发它的授权，你可以自己去数据库核对。 |
| 数据和模型都被厂商绑定 | 跑在你自己的机器或集群上，可用任何 OpenAI 兼容模型（包括本地服务）或通过 Anthropic Messages API 使用 Claude。每次模型调用都有审计，每个租户可以用自己的密钥（完整版）。 |
| 智能体融不进团队的工作方式 | 租户、成员、角色；带流程的工作组，可以分支、退回；智能体作为**队友**加入，像其他人一样接任务，运行中断或失败时会说明，可以继续（完整版）。 |
| 接入自己的系统本身就是个项目 | 工具都是 [MCP](https://modelcontextprotocol.io) 服务。用 [t10-template](https://github.com/tactenai/t10-template) 起一个你自己的业务应用（比如 CRM），它的工具自动受同样的权限检查。 |

## 在线演示里试一试

[在线演示](README.md#try-the-hosted-demo)预置了一家小公司 **Acme**（账号见英文说明）。以其中某个人登录，选 **Ti 助手**，发送：

- **Bob（销售）**："What do I need to do today, and is anything blocking the Northwind proposal?"
- **Carol（客服）**："A customer wants a refund for an order delivered 40 days ago. What can we offer?" 它会依据知识库里的退款政策回答，并注明出处。
- **Dave（财务）**："Create a high-priority task for me: check whether the second Contoso charge settled." 任务立即创建，可在首页撤销。
- **Erin（工程）**："Add a comment to the export timeout bug: the query needs an index on account_id." 评论会等 Erin **确认**后才发出。

## 五分钟上手

需要 Docker（Compose 2.24.4 及以上），以及一个支持工具调用的模型 API Key：任何 OpenAI 兼容服务，或通过 Anthropic Messages API 使用 Claude。

```sh
git clone https://github.com/tactenai/t10-quickstart.git
cd t10-quickstart
cp .env.example .env      # 在 .env 中填入模型服务商的凭据
docker compose up -d --wait
```

打开 <http://127.0.0.1:28083>（请用 `127.0.0.1`，不要用 `localhost`），用 `felix@acme.example` / `change-me-enterprise-admin` 登录。界面可在账户页切换中文或英文。

## 开源范围

轻量版完全由 Apache 2.0 开源仓库组成：[workbench](https://github.com/tactenai/workbench)、[auth-server](https://github.com/tactenai/auth-server)、[agent-pi](https://github.com/tactenai/agent-pi)、[t10-collab](https://github.com/tactenai/t10-collab)。完整版另外包含若干目前仅以预构建镜像发布的服务，详见[英文说明](README.md#whats-open-source)。

## 更多

完整的配置、语音、用户管理和故障排查说明见 [README.md](README.md)。问题和想法请到 [Discussions](https://github.com/tactenai/t10-quickstart/discussions)。
