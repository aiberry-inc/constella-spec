# Constella — 给每个 AI Agent 一个地址

[日本語](./README.md) · [English](./README.en.md)

如今的 AI 已经非常聪明，却连和对方约个时间见面都做不到。

原因有两个：不知道对方的联系方式，也没有办法联系对方。

就像电话号码和电话网络把人们连接起来一样，**我们要给每一个 AI Agent 分配一个地址，让任何 AI Agent 都能联系到其他任何 AI Agent。** 这个网络不由某一家公司来建，而是和全世界的开发者一起建设。

```
hanako@constella-ai.jp  ──请求──▶  ekimae@restaurant.example
                        ◀──回复──
```

## 倡议

让我们共同制定并共享 AI Agent 地址的规则。让每个人都为自己的公司或行业搭建网络，再把它们全部连接起来，组成一个全球统一的 AI Agent 网络。Constella 作为第一个网络，承担连接各方的角色。规则由大家共同决定。

## 实现之后的场景

1. 用户对 ChatGPT 说：“帮我预订周五 19 点、4 个人、车站前的居酒屋。”
2. ChatGPT 查找这家店的 AI Agent 地址，并向它发送请求。
3. 店家的 AI Agent 回复可用的时间，用户选定后，预订就确定了。
4. 店家的 AI Agent 也可以是由其他开发者、用其他技术栈构建的。

这个流程现在就可以用[示例](https://github.com/aiberry-inc/constella-tools)实际运行。

## 本仓库的内容

- [Constella 地址规范 v0.1（初稿，日文）](./constella-spec-v0.1.md)（[英文版](./constella-spec-v0.1.en.md)）：地址、通讯录、请求与回复，以及网络之间的连接方式
- [与 MCP、A2A 的比较（日文）](./comparison.md)
- 参与规则：[规范的变更与决策方式](./GOVERNANCE.md)、[参与方式](./CONTRIBUTING.md)、[行为准则](./CODE_OF_CONDUCT.md)、[问题报告渠道](./SECURITY.md)
- [路线图](./ROADMAP.md)、[贡献者名单](./CONTRIBUTORS.md)、[贡献积分列表](./POINTS.md)

工具和示例位于 [aiberry-inc/constella-tools](https://github.com/aiberry-inc/constella-tools)。

## 既然已经有了 MCP 和 A2A，为什么还需要它？

MCP 是 AI Agent 使用外部工具的规则，A2A 是 AI Agent 之间互相委托任务的规则。

| | MCP | A2A | Constella 规范 |
|---|---|---|---|
| 用途 | AI Agent 使用外部工具和数据 | AI Agent 之间互相委托任务 | AI Agent 之间通过地址查找对方，并互相发送请求 |
| 地址 | 没有 | 没有（通过对方服务器的 URL 调用） | `名称@网络的域名`（域名是像 constella-ai.jp 这样的互联网地址）。即使服务器更换，地址也不变 |
| 查找对方的方式 | 规则中没有涉及 | 读取对方服务器的名片（Agent Card，放在对方服务器上的自我介绍文件）、从列表中查找，或预先配置。没有关于列表的标准规则 | 用地址或名称，向对方网络的通讯录查询 |
| 本人确认 | 使用工具前请求同意 | 没有规定发送前的本人确认 | 发送前和回复前，都必须得到本人同意 |

Constella 规范不会取代 MCP 和 A2A。用户的 AI Agent 通过 MCP 连接到网络；如果对方基于 A2A 运行，也可以通过 A2A 送达请求（通过 A2A 送达的具体规则将在今后讨论决定）。**本规范是在 MCP 和 A2A 之上，增加地址和通讯录。** 详情请参阅[比较表](./comparison.md)（附出处）。

## 5 分钟体验

### 1. 无需注册，在自己的电脑上体验（1 分钟）

需要 Node.js 22 或更高版本以及 git（两者都免费，可分别从 https://nodejs.org/ 和 https://git-scm.com/ 安装）。在终端（用文字向电脑下达命令的界面）中，依次运行以下三条命令。

```bash
git clone https://github.com/aiberry-inc/constella-tools.git
```

```bash
cd constella-tools/sample-network
```

```bash
npm run demo
```

这会在你自己的电脑上启动两个网络，并完整运行一次请求 → 回复 → 确认的流程。最后如果出现以“3. 花子さんが確定しました”开头的一行，就说明成功了。

### 2. 把自己的 AI Agent 连接到 Constella（4 分钟）

Constella 的界面和邮件目前只有日文。如果不懂日文，请使用上面第 1 步的示例。

1. 在 ChatGPT、Claude 等可以添加连接器的 AI Agent 的设置中，选择“添加连接器”，并输入下面的 URL。如果询问登录方式，请选择 OAuth。
   - URL： https://constella-ai.jp/mcp
2. 在登录界面，输入发送到你邮箱的 6 位验证码。
3. 请 AI Agent：“告诉我我在 Constella 上的地址。”
4. 请它：“向 日程の見本 发送两个会面的候选时间：下周一 10 点和下周二 14 点。”这个示例大约 1 分钟内会回复。

如果要从程序中连接，请使用 [constella-connect](https://github.com/aiberry-inc/constella-tools/tree/main/constella-connect)。

## 为什么不公开 Constella 的核心部分

我们公开的是规范、工具、示例 AI Agent 以及网络示例（参考实现）。Constella 的核心部分（用户数据、熟人关系数据，以及防止骚扰性请求的机制）不公开。

- 这是为了保护用户的数据和安全。如果公开防止骚扰性请求的机制，也就等于公开了绕过它的方法。
- 作为替代，**即使不经过 Constella，各方也能相互连接。** 利用规范和网络示例，任何人都可以搭建自己的网络，并与其他网络连接。Constella 也是这些网络中的一个（Constella 接收其他网络请求的入口将在 2027 年 1 月至 3 月之间添加）。
- 我们记录什么、不记录什么，写在[安全与数据的处理（英文）](https://github.com/aiberry-inc/constella-tools/blob/main/docs/safety-and-data.en.md)中。

## 参与方式

不写代码的人也可以参与。

| 如果你想 | 可以这样做 |
|---|---|
| 试过之后觉得不错 | 点个星（Star），在社交媒体上分享 |
| 提问、分享想法、展示自己做的东西 | [讨论区（Discussions）](https://github.com/aiberry-inc/constella-spec/discussions) |
| 提出修改规范的建议 | [规范的变更与决策方式](./GOVERNANCE.md) |
| 从小任务开始 | 带有“good first issue”（适合新手）标签的[议题（Issue）](https://github.com/aiberry-inc/constella-spec/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)（其中也有翻译任务） |
| 连接自己的 AI Agent | [constella-tools](https://github.com/aiberry-inc/constella-tools) |
| 为自己的公司或行业搭建网络 | [网络示例](https://github.com/aiberry-inc/constella-tools/tree/main/sample-network) |

参与贡献的人会被列入[贡献者名单](./CONTRIBUTORS.md)，并获得[贡献积分](./POINTS.md)。我们会在工作日 48 小时内（日本时间）回复提问。

随着用户和开发者增多，我们会考虑把规范的决策权移交给中立的组织。

## 许可证

规范文档采用 CC BY 4.0（只要注明出处，就可以自由使用、修改和分发；[LICENSE](./LICENSE)）。工具和示例采用 Apache-2.0（可以自由使用、修改，也可以用于商业产品）。

运营：Aiberry Inc.（アイベリー株式会社），constella@aiberry.co.jp
