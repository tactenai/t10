# t10：小团队自己造不出来的智能体平台

**在一个可自托管的平台上构建你公司的 AI 智能体。难的部分已经就绪：智能体运行时、登录与按人授权、实时通话、沙箱、知识库、记忆，以及有审计的模型网关。**

[English](README.md)

十个人的团队，一个下午就能让智能体回答问题；让它替整个团队*动手*，是另一回事。在第一次有用的工具调用之前，总得有人先做好：

- **身份：** 智能体以谁的身份行事，跨租户、成员和角色，而不是一个什么都能看的服务账号。
- **控制：** 它刚才做了什么、能不能收回，改动重要内容前要有确认这一步。
- **产品的其余部分：** 网页客户端、语音和实时通话、运行代码的地方、文档搜索、记忆，以及每次模型调用及其成本的审计。

大公司有平台团队做这些。t10 就是这样一个平台，第一天就能用，你的团队只需要写让智能体成为"你们的"那部分：指令、工具和业务逻辑。

![让 Ti 助手创建一个任务：几秒内完成，首页「已替你完成」中列出，点「撤销」即可收回](docs/images/t10-demo.gif)

https://github.com/user-attachments/assets/e410b587-e6f3-4b12-9950-43119adadbb2

**两分钟演示**（英文字幕，无声；也可[下载视频](https://github.com/tactenai/t10/raw/main/docs/videos/t10-tour.mp4)）：启动、四位同事使用助手（提问、查公司文档、撤销、确认）、工作组流程，以及模型调用审计。视频在完整版 v2026.12.26 上录制，回答由智能体实时生成，未加速；其中的人员、任务和文档是示例数据，自己安装后是空的。

## 内置了什么

| 本来要自己做的 | t10 提供的 | 源码 |
| --- | --- | --- |
| 智能体运行时 | `agent-ti` 和 `agent-pi`：智能体循环、工具调用、对话与重试 | 开源 |
| 登录与权限 | 租户、成员、角色、合作方登录。每次工具调用都使用由提问者对话授权签发的短期令牌，服务拒绝其他令牌，智能体的权限不会超过这个人 | 开源 |
| 安全的动作 | 创建的内容在**已替你完成**中 24 小时内可**撤销**；编辑、评论和发送等你**确认**；每次写入都记录签发它的授权 | 开源 |
| 网页客户端 | Workbench：带图片的对话、任务、带流程的工作组、管理后台 | 开源 |
| 语音与实时通话 | 边说边出字的语音消息，以及支持打断的 WebRTC 通话，都在同一个对话里 | 通话服务开源；语音消息经网关镜像 |
| 智能体队友 | 在组织里有位置、以任务形式接活的智能体，运行中断或失败时会说明 | 镜像 |
| 沙箱 | 每个对话一个工作区，智能体在容器里写文件、跑代码 | 镜像 |
| 知识库与记忆 | 文档上传和搜索，无需向量数据库；个人、团队和公司助手各自记住的内容 | 镜像 |
| 模型网关 | 任何 OpenAI 兼容模型或 Claude，别名、失败切换、配额、租户自己的密钥，每次调用都有审计 | 镜像 |
| 你自己的系统 | 工具都是 [MCP](https://modelcontextprotocol.io) 服务；[t10-template](https://github.com/tactenai/t10-template) 生成你自己的模块：数据、工具、智能体和网页应用，受同样的权限检查 | 开源 |
| 部署 | 笔记本上用 Docker Compose，集群上用 Kubernetes，都由 [t10-deploy](https://github.com/tactenai/t10-deploy) 从同一个配置文件生成 | 开源 |

**构建你的第一个智能体**（[英文指南](docs/build-your-agent.md)）：在 Workbench 里不写代码地定制一个智能体；接入你已有的 MCP 服务；或者用 t10-template 生成自己的模块，大约 10 分钟跑起来。

## 在线演示里试一试

[在线演示](README.md#try-the-hosted-demo)预置了一家小公司 **Acme**（账号见英文说明）。以其中某个人登录，选 **Ti 助手**，发送：

- **Bob（销售）**："What do I need to do today, and is anything blocking the Northwind proposal?"
- **Carol（客服）**："A customer wants a refund for an order delivered 40 days ago. What can we offer?" 它会依据知识库里的退款政策回答，并注明出处。
- **Dave（财务）**："Create a high-priority task for me: check whether the second Contoso charge settled." 任务立即创建，可在首页撤销。
- **Erin（工程）**："Add a comment to the export timeout bug: the query needs an index on account_id." 评论会等 Erin **确认**后才发出。

## 即将推出

**用你团队的工作微调模型。** 智能体在 t10 上的每个动作都被人确认或撤销，每次模型调用都有审计，这就是一份团队接受了什么、没接受什么的记录。我们正在基于它做微调，让更小的模型学会团队的日常工作，更便宜地跑在你自己的硬件上。欢迎到 [Discussions](https://github.com/tactenai/t10/discussions) 告诉我们你的需求。

## 五分钟上手

需要 Docker（Compose 2.24.4 及以上），以及一个支持工具调用的模型 API Key：任何 OpenAI 兼容服务，或通过 Anthropic Messages API 使用 Claude。

```sh
git clone https://github.com/tactenai/t10.git
cd t10
cp .env.example .env      # 在 .env 中填入模型服务商的凭据
docker compose up -d --wait
```

打开 <http://127.0.0.1:28083>（请用 `127.0.0.1`，不要用 `localhost`），用 `felix@acme.example` / `change-me-enterprise-admin` 登录。界面可在账户页切换中文或英文。

## 开源范围

轻量版完全由 Apache 2.0 开源仓库组成：[workbench](https://github.com/tactenai/workbench)、[auth-server](https://github.com/tactenai/auth-server)、[agent-pi](https://github.com/tactenai/agent-pi)、[t10-collab](https://github.com/tactenai/t10-collab)。完整版另外包含若干目前仅以预构建镜像发布的服务，详见[英文说明](README.md#whats-open-source)。

## 更多

完整的配置、语音、用户管理和故障排查说明见 [README.md](README.md)。问题和想法请到 [Discussions](https://github.com/tactenai/t10/discussions)。
