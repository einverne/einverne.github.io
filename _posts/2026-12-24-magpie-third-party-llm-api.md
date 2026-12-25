---
layout: post
title: "magpie 教程：让 Claude Code 和 Codex 接入 DeepSeek、Kimi 等第三方大模型 API"
aliases: ["magpie 教程：让 Claude Code 和 Codex 接入 DeepSeek、Kimi 等第三方大模型 API"]
tagline: "API Key 只配一次，所有 Agent 都能用"
description: "介绍 yetone 开源的 magpie 是什么、为什么用它来管理第三方大模型 API，并一步步演示如何添加 DeepSeek、Kimi、智谱 GLM 等内置预设，以 APINebula 为例接入自定义中转站并管理团队额度，再接入 Claude Code 与 Codex，配置自动切换、还原原有设置，以及 401、502、模型不显示等常见问题的排查方法。"
category: 经验总结
tags: [magpie, apinebula, claude-code, codex, deepseek, llm-gateway, ai-coding, 大模型api, 效率工具, 开源]
create_time: 2026-12-24 14:10:00
last_updated: 2026-12-25 13:11:23
---

今年年中的时候，我想体验一下新发布的 MiniMax M3，为了把模型接进 [[Claude Code]]，我使用了最原始的手动修改配置的方式，编辑 `~/.claude/settings.json`，填上接口地址、API Key，再把 Opus、Sonnet、Haiku 几个档位的模型名挨个改一遍。接一个模型还好，等手上同时有 [[Claude Code]] 和 [[Codex]]，又想在 [[DeepSeek]]、[[Kimi]]、智谱 GLM 之间换着用，这件事就变得很烦，工具不同，配置文件格式不同，接口协议也不同，同一个 API Key 要在好几个地方各贴一遍。中间尝试过一小段时间 [[cc-switch]]，但界面和使用体验都不如 magpie，所以今天就来介绍一下利用 magpie 来管理大语言模型，并在本地代理出不同格式的接口来使用。之前写 [PowerContext](https://blog.einverne.info/post/2026/10/powercontext-cross-session-agent-context.html) 的时候提过要单独写一篇 magpie，这篇就把它补上。

![magpie 把多个编程 Agent 和多家模型厂商连到一起](https://pic.einverne.info/images/2026-12-24-13-56-41-magpie-third-party-llm-api.png?v=1)

## magpie 是什么

[magpie](https://usemagpie.ai) 是 [[yetone]] 开源的一款 AI Agent 模型管理工具，他也是多款开源项目的作者，包括了 OpenAI Translator 和 avante.nvim。magpie 项目用 Go 编写，MIT 协议，2026 年 9 月 23 日创建，到我写这篇文章时 [GitHub](https://github.com/yetone/magpie) 上已经有 5.1 万个 Star，支持 macOS、Windows、Linux、Docker 和 Termux。magpie 同时提供窗口、终端界面、网页和命令行几种操作方式。

magpie 做的事情可以拆成两半。前一半是配置管理：magpie 会找出你电脑上装了哪些 Agent，在一张表里列出每个 Agent 当前用的模型，你选好新模型，它就去改写那个 Agent 自己的配置文件。后一半是本地网关：magpie 在 `127.0.0.1:3425` 起一个只对本机开放的服务，Agent 的请求先发到这里，再由它转给真正提供模型的厂商。

开始之前需要准备两样东西：装好的 Claude Code 或 Codex，以及一个第三方模型的 API Key。整个过程分三步：在 magpie 里添加供应商，测试能不能用，再给 Agent 选模型。第一次用，装好 magpie 之后先看「添加第三方 API」和「接入 Claude Code」两节就够，用 Codex 的看「接入 Codex」，其他内容遇到再查。

使用之前先认识几个词，后面的配置都围绕它们展开。

| 名称 | 含义 |
| --- | --- |
| 供应商（Provider） | 模型的来源，可以是一个 API Key、一个自定义接口地址，也可以是登录过的订阅账号 |
| Agent | 使用模型的工具，例如 Claude Code、Codex、Gemini CLI、[[OpenCode]] |
| 网关（Gateway） | 本机的 `127.0.0.1:3425`，负责转发请求和转换协议 |
| 路由组（Routing groups） | 把几个模型或 Key 合成一个名字，一个用不了时自动换下一个 |

magpie 里所有模型都写成 `供应商/模型` 的形式，比如 `deepseek/deepseek-v4-pro`，看到这种写法就知道请求会发给谁。

## 为什么要用 magpie

第一个原因就是 magpie 可以非常方便地转换接口协议。Claude Code 有专属的 Anthropic Messages 格式 API，Codex 有 OpenAI Responses，而很多第三方接口只提供 OpenAI Chat Completions。DeepSeek 这种几种协议都提供的厂商，手动改配置还能接上；换成一个只有 Chat Completions 的中转站，直接把地址填进 Claude Code 或 Codex 是用不了的。magpie 的网关同时支持 Chat Completions、Responses、Anthropic Messages 和 Gemini，并在它们之间双向转换，流式输出和工具调用也包括在内。

第二个原因就是开篇提到的配置管理，有了 magpie 就可以集中管理所有的 API Key，并且由 magpie 去管理各类 Agent 工具的配置，再也不用手动修改分散在各处的配置了。第三方的 API Key 保存在 `~/.config/magpie/providers.json`，文件权限是 0600，只有你自己能读。写进 Agent 配置文件的只有本地网关的地址和一个占位的 Token，真正的 Key 不会出现在 `settings.json` 或者 `config.toml` 里。换 Key 的时候改一处就行，把 dotfiles 提交到 Git 时也少一个泄露的机会。

第三个原因是能干净地还原。不管手动改还是用其他工具，通常只管往里加，很少管怎么退回去。magpie 只改几个字段，权限设置、环境变量都原样留着。如果不想用了，运行一条 `magpie claude default`，它就会撤掉自己写的内容，把接入之前的值放回去。

我之前写过 [CC Switch](https://blog.einverne.info/post/2026/05/cc-switch.html)，它们解决的问题有重叠。CC Switch 主要是帮你切换各个工具配置里的供应商，也有可选的本地路由模式，内置的供应商预设更多；magpie 则默认让所有 Agent 都走同一个会转换协议的网关，更适合「Claude Code 用一个模型、Codex 用另一个模型」这种场景。如果你想要的是给一群人分发 API、做计费和额度管理，那应该看 [New API](https://blog.einverne.info/post/2025/10/new-api.html) 这类服务端网关；只是几个人的小团队，也可以直接用后面会讲到的 APINebula 团队功能。反过来，如果你只用一个 Agent，用的也是它自家的订阅，而且额度够用，就不需要装 magpie 了。

## 安装 magpie

最简单的方式是到 [usemagpie.ai](https://usemagpie.ai) 下载安装包，Mac 版已经签名和公证，双击安装即可。macOS 上也可以用 [[Homebrew]] 安装，官方 cask 仓库里就有，不需要额外添加 tap：

```bash
brew install --cask magpie
```

magpie 会自动更新，所以 brew 记录的版本经常落后于实际版本，不带参数的 `brew upgrade` 默认也会跳过它。想用 brew 升级时带上名字，运行 `brew upgrade --cask magpie` 就可以。

除此之外，macOS 和 Linux 还可以用官方脚本：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
```

如果下载比较慢，可以给脚本指定代理：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --proxy http://127.0.0.1:7890
```

装好后打开 magpie，菜单栏会出现一只喜鹊图标。在终端里运行 `magpie --version` 和 `magpie ls`，前者确认命令行可用，后者会列出它在本机找到的 Agent。如果提示找不到 `magpie` 命令，到「设置 › 命令行」里添加一下，Homebrew 只安装应用本身，不会自动添加这个命令。magpie 更新非常频繁，几乎每天都有好几个版本。

如果要装在服务器或者 NAS 上，可以用 Docker 运行，步骤在后面的「在服务器或 NAS 上用 Docker 运行」一节。

## 添加第三方 API

打开 magpie 的「供应商」页，点「＋ 添加供应商」。面板分成订阅、供应商、中转和本机几组，接第三方 API 主要用到中间两组，以及最后那个「自定义」。

![magpie 的添加供应商面板，来自官方文档](https://pic.einverne.info/images/2026-12-24-14-05-00-magpie-add-provider.png?v=1)

### 使用内置预设

DeepSeek、Kimi、智谱 GLM、MiniMax、通义千问、[[OpenRouter]]、硅基流动这些常见厂商都有预设，接口地址已经配好，选中卡片、粘贴 API Key、保存就可以了。magpie 会拿这个 Key 去问厂商有哪些模型，自动填好列表。用命令行更快，一行就够：

```bash
magpie provider add deepseek sk-你的key
magpie models
```

直接把 Key 写在命令里会留在 shell 历史中，介意的话可以先复制 Key，再从标准输入传进去：

```bash
pbpaste | magpie provider add deepseek -
```

在设置内置预设时，有两个地方需要注意，第一是国内站和国际站的 Key 不通用，第二是编程套餐和按量付费的接口地址可能不同。所有预设可以用 `magpie presets` 查看。

### 使用自定义地址：以 APINebula 为例

预设里没有的中转站，或者自己搭的 New API，可以选择「自定义」。这里用 APINebula 走一遍，其他中转站的步骤基本一样。[APINebula](https://apinebula.com/) 是一家大模型 API 中转站，它有这几个优点：

- 模型比较全，一个账号可以调用 Claude、GPT、Gemini、Grok、Kimi 和 GLM，还有图片和视频模型
- Claude 系列提供 Anthropic Messages 接口，GPT 系列提供 Responses 接口，正好对应 Claude Code 和 Codex 的原生格式
- 用人民币计价，模型广场里不用登录就能看到折算后的价格
- 有团队管理功能，一个人付款，给每个成员分配每月预算，下一节单独介绍

还没有账号的话，可以通过 [我的推广链接](https://api.yhlxj.ai/yoXS4f) 注册。这是返利链接，我可能会因此获得佣金，它的域名和官网不同，但打开的是同一个平台，不想走推广链接也可以直接从官网注册。注册前建议先看一下 [用户协议](https://docs.apinebula.com/docs/user-agreement/)，里面写明服务不面向中国大陆地区，充值后原则上不退款，所以第一次少充一点，跑通了再加。

充值之后，到「令牌管理」点「添加令牌」创建 API Key。这里最容易选错的是令牌分组，它决定了这个 Key 能调用哪些模型、能在哪些工具里使用。每个分组都写明了用途和限制，按照自己的需求选择：

- 只在 Claude Code 里用，可以选「Claude Code全球高防」，这个分组的 Key 不能接入其他的 Agent，比如 OpenClaw、Pi、OpenCode、Hermes、Cursor 等
- 想接到 OpenCode、Cursor 这类工具，要选说明里写着支持标准 API 调用的分组，比如「ClaudeCode外接」
- 在 Codex 里用，选「CODEX」

下图右边的倍率只影响价格，不代表模型能力，模型广场里显示的价格已经算好了倍率。

![APINebula 的令牌分组](https://pic.einverne.info/images/XAHn-Sb6vt.png)

拿到 Key 之后回到 magpie，需要填的字段是名称（Name）、接口地址（Base URL）和 API 密钥（API key）：

![magpie 的自定义供应商表单](https://pic.einverne.info/images/6zWe2w5IWo.png)

其中接口地址最常用的有两种，搞清楚区别就不会填错：

- 「OpenAI 兼容」（OpenAI compatible）填到 `/v1` 为止，不要把 `/chat/completions` 也写进去
- 「Anthropic 兼容」（Anthropic compatible）填根地址，也就是平时 `ANTHROPIC_BASE_URL` 的值，不带 `/v1`

接口地址和官网不是同一个域名，相应的 URL 可以到后台查看。如果以后有变动，以「令牌管理」页里「API 信息」显示的为准。

对方支持哪种就填哪种，两种都支持就都填上。这样 Claude Code 会直接走 Anthropic 接口，不需要经过转换，其他工具走 OpenAI 接口。也可以通过命令行添加：

```bash
# APINebula，两种接口都有
magpie provider add APINebula url=https://api.xxx.com/v1 anthropic=https://api.xxx.com key=sk-你的key

# 只有 OpenAI 兼容接口的中转站
magpie provider add "My Relay" url=https://relay.example.com/v1 key=sk-你的key
```

magpie 会用名称生成一个 ID，`APINebula` 对应 `apinebula`，`My Relay` 对应 `my-relay`，后面选模型时写 `apinebula/claude-sonnet-5-5` 这样的完整名字。有些中转站不提供模型列表接口，这时 magpie 会提示 `no model list`，在命令后面加上 `models=模型A,模型B` 手动指定就可以。

### 用 APINebula 的团队功能分配额度

几个人一起用中转站时，费用很难管。各自开账户，没法统计团队总共花了多少；共用一个账号，又很难限制每个人的用量。APINebula 的 [团队管理](https://docs.apinebula.com/docs/team-management/) 解决的就是这个问题，费用统一从管理员的钱包里扣，成员用自己的账号登录，在团队里创建自己的 Key，不需要自己充值。

额度可以分三层控制，任何一层用完都会停止调用：

| 控制项 | 限制的范围 | 说明 |
| --- | --- | --- |
| 团队总预算 | 整个团队每月的消耗 | 留空表示不设上限 |
| 成员每月预算 | 单个成员每月的消耗 | 用完后暂停这个成员的新调用，每月 1 日重新计算 |
| Key 额度和有效期 | 单个 Key | 适合给 CI 或者临时项目单独建一个 Key |

日常管理也比较省心。管理员可以在「使用日志」里按成员或 Key 查询调用明细，开放了成员统计权限的团队，还能在「数据看板」看到成员的消耗排行和趋势。成员创建的 Key，管理员看得到名称、创建人和额度，也可以禁用，但看不到完整密钥。有人离开时移除这个成员，对方的团队 Key 就会永久失效，其他人不用换 Key。

和 magpie 搭配使用的步骤是这样：

1. 管理员在控制台右上角切换到自己的团队，进入「团队管理」，点「邀请成员」，填写对方的邮箱和每月预算
2. 成员用受邀的邮箱登录并接受邀请，在右上角切换到这个团队，再到「令牌管理」创建自己的 Key
3. 成员在自己电脑上的 magpie 里添加 APINebula，填入刚创建的团队 Key

如果成员之前已经在 magpie 里添加过个人 Key，要记得换成团队 Key。费用算在谁头上只看请求用了哪个 Key，在控制台切换团队，不会改变 magpie 里已经保存的那个。复制团队 Key 之后运行下面这条命令就能替换：

```bash
pbpaste | magpie provider key apinebula -
```

这个功能目前也有一些限制。一个团队最多 10 个名额，管理员和还没接受的邀请都算在内，邀请的有效期是 7 天；除了自己创建的团队，每个人只能再加入一个。成员自己看不到本月还剩多少预算，需要找管理员查。所以它更适合小团队。

### 测试供应商和指定模型

「获取模型」能列出一长串模型，手上的 Key 却不一定有权限调用其中的每一个。接入 Claude Code 之前，我建议先测一下准备拿来写代码的那个模型。这里用 `claude-sonnet-5-5` 演示，Key 来自前面说的「Claude Code全球高防」分组。

前面提到，这种 Key 只能在 Claude Code 里使用，所以最直接的办法是用 Claude Code 发一条消息。下面的命令只在这一次会话里让 Claude Code 走 magpie，不会改动 `settings.json`：

```bash
magpie claude run --model apinebula/claude-sonnet-5-5 -p "只回复 OK"
```

能收到正常的回复，就说明 Key、令牌分组和模型名都没有问题。模型名要写全，`apinebula/claude-sonnet-5-5` 里的前缀指定了中转站，方便区分不同供应商提供的同名模型。

Claude Code 经过 magpie 跑通一次之后，就可以用 `magpie provider test` 单独测试模型了，它只发一个很小的请求，以后排查问题时更方便。加上 `--as claude-code`，magpie 会按照 Claude Code 的方式发送请求：

```bash
magpie provider test apinebula --as claude-code claude-sonnet-5-5
```

`--as claude-code` 这个参数不能省，否则 magpie 发出的是普通请求，中转站可能会因为客户端不是 Claude Code 而返回 `403`，这时并不代表 Key 有问题。如果提示 `no Claude Code request has come through magpie yet`，说明还没有用 Claude Code 跑过，先执行一次上面的 `magpie claude run`。

DeepSeek 这类不限制客户端的供应商就简单一些，只写供应商 ID 可以检查接口是否连通，后面再加上模型 ID 就能指定要测的模型，多个模型之间用空格隔开：

```bash
magpie provider test deepseek
magpie provider test deepseek deepseek-v4-pro deepseek-v4-flash
```

在界面上也能做同样的事，打开 magpie 的「供应商」页，选中供应商，在模型列表里右键点击模型，选择「测试此模型」就可以单独测它。点「测试」会对每种已配置的接口各发一个小请求，点「测试模型」则会逐个测试已启用的模型。这些请求都可能消耗额度，中转站列出几十个模型时，先别急着批量测试。APINebula 还在常见问题里写明，禁止探针、压测和模型身份检测，违规的令牌可能被限流或封禁，只测准备使用的那一个模型就好。

看到 `✓`，旁边会列出这次请求用的协议、响应时间和模型名。遇到 `401`，先核对供应商的 API Key 和站点是否匹配。如果接口测试通过，单独测某个模型却失败，就去中转站确认模型 ID 和这个 Key 的可用模型范围，在 APINebula 上就是检查令牌分组选得对不对。

## 接入 Claude Code

magpie 搭配 Claude Code 有两种用法，按自己的情况选一种：

| 用法 | 适合的情况 | 启动命令 | 是否修改 `settings.json` |
| --- | --- | --- | --- |
| 正式接入 | 一直使用第三方模型 | `claude` | 会，可以随时还原 |
| 临时使用 | 平时用 Claude 订阅，偶尔换成第三方模型 | `claude-magpie` | 不会 |

第一次用 magpie，我建议先从临时使用开始，满意了再正式接入。两种用法都需要 magpie 保持运行。

### 正式接入

在「Agent」页（英文界面里是 Agents）点 Claude Code 那一行的模型，从列表里选一个就可以了。

![magpie 的 Agent 页，每个 Agent 一行，可以分别选择模型](https://pic.einverne.info/images/5qOnFY8PSa.png)

也可以用命令行，模型写成 `供应商/模型` 的形式，比如前面添加的 APINebula 就写 `apinebula/claude-sonnet-5-5`：

```bash
# 选择主模型
magpie claude deepseek/deepseek-v4-pro

# 可选，生成会话标题这类小任务换成便宜的模型
magpie claude haiku deepseek/deepseek-v4-flash
```

然后新开一个 Claude Code 会话，用的就是新模型了。以后想换模型，在会话里输入 `/model`，选标着 `via magpie` 的模型就行。

magpie 做的事情，就是把本地网关的地址和模型名写进 `~/.claude/settings.json`，想了解每个变量的作用，可以看 [Claude Code 环境变量完全指南](https://blog.einverne.info/post/2026/07/claude-code-environment-variables-guide.html)。

### 临时使用

```bash
# 添加 claude-magpie 命令，只需要运行一次
magpie claude launcher add

# 通过 magpie 启动 Claude Code
claude-magpie
```

进入会话后同样用 `/model` 选择模型，下次运行 `claude-magpie` 会沿用这次的选择。平时的 `claude` 不受影响，还是用你自己的账号。

## 接入 Codex

Codex 只需要两步，选好模型，然后重启 Codex。magpie 没有为它提供 `claude-magpie` 那样的临时命令，只能正式接入，同样可以随时还原。

在「Agent」页点 Codex 那一行的模型，从列表里选一个，列表下方的滑块可以调整推理强度。也可以用命令行：

```bash
# 选择模型
magpie codex deepseek/deepseek-v4-pro

# 可选，设置推理强度
magpie codex effort high
```

Codex 在启动时才会读取模型列表，所以选完要重启 Codex 应用，命令行的 `codex` 也要新开一个会话，否则 `/model` 里看不到新模型。

接入之后能用哪些模型，取决于有没有登录 ChatGPT：

| 登录状态 | `/model` 里的模型 |
| --- | --- |
| 已登录 ChatGPT | Codex 自带的模型继续用你的账号，magpie 的模型加在旁边 |
| 没有登录，或者用 API Key 登录 | 使用 magpie 提供的模型 |

如果想在 Codex 里用 APINebula，需要另外创建一个「CODEX」分组的 Key，前面演示用的 Claude Code 分组的 Key 在这里不能用。添加时换一个名称，和前面的供应商分开。Codex 用的是 OpenAI Responses 协议，所以地址写在 `responses=` 后面，在界面里对应「OpenAI Responses」那一栏：

```bash
magpie provider add "APINebula Codex" responses=https://api.xxx.com/v1 key=sk-你的key
```

添加之后，模型写成 `apinebula-codex/模型名`，有哪些模型可以用 `magpie models` 查看。

## 接入其他工具

magpie 支持的几十种 Agent 都是同样的操作，在 Agent 页点一下模型就行。不在支持列表里的工具，只要允许自定义接口地址，也可以手动指向网关，模型名写 `magpie models` 列出来的完整名字：

```bash
export OPENAI_BASE_URL=http://127.0.0.1:3425/v1
export OPENAI_API_KEY=magpie

export ANTHROPIC_BASE_URL=http://127.0.0.1:3425
export ANTHROPIC_API_KEY=magpie
```

这里的 `magpie` 只是占位，因为网关默认只监听本机，不校验 Key。如果要给局域网里的其他电脑用，需要在「设置 › 网络与共享」里打开局域网共享，并在「网关」页给每台设备单独创建一个网关密钥。不要把 3425 端口直接暴露到公网，跨网络访问可以用 [[Tailscale]] 这类组网工具。

## 在服务器或 NAS 上用 Docker 运行

在服务器或者 NAS 上使用，可以直接用 magpie 提供的 [[Docker]] 镜像 `ghcr.io/yetone/magpie`，支持 amd64 和 arm64，供应商在网页里添加：

```bash
docker run -d --name magpie --restart unless-stopped \
  -p 127.0.0.1:3425:3425 -p 127.0.0.1:3430:3430 \
  -e MAGPIE_WEB_KEY=$(openssl rand -hex 16) \
  -v magpie-config:/config \
  ghcr.io/yetone/magpie:stable web --addr 0.0.0.0:3430 --no-open
```

启动后运行 `docker logs magpie`，日志里有带 key 的网页地址。镜像提供了多个标签，可以按自己想要的更新频率选择：

| 标签 | 说明 |
| --- | --- |
| `latest` | 最新正式版，一天可能更新好几次 |
| `daily` | 每天更新一次 |
| `stable` | 每周更新一次，选用已经发布满 3 天的版本 |
| `0.1.7350` 这类版本号 | 固定在某个版本 |
| `edge` | 跟随 main 分支的每次改动，适合尝鲜 |

服务器上长期运行，我建议用 `stable`。和桌面版不同的是，容器里的 magpie 只当网关用，容器外的请求都要带上网关密钥，否则会返回 401，密钥可以用 `docker exec magpie magpie gateway-key add "Laptop"` 创建。其他配置可以参考官方的 [Docker 文档](https://usemagpie.ai/docs/zh/docker)。

### 从容器外测试 Claude Code

magpie 在容器里、Claude Code 在容器外面时，要从宿主机这边测一次，确认它能通过网关的 Anthropic Messages 接口用上模型。

下面的命令在 Docker 宿主机上执行，沿用前面映射到本机的 3425 端口。先把上面创建的网关密钥放进环境变量 `MAGPIE_API_KEY`，供应商的 API Key 继续留在 magpie 里。

```bash
ANTHROPIC_BASE_URL=http://localhost:3425 ANTHROPIC_AUTH_TOKEN="$MAGPIE_API_KEY" \
  claude --model apinebula/claude-sonnet-5-5 -p "只回复 OK"
```

这两个环境变量只对这一条命令有效。不过 `~/.claude/settings.json` 里的 `env` 优先级更高，如果里面已经写了 `ANTHROPIC_BASE_URL`，请求还是会发到那个地址，测试前要先去掉。

收到回复之后，到「路由」页确认这条请求走的是 `apinebula`。以后想单独测试供应商，就在宿主机上运行下面这条命令，这样用到的是容器里保存的供应商配置，测试请求也从容器里发出。

```bash
docker exec magpie magpie provider test apinebula --as claude-code claude-sonnet-5-5
```

## 确认请求真的走了第三方模型

很多人接完之后的第一反应是问一句「你是什么模型」，这个方法并不可靠，模型经常会答错自己的名字。更准确的办法是看 magpie 的「路由」页，每个请求发给了哪个供应商、用了哪个 Key、结果如何，都列在上面。命令行里可以看当天的用量，按 Agent 和模型分别统计：

```bash
magpie usage today
```

如果你在 Claude Code 里发了消息，路由页却没有任何记录，说明请求没有经过 magpie。先确认是不是开了新会话，再看下面排查部分的代理设置。

## 配置自动切换

第三方 API 免不了遇到限流、余额用完或者服务不稳定。magpie 的路由组可以把几个模型合成一个名字，第一个答不了就自动换下一个。比如平时用 DeepSeek 官方接口，出问题时改用 APINebula 上的 Claude Sonnet：

```bash
magpie group add "Daily Coding" models=deepseek/deepseek-v4-pro,apinebula/claude-sonnet-5-5 routing=order
magpie claude group/daily-coding
```

`routing=order` 表示按顺序尝试，不写的话默认是 `smart`，会优先使用额度最先重置的账号。写这篇文章时，特意把组里第一个成员设成一个连不上的地址来测试，请求自动落到了第二个成员上，调用方收到的是正常回复，看不到报错。另外，如果两个供应商提供了同名的模型，magpie 会自动建好一个 `auto/模型名` 的组，直接选它也可以。

## 还原原来的配置

想回到官方模型，在 Agent 页选回 Agent 自带的模型，或者运行：

```bash
magpie claude default
magpie codex default
```

magpie 会删掉它写入的字段，恢复接入前的模型和接口地址。Codex 的配置里会留下 `[model_providers.magpie]` 这一段，这是有意保留的，因为在 magpie 上开始的会话需要靠它才能重新打开，留着不影响使用。如果打算彻底卸载，要先断开再删应用，用脚本安装的可以直接运行 `curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall`，它会先还原所有 Agent 再清理。用 Homebrew 安装的，先用上面的命令把接入过的 Agent 逐个还原，再运行 `brew uninstall --cask magpie`，brew 不会替你还原配置。直接把应用拖进废纸篓，Agent 还指着一个已经不存在的地址，就连不上了。

## 常见问题排查

最容易踩的坑是 magpie 没有运行。网关跟着应用一起启动，应用退出后，所有接入它的 Agent 都会连不上。我自己就遇到过一次，Codex 突然不能用，查了一圈网络，OpenAI 的几个域名都能正常访问，最后发现只是 magpie 没开。建议用 `magpie autostart on` 设成登录时启动，或者用 `magpie daemon install` 把网关装成后台服务。

| 现象 | 常见原因 | 处理办法 |
| --- | --- | --- |
| 所有 Agent 都连接失败 | magpie 没有运行 | 打开 magpie，用 `magpie status` 确认网关状态 |
| 401 | Key 错误，或国内站、国际站选错 | 用 `magpie provider test` 单独测试，再换 Key 或预设 |
| 403 | 把限定 Claude Code 的 Key 用在了别的工具里，或者测试时没加 `--as claude-code` | 换成不限制客户端的分组，测试时加上 `--as claude-code` |
| 403，用法没有问题 | 中转站的 Key 没有这个模型的权限 | 检查令牌分组，以及创建令牌时填写的模型可用列表 |
| 429 | 限流或余额不足 | magpie 会暂停这个 Key 一段时间，充值后在供应商页点「立即重试」 |
| 502，提示 not an API reply | 接口地址指向了网站首页，返回的是网页 | 对照厂商文档检查地址，OpenAI 兼容地址通常以 `/v1` 结尾 |
| 502，路由页却没有记录 | Clash、Surge 等代理软件接管了本机请求 | 添加 `127.0.0.0/8` 直连规则，放在其他规则前面 |
| 列表里没有新模型 | Agent 还在用启动时的配置 | 开新会话，Codex 需要重启应用 |
| 提示 knows no model | 模型名写错 | 从 `magpie models` 的输出里复制完整名字 |

还有一个和 magpie 无关但容易犯错的问题：Claude Code 的 `settings.json` 不接受 `//` 注释。如果你手动在里面加过注释，Claude Code 会提示 `Invalid or malformed JSON` 并忽略整个文件，表现出来就是「magpie 明明配好了，Claude Code 却要求登录」，把注释删掉就正常了。新版本还提供了 `magpie doctor`，会依次检查网关、供应商、Key 和 Agent 的状态。

## 使用前要知道的风险

第三方 API 的服务方能看到你发送的全部内容，包括代码、文件路径和 Agent 读进上下文的配置文件，magpie 不会改变这一点。接厂商官方接口和接一个来路不明的中转站，风险完全不同，工作项目和涉及隐私的代码请谨慎选择。magpie 提供了脱敏功能，可以在请求离开电脑之前把 API Key、邮箱这类内容换成占位符，收到回复后再换回来，不过它默认是关闭的，需要到「设置 › 隐私与安全」里手动打开。

magpie 也可以把 Claude、ChatGPT 这些订阅账号共享给其他 Agent 使用，这篇文章没有展开，因为这种用法可能违反厂商的服务条款，存在封号的可能。只接 API Key 没有这个问题。最后，正式版默认每天会上报一次匿名的使用信息，包含版本和用到了哪些 Agent、供应商，不含 Key 和对话内容，介意的话同样可以在隐私设置里关闭。

## 最后

magpie 最有价值的地方是把「选哪个模型」和「用哪个工具」拆开了。以前想试一个新模型，要先查它支持什么协议，再翻文档找每个工具的配置写法；现在添加一次供应商，所有 Agent 的模型列表里就都有了，不合适随时换回去。它还是一个很年轻的项目，更新快意味着界面和行为也会经常变化，网关又是所有 Agent 的必经之路，所以我建议先从一个 API Key、一个 Agent 开始，跑通之后再慢慢加路由组和其他工具。

如果你手上正好有一个闲置的 DeepSeek 或者 Kimi 的 Key，可以按照「添加供应商、测试、用 `claude-magpie` 开一个会话」这三步先试一下，整个过程不会改动你现有的 Claude Code 配置。

我的博客即将同步至腾讯云开发者社区，邀请大家一同入驻：https://cloud.tencent.com/developer/support-plan?invite_code=jdsmzsmwv4r
