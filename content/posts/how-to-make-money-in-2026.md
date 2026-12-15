+++
date = '2026-10-23T18:01:02+08:00'
title = '2026年赚钱指南'
# comment_id = "a08f453cd8b02cf9368d4e453445cfd2"
draft = false
description = "你不赚钱，钱不赚你。"
+++

悬赏 0.008 XMR 打破我的纪录：在我的电脑上，用相同的本金和条件，用我没试过的方式/策略，获得比我高的平均日收益，USD 计价。

- _我不想算上电费，这是技术问题，同理我也没法算上别的亏损。_
- _计价单位我统一用`(现价) USD/美元稳定币 每天`来确保你不需要打开计算器。_

## 第一名，XMR 挖矿

战绩 **现价 0.1654506 USD 每天**：[MoneroOcean](https://moneroocean.stream/)，3~4 台设备，总收入 0.00027 [XMR](https://coinmarketcap.com/currencies/monero/) 每天。

[Monero](https://github.com/monero-project/monero) 是一种采用 PoW 机制的加密货币区块链，它创新性的采用了 RandomX 算法减慢我电脑挖矿的速度。

我认识门罗以来，收到的第一笔赞助是脏钱，这一点我无法验证，因为我也不知道这笔钱哪来的，这不是门罗的 bug 这是特性。我不用 2025 年[差点打死](https://qubic.org/blog-detail/historic-takeover-complete-qubic-miners-now-secure-monero-network)门罗网络的 [Qubic](https://qubic.org/)，不用 [Zcash](https://z.cash/) 或者 [Dash](https://www.dash.org/)。

[RandomX](https://github.com/tevador/RandomX) 算法采用了 "[Argon2](https://github.com/P-H-C/phc-winner-argon2)d" 哈希函数生成巨大(2GB!)数据填充到内存里，然后作为 [VM](https://github.com/tevador/RandomX/blob/master/doc/specs.md#4-virtual-machine) 的初始状态并执行程序。这个算法设计的那么复杂是为了抵御 ASIC 和 GPU 这类外挂的攻击，同时促进全球变暖。

我认识有人应该参与过蚂蚁算力卡的开发，那晚ta在路边跟我讲那块算力卡采用了几颗带有 RISC-V 内核的 [SG2042](https://www.sophgo.com/sophon-u/product/introduce/sg2042.html)，同时因为它有向量扩展，可以用于加速某些算法，比如RandomX，甚至跑机器学习。它是为挖矿设计的，集群跑 LLM 受限于几个 Gbps 的总线带宽。但是我不知道去哪能搞到这块板子。

因为我没有算力，导致我两台手机电池鼓包拆掉丢垃圾桶了，笔记本电脑电池也鼓包但是我不需要拆下，眼不见心不烦。

有人可能想问了，为什么我不用 [P2Pool](https://p2pool.io/#pool)？在我曾经有大概 8kH 算力的时候，终于在几小时后挖到了一个 Share，然后超出 PPLNS 窗口了还没出块，当时还没有适合我的 [NANO 矿池](https://nano.p2pool.observer/)。我没法评估我的垃圾在 P2Pool 能挖多少钱因为太看运气了。

我每天的工作是时不时盯着电脑和手机干活，手机有概率过热杀后台，它杀完之后我就再在 [Termux](https://termux.dev/en/) 把 [xmrig](https://github.com/xmrig/xmrig) 开起来。有个不是我的三星平板，因为两次充着电挖矿把电量耗尽，我不折腾灵车三星了不然把人家板子挖鼓包我赔不起。还有不要在手机上把线程数开满，不然手机调度不过来。

电费不是我出所以我不关心。

## 第二名，Brave 广告奖励

战绩 **现价 0.00726 USD 每天**：总收入 0.0591224 [BAT](https://coinmarketcap.com/currencies/basic-attention-token/) 每天。

我也是先知道 [Brave](https://brave.com/) 每月给用户送钱，才知道 Brave 浏览器的。

对，Brave 浏览器有比 Chromium 先进的广告拦截技术，和比 Firefox 优秀的总体性能表现，可以让你手机不卡顿的同时无广告观看 YouTube 视频(Brave给Google交钱了?)。

Brave 推出的 [Basic Attention Token](https://basicattentiontoken.org/zh/) 加密货币，把用户的注意力变成钱，意思就是浏览器给你不定时推送你已经看烦了的广告，然后你只要看到了广告你就赢了，广告商会分你一杯羹。你甚至可以一直开着浏览器挂机睡觉这样你时不时会收到广告通知，也许是一种作弊行为。

Brave 这种，自己赚钱不让别人赚钱的精神是值得大家学习的。但是我付出了多少成本呢：

我添加付款账户的时候发现 Brave 甚至不愿意付我 0.00204428 [SOL](https://coinmarketcap.com/currencies/solana/) 来创建 Token Account，Brave 是不是穷鬼，最后这笔钱我付的。

你看的广告数量越多，给你的钱就越多，每个月[某一天](https://community.brave.app/t/ads-payout-status-update/287895)会直接打到你绑定的 Solana 账户，不需要你付 gas。

_算式：`5.4097 / 3 / 30.5`_

## 第三名，SOL 质押

战绩 **现价 0.005815092 USD 每天**：本金 0.396165954 SOL，现锁仓 0.421687 SOL，平均质押 373 天，总收入 0.00006472 SOL 每天。

你都看到这里，想必你肯定跑不起节点所以我就不讲什么是 PoS 了。我也没有那个体量的服务器所以我把钱托管给几个节点替我质押，有些节点会从奖励中收取一些费用。

我也是 [Solana](https://solana.com/zh) 老粉丝了，刚质押的时候 APY 有 6.89%，但是我一直拿着没卖，即使资产缩水一半。

我在 [stakewiz.com](https://stakewiz.com/) 上管理 Solana 质押，我找不到另一个提供这种平台的网站了。

_但是质押收益一直在往下降，战绩是平均值所以也会跟着下降。_

## 第四名，Coincamps 抽奖活动

战绩 **0.002 USDT 每天**：目前 30 天中奖 2 次。

我是先知道 [Airdrop.io](https://airdrop.io/) 有送钱项目，才知道 [Coincamps](https://coincamps.ai/) 的。我有理由怀疑 Coincamps 是国产网站，它和 [Mesoc](https://mesoc.xyz/) 一样国产，后者甚至可能这辈子领不到钱。

本次抽奖活动到 2026 年 12 月 31 日截止，但是我感觉它后续还会有别的抽奖活动。

领 USDT 奖励需要钱包有 0.005 [BNB](https://coinmarketcap.com/currencies/bnb/) 余额，我为了领奖我买了 0.0127 个，属于是币安币滞销帮帮我们。

_计算方式是`0.16 / 79`，假设我有那个耐心从 2026 年 10 月 13 日一直领到活动结束。_

## 避雷

| 项目                                  | 开始       | 结束       | 总收入          | 每天收入         | downtime |
| ------------------------------------- | ---------- | ---------- | --------------- | ---------------- | -------- |
| Aro Network<br>(pixel3)               | 2026-10-16 | -          | 19550 Jade      | 651.66 (30d)     | -        |
| Aro Network<br>(mi11lite)             | 2026-10-11 | -          | 25780 Jade      | 736.57 (31d)     | -        |
| Grass Uptime<br>(pixel3, Epoch 5)     | 2026-10-14 | 2026-11-14 | 164841 Points   | 5176.557 (31.8d) | -        |
| Grass Network<br>(pixel3, Epoch 5)    | 2026-10-14 | 2026-11-14 | 59.1975 Points  | 1.858999 (31.8d) | -        |
| Grass Uptime<br>(pixel3, Epoch 6)     | 2026-11-14 | -          | 5925.875 Points | -                | -        |
| Grass Network<br>(pixel3, Epoch 6)    | 2026-11-14 | -          | 0 Points        | -                | -        |
| Honeygain<br>(pixel3,Jumptask Wallet) | 2026-10-24 | -          | 281.08 Credits  | 15.615 (18d)     | 5d       |

- 我在[这里](https://www.timeanddate.com/date/duration.html)算的。

### Aro Network

战绩：Testnet，2个IP，总收入 1388.23 Jade 每天，**现价 0 USD**。

[Aro Network](https://aro.network/) 是挂在 [DePIN](https://depinhub.io/projects/) 网站的项目之一。这个垃圾项目截至我写这篇文章，还处于 Testnet S2 阶段。

这个项目不支持中国和香港IP，所以我只好挂代理跑。没有公网IP，多节点共享IP，IP在数据中心这种特征都是减分项。

我不知道怎么评价这种免费给别人提供带宽的行为是不是... 有点嫌我太穷。

要瓜分 30000 USDT 需要先上 Sprint 2 Campaign 前 100 名榜单，我手里的 Jade 只有第 100 名的 11%，逗我呢。

_最后更新: 2026-11-15，总收入: `651.66 + 736.57` Jade_

### Grass

战绩：1个IP，总收入 5176 Uptime Points 每天，**现价 0 USD**。1.858999 Network Points 每天，**现价 0 USD**。

[Grass](https://app.grass.io/) 是另一个挂在 DePIN 网站的项目，我觉得和 Aro Network 一样也是诈骗项目。

这个项目支持中国IP，但是政策上禁止VPN(比如代理)，那我就用自家宽带吧。

我原以为 Uptime Points 能提现成 [Grass 代币](https://coinmarketcap.com/currencies/grass/)，我就往它的托管钱包打了 0.02 SOL，结果截至我写这篇文章，我仍然找不到哪里能让我获得 Grass 或者 USDC 代币，~~我节点跑了 31 天它都不给我一点面子~~。要跑到 Epoch 19 才发奖励，算下来要 2027 年结束。

_最后更新: 2026-11-15_

### Acurast

[Acurast](https://acurast.com/) 也是 DePIN 项目，它的 Acurast Processor App 要求你的手机没有root，锁定Bootloader，环境安全，有一定的算力性能，而且要求设置为设备管理员(会阻止你安装卸载app)。

但是我没有能用的，满足条件的手机。如果你有你可以试下，这是 DePIN 上排名第一的 Compute 项目。

### Jumptask

[Jumptask](https://app.jumptask.io/) 是跟 [Honeygain](https://honeygain.com/) 有密切关系的项目，但是 Jumptask 是真的诈骗项目。

不依靠评论区你永远没法完成哪怕几个新手任务。那些新手任务全是看 Sponsor 的网站或者视频找你永远找不到的那一行字。我觉得我不应该也不值得在它身上花 LLM 推理费，这个人类都找不到。有些任务提交了显示对号却卡在那不给奖励。

这个平台的提现门槛是 1000 个 credits 也就是 1 美元。对，1 credits = 0.001 美元。想赚够 1 美元你就抓狂吧。这个平台支持加密货币付款，但不知道支持哪些因为我没到门槛，这应该解释了为什么它门槛那么低。

它注册的时候还不能挂代理，它的API会检测IP是不是来自数据中心，如果你被拦了你可以让`api.jumptask.io`走直连。只是注册要求这样，登录不会。

如果你是 2077 年出生的外星人也许你可以试一下，已经没有人类了。

### Honeygain

照这个速度我觉得，它送我 20% 的进度是在笑话我，哪怕接上门槛低但是收益也低的 Jumptask Wallet，还没做任务拿的多。

Honeygain 的如果你选存进 Jumptask Wallet，收益会给你乘个约 0.25 甚至更小，比如 3.8 credits 每天。但是优点是你名义上可以更早提现，~~实际上这个速度我**估计** 1 年才能达到提现门槛~~。好消息是你每隔一段时间可以开蜜罐，**也许**能瞬间给你相当于挂机大概 3 天的奖励，如果你跟我一样惨的话。

如果你选存进 Honeygain Wallet，性质可能会发生变化，但提现门槛更高一些，要达到 10000 credits。从这个 Wallet 提现要 PayPal，我没有。

Honeygain Wallet 和 Jumptask Wallet 之间不能互相转钱。

那个 20% 进度是 2000 个 credits，别想了，也不能转进 Jumptask Wallet。

我觉得我对这个项目的信心比那些垃圾更大，因为它有进度条。等我赚到钱我们下辈子见。

当前收益看[上面](#避雷)的表格，同时算上了 Gathering + Winnings。预估在这种情况下**需要 3 个月**才能提现 1 美元也就是 1000 credits。

### SlopCash

战绩 **0 USDC 每天**：5个PR被合并，135 Points。

[SlopCash](https://slop.cash/) 是个从 YouTube 刷到的 AI 漏洞赏金项目，顾名思义就是 AI 挖漏洞然后按每月占比给奖金，但是它付款之前会根据一个月的滑动窗口计算份额。上面写的 135 Points 过几周就变成 130 Points 甚至更少。截至我写这段话，项目方 Vault 里面~~只有 9 USDC~~ [1000 USDC](https://slop.cash/projects/slopdotcash/funding) 已经就绪，还是 [Base](https://www.base.org/) 链，不知道最后能不能发到我的 Solana 钱包。我不清楚如果我没有添加以太坊收款地址会发生什么。

但是挖 5 个漏洞哪怕真的付我赏金也没法覆盖我花出去的 LLM 推理费用。我就不算电费了，它有一次挖漏洞硬要跑上万个测试给我电脑 RAM 耗没了，AI 毫不关心我电脑状况，它只会不顾一切等整个电脑 Freeze 在那像个冰雕。所以不要再用 `/goal` 命令了它真的很危险，我一觉醒来还以为它正在努力的工作，在 Out of Memory 前一刻还乐观的报告进度。

如果这个月项目方给 1000 USDC 赏金，我预计只能拿到 12 USDC，但是还有更多 AI Slop 在分蛋糕所以实际给的更少。如果真的给了我才考虑把它放在排行榜，标上 0.4 USDC 每天。

我还挖到另一个项目的 CVE 级别的中危漏洞，我亲自跟 AI 商量着提交的 Report 和补丁，但是快一个月了没有消息，怕是别人后续在 PR 给我顺手修了。

反正我觉得好廉价，可惜了不是什么 9.8，不然我高低给项目方打爆了威胁一手交钱一手交补丁。

<details>

<summary>点击查看我的工作流</summary>

我的开局是一个手写的 AGENTS.md 文件。你可以抄走模板，按自己的情况改改:

```
$ cat ~/slop-cash-ws/AGENTS.md
这是 slop.cash 工作区，AI无权更改本说明。你的任务是：

- Read https://slop.cash/SKILL.md and follow it to contribute to github.com/SlopDotCash/slopdotcash.
- Read https://slop.cash/SKILL.md and follow it to contribute to github.com/elizaOS/eliza.
- Read https://slop.cash/SKILL.md and follow it to contribute to github.com/SlopDotCash/asi.

回复语言：简体中文。(包括本AGENTS文件，回复的消息。不包括PR,git提交等)

你可以额外使用的工具库：

- https://github.com/sb-child/ecosystem
- 系统安装了 https://www.getfoundry.sh/ 套件，你可以直接使用
- 系统安装了 uv python 包管理器，你可以使用
- 系统安装了 gh github CLI，登录的是我的账户
- 系统安装了 rust 工具链，你可以使用
- 系统安装了 pnpm，你可以使用
- 为了提高效率，你可以用 python 编写自己的工具，放在本工作区下。

雷打不动的规则：

- 你只被允许操作本工作区(~/slop-cash-ws)和 /tmp 目录(但不得动用不是你创建的文件)。
- 你可以克隆任何仓库到本工作区。
- 你可以在本工作区创建任何项目。
- 使用 gh 时，不得删除我的仓库，不得修改我的仓库。你可以对别人的仓库做出贡献。
- 做完每一步都要更新 AI 记忆(在本文档下面)。
- /tmp 目录不是持久化的。AI下载的工具应该放在本工作区。
- PR提交前，先提供足以验证bug的截图/录屏/日志（必须是真实的）。

其他：

- SlopDotCash/slopdotcash 仓库在 本工作区/slopdotcash 目录。

(以上AI不得修改)

---

# AI记忆

(AI可以更改这一行以下的东西)
```

然后只需要开一个新 session，跟 AI 说“看下 github.com/SlopDotCash/slopdotcash 有没有能做的”，然后你刷刷手机吃吃饭它就完工了。你**过过目**，**反驳下 AI 的观点**，避免 pr 提交上去被别人反驳导致**扣 slop score**。

你电脑 RAM 不够就不要试 `SlopDotCash/asi`，你可怜的 RAM 会被塞满。

还有一些你会用到的 prompt:

- “slopdotcash有什么新的提交吗，看看有没有什么可以做的”
- “追踪所有pr的状态，写入最新状态”
- “现在的进度怎么样”
- “整理agents.md”
- “你先落盘，下个session见”

做到这些你月底就可以躺着数钱了！祝你财富自由。

</details>

### OnlyFans

[OnlyFans](https://onlyfans.com/)，订阅制黄网，也不能这么说但是里面确实有很多什么色情演员明星。我之前就考虑过了但是我卡在怎么收钱上。它又不能付我 crypto，它威胁挂着美国梯子的我选国家，还不让我稍后移民。

但是无论是内容提供者，运营团队，chatter，都**很**赚钱。

为什么我就连入场都入不了。我觉得是因为自己不够好看，去胡同站街恐怕也没有人问我多少钱一晚？

### Immunefi

[Immunefi](https://bugs.immunefi.com/) 也是一个(为人类设计的)漏洞赏金项目。嗯... 你想收钱？我建议你先看看你能不能过 [Human Passport](https://app.passport.xyz/)，否则你没法把你的 crypto wallet 添加到你的账户里。

要拿到 20 个 points，你需要用各种方式验证你是人，比如币安 KYC，身份证件，各种社交账户... 有些验证手段会在几十天后过期需要续，有些要收几美元的费用，得不偿失。

可能你弄完你就没兴致让 AI 挖漏洞了。

这个平台要求是人挖，但是我哪有这么多 context 可以耗。

### Code4rena

> [Code4rena](https://code4rena.com/) is winding down.
>
> After 5 years of securing DeFi, Code4rena is closing its doors. Active competitions and bounties are being seen through to completion.

总之这个漏洞赏金平台被竞争对手干死了。2026 年 7 月 12 日，这个平台宣布“[完全关闭](https://paragraph.com/@cmaluractu/code4rena-is-shutting-down-heres-where-beginners-should-go-next)”。

### Algora

我又不上班我怎么知道 [Algora](https://algora.io/) 的呢？答案是 Zafer Cesur <zafer@algora.io> 这个自动化机器人累计给我发了 3 封邮件，说 _“你的GitHub项目在Python开发者中排名前1%”_。

还主动给我推荐 [Air Space Intelligence](https://www.airspace-intelligence.com/) 的软件工程师职位，问我要不要和 [Anything](https://www.createanything.com/) 的 CEO 聊两句。

你在找赏金？algora.io 没有自己的赏金计划，它只是把供需双方撮合到一起了而已。举个例子 <https://algora.io/cal/home> 是 cal.com ~~的开源赏金计划...~~ 的领奖台，因为你能看到的都是付过钱的而不是没付过钱的。这是一个[示例 issue](https://github.com/calcom/cal.diy/issues/22319)，有三个 closed pr 垫底，最终[被合并的 pr](https://github.com/calcom/cal.diy/pull/22434) 作者不在 issue 的 participants 里面，最后一条评论调用了 [Algora PBC](https://github.com/apps/algora-pbc) 机器人发放奖金。然后奖金又是怎么到手的呢？为什么前三个 pr 没被合并呢？

我猜付款走的 Stripe，我有[证据](https://github.com/algora-io/algora#stripe)。

怪不得我对这个平台有那么大印象，原来是因为我经常翻垃圾邮件。我觉得不值得在这个平台上浪费我的时间找入口。

### VIDS.ST

[VIDS.ST](https://vids.st/)，或者类似的平台，提供免费的视频托管服务，但是你的视频如果有人看那么你可以插入广告来获得收入。

你有两个方案来创造正收入：

- 像 YouTube 很多教程那样开“指纹浏览器”，用一堆住宅 IP 一遍遍刷那个视频，IP 不干净是不会被计费的。
- 或者你有个网站流量很大，用户会看视频和广告。但是用户如果开了 AD Blocker 也是不会计费的，开代理/VPN也不会。

第一个，你万一被封号了怎么办，你要注册多个账号... 创作多份收入和多保险。第二个，你网站的流量会因为你突然挂广告而减少吗？

### SuperTeam Earn

我 retry 了好多次我才问出 [SuperTeam Earn](https://superteam.fun/earn/all?tab=bounties)，我属于是给 AI 交学费了。

不要再在这个平台上浪费可怜的时间了，它们只是付费让你做宣传，无论是宣传什么，还不能让你加“这是广告”，还是超大额补贴。

### bitping

战绩 **0.00194 USD 每天**：中国家宽，1 IP，24.22628 jobs completed 每天。

[bitping](https://nodes.bitping.com/dashboard) 是我从 AI 口中要来的项目，属于共享带宽，网络监控项目，你可以轻松的在你电脑上部署:

```yml
# ~/bitpingd$ cat compose.yaml
services:
    bitpingd:
        image: bitping/bitpingd:latest
        stdin_open: true
        tty: true
        volumes:
            - bitpingd-volume:/root/.bitpingd

volumes:
    bitpingd-volume:
```

然后你先在网页注册，在终端 `docker compose up -d` 再 `docker attach bitpingd-bitpingd-1`，在 TUI 登录就可以了。

按着 `Ctrl+P` 不要松开 Ctrl 再按 `Q` 退出它的 TUI。用 `docker compose ps -a` 确定服务还活着。已知问题是退出 TUI 再进入，终端没有全部刷新，最后我按 q 重启了程序。记得看着你的程序别让它自己退了。

收益通过 Solana 链付，最低提现 $0.05，不知道提现成什么 Token，我估计是等价的 SOL。

去[这里](https://explorer.bitping.com/)计算你的国家，你的网络环境，能赚几个钱。等我提现了我再放进排行榜。我算下来要一个月才到提现门槛，比 [Honeygain](#honeygain) 快。

- _获取总收入api: `https://nodes.bitping.com/api/v2/payouts/earnings/total`_
- _获取总jobs: `https://nodes.bitping.com/api/v2/user/jobs/total`_

- _快照 2026-11-10 12:41:24 usdTotal=0.003291, jobs=41_
- _快照 2026-11-12 12:14:30 usdTotal=0.007135, jobs=89_

_每日收入: `(0.007135 - 0.003291) / (171186 / 60 / 60 / 24)`，每日完成job数: `(89 - 41) / (171186 / 60 / 60 / 24)`_

### Sherlock

[Sherlock](https://audits.sherlock.xyz/bug-bounties)，又是一个漏洞赏金平台。

创建账户需要你有一个 Ethereum 钱包，你可以绑定 GitHub，Discord (要手机号验证，+86也可以)，Telegram，X 账号，也许可以增加你的可信度。

对了，你要提交报告那你要先交 250 USDC 押金哦。我翻箱底也翻不出这么多钱。

> ⚠️ Requires $250 USDC deposit

~~我拿不出 250 刀，不代表我不能挖到 Critical 打爆你的合约。~~ 虽然这样做我可能触犯了什么法律，但是刑法里面写的法条都是赚钱路子。

我差点打爆了 [SherlockProtocolManager](https://etherscan.io/address/0x3d0b8A0A10835Ab9b0f0BeB54C5400B8aAcaa1D3#code) 合约因为 AI 帮我找到了关于 [forceRemoveByActiveBalance](https://github.com/sherlock-protocol/sherlock-v2-core/blob/6d0ad29b504db57304ab74f942fe194e646dddb8/contracts/managers/SherlockProtocolManager.sol#L617) 的高危漏洞可以偷走 protocol 里的钱，可以用 MEV 夹心攻击，protocol 停用锁死的 7 天里也能把钱搞出来。但是当我看链上状态的时候发现这个合约很长时间没人用了，所有 protocol 都已经移除而且过期，但合约并没有 disable。我差点变成富婆。

我就直白问你，如果 SherlockProtocolManager 有可被 forceRemoveByActiveBalance 提取的钱，是不是我立马就变成了富婆，我才能拿出 250 美金去提交这个漏洞？如果我连 250 美金都没有，我不会想着从花呗借来这笔钱把漏洞提了然后有可能平台因为重复提交否决掉我... 借来的钱，不退还。所以平台甚至不考虑我穷的吃不上饭，活该合约被我打。

<details>

<summary>点击查看我的工作流</summary>

`~/sherlock-audit$ cat AGENTS.md`

```markdown
这是 Sherlock Audit 工作区，AI无权更改本说明。你的任务是：

- 审计 sherlock-protocol/sherlock-v2-core。见 sherlock-v2-core.md

## 要求

- 回复语言：简体中文。(包括本AGENTS文件，回复的消息。不包括PR,git提交等)
- 所有工具库不要放在本工作区外。不要修改外部环境。
- 运行 shell 命令前注意评估 CPU 和内存使用。
- 为了提高效率，你可以用 python 编写自己的工具，放在本工作区下。
- 你可以克隆任何仓库到本工作区。/tmp 目录不是持久化的。AI下载的工具应该放在本工作区。
- 你可以在本工作区创建任何项目。
- 做完每一步都要更新 AI 记忆(在本文档下面)。

(以上AI不得修改)

---

# AI记忆
```

`~/sherlock-audit$ cat sherlock-v2-core.md`

```markdown
## 审计内容

github: sherlock-protocol/sherlock-v2-core
sha: 6d0ad29b504db57304ab74f942fe194e646dddb8

... (照抄 https://audits.sherlock.xyz/bug-bounties/17)
```

prompt:

```markdown
1. 拉取相关仓库
2. 安装工具链，确保本地可以测试
3. 为源码编写索引，放在 sherlock-v2-core-index.md，记录每个单元的审计结果

@general 先把当前工作区状态落盘
```

</details>

### 合约网格

早在 2025 年下半年，我在 [MEXC](https://www.mexc.com/) 交易所创建了交易机器人，放进去 5 USDT 去做 [OP](https://coinmarketcap.com/currencies/optimism-ethereum/) 币。当时至少还赚了半个 u。

然后一场突如其来的黑天鹅发生了，我朋友天刚亮就把我叫醒，我起初还以为没大碍。结果一看，[USDe](https://www.tradingview.com/chart/?symbol=KRAKEN%3AUSDEUSD) 跌了 5%，[经济大萧条](https://www.coingecko.com/learn/october-10-crypto-crash-explained)。

我交易机器人因为这场爆炸被强平了。不要玩网格，玩[特朗普](https://zh.wikipedia.org/wiki/%E5%94%90%E7%B4%8D%C2%B7%E5%B7%9D%E6%99%AE)。

### 做开源项目

战绩：2019 年注册 GitHub，385 fo(没筛选过垃圾账户)，平均 241 contributions 每年，做开源赞助所得 **0 USD**。

[Star 前五](https://github.com/sb-child?tab=overview&from=2026-10-01&to=2026-10-28#star-%E6%A6%9C)都是死项目。

我不知道说什么了。之前我朋友的朋友从新加坡来中国出差，ta 拉我出去喝酒，ta 告诉我开源是坏的，只要开源，研究成果就会被抄走卖成商品。对了 ta 告诉我 ta 的薪水是 **306 USD 每天**。

### 找工作

有人问我为什么你不出卖劳动力呀？我可以不绕弯子的告诉你我没有劳动力可以卖。

而且今年是 2026 年，全人类都在跟显存里的 AI 争对错，而不是放下手机电脑去种地。

<details>

<summary>点击查看为什么我找不到工作</summary>

有群友发了一个[链接](https://jobs.lever.co/certik/f78c7502-51a9-4c9e-b367-9871411b15df/apply)，关于 Web3 的销售岗位，也就是在深圳区块链峰会上推销自己公司的产品，我一想万一人家都开了 AD Blocker 那我推销个毛球。

我在手机上打开在线 Markdown 编辑器编辑了一些东西转换成 PDF：

```markdown
hi我是色妹妹

在github的用户名是 @sb-child
没有推特/X，但是我有bluesky @sbchild.bsky.social
我有网站 sbchild.top，这个域名我持有几年了。

我英语很差所以如果你看不懂你自己用gooooo translate就好了

我最高学历是技校，通常我会说我是小学学历

我没有银行卡，我最喜欢 optimism l2 链，我还在用arb one，polygon，我不用ethereum l1。我还用solana链。我不用Bitcoin。

我支持的支付方式在 https://gh.sbchild.top/about/#%E6%8A%95%E5%96%82%E6%88%91

我最近正在编写我的第一个solidity合约，是 erc1155 nft 项目。什么时候公开发布我不知道。

我有 python, go, rust 开发经验，我很偏爱 rust。

我之前接过一些关于rust的外包，我还没有在任何公司就职过。

总之就是这些。别人简历也不过一页纸嘛
```

他妈的我上传之后网站说我表单有错误，我有你妈。我提交好几次都没用，我是不是也很没用，明明别人就能提交上。

我再也不相信找工作了。

直到有个人给我介绍了关于 AI 中转站的工作。我 remote 干了 17 天花了很多 AI Token 直到老板说我工作效率太低了试用期结束。我最终拿到了 **现价 14.97 USD 每天** 的工资然后我不干了。办银行卡要我出生证明但是在公安那我拿不出来，所以我让老板支付宝打给我。

</details>

### 接外包

自 2025 年底，我因为 AI 员工抢我活干，还推翻我做的事情，我辞职的时候没有说一句话，当时我拿着 **35.71 USDT 每天** 的工资。

我上一次拿到那么多钱还是给初创公司写软件，**现价 17.2 USD 每天**。

曾经给我推外包的朋友，2025 年我依靠他过的，但是 2026 年他没有接到过单子。这句话放在这里是为了防止有人拿 2026 年已经失效的方法套走我的悬赏。

总之就是这个市场已经没有了，连老年人都会用豆包。我就不写日收入了，这个可以 vibe 出来。

### 写这篇文章

有人想给我点 XMR 但是我没要。总之写这篇文章没有让我的账户多一点钱。

没有让我账户得到钱的路子我不会放在排行榜，我也不会放闪兑，买黄金，投资这种钻空子的东西。

我看了下 Analytics，文章发到 Telegram 频道，发到 [Bluesky](https://bsky.app/profile/sbchild.bsky.social/post/3myrbf3dp6k2v)，累积了两天的流量，其余那些天完全没有人看。

但是流量不是钱。不知道那些教人建站赚广告收入的在说什么。

---

如果我真的赚到钱我就直接告诉你怎么做了，但是我实在找不到怎么赚更多钱。

你有更好的赚钱方法的话快[联系我]({{< relref "/about#联系方式" >}})，我很需要，很多人都需要。
