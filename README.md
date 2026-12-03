# 东北大学校园网 IPv6 个人代理实操指南

我在东北大学校园网用 MacBook Pro、CloudCone VPS 和 AI 完成了一次个人代理部署。这份教程从购买到手机导入，每一步都给出能直接发给 AI 的提示词，以及可以继续下一步的判断标准。已有 Agent 会话可以直接打开 [PROMPTS.md](PROMPTS.md)。

本次实测确认 MacBook 到 VPS 的 Hysteria2 链路走 IPv6。**这次长时间测试已成功免流**，我在校园网上网明细中没有看到这部分 IPv6 测试流量计入学校账户。自己部署后，可按 [Step 8](#step-8) 核对自己的设备和会话。使用前先核对学校的网络使用规定、适用法律及 VPS 条款。 [东北大学校园网服务](https://xwb.neu.edu.cn/_s242/10014/mainm.psp) · [CloudCone 服务条款](https://cloudcone.com/policies/terms/) · [可接受使用政策](https://cloudcone.com/policies/use-policy/)

这份教程是对 SkYFly2233 原项目的 macOS 实操补充。服务端脚本、多用户管理和上游订阅方案来自原项目。本文贡献是部署复盘、客户端实践和 AI 提示词。原项目标注 **GPL-3.0**。本文通过链接引用上游，示例命令展示当时的操作，仓库中没有分发上游脚本或补丁。后续如分发上游派生代码，按上游许可证保留版权声明和许可证并提供对应源代码。 [原项目](https://github.com/SkYFly2233/NEU-campus-free) · [上游 LICENSE](https://github.com/SkYFly2233/NEU-campus-free/blob/main/LICENSE)

## 目录

- [怎样用 AI](#ai)
- [Step 0 准备工作](#step-0) · [Step 1 购买 VPS](#step-1) · [Step 2 验证 IPv6](#step-2) · [Step 3 连接 SSH](#step-3)
- [Step 4 部署 sing-box](#step-4) · [Step 5 创建用户和订阅](#step-5) · [Step 6 建立 SSH 隧道](#step-6) · [Step 7 导入 FlClash](#step-7)
- [Step 8 验证连接和计费](#step-8) · [Step 9 配置手机和平板](#step-9) · [日常维护](#maintenance)
- [提示词合集](PROMPTS.md) · [排障 FAQ](FAQ.md) · [截图清单](SCREENSHOTS.md)

<a name="ai"></a>

## 怎样用 AI

- **ChatGPT、Claude、Gemini 等对话式 AI**负责解释术语、看脱敏截图、对照套餐选项、读报错、告诉你下一步点哪里，也可以帮你修改提示词。购买、登录、输入密码和手机界面通常由你操作。
- **Codex、OpenCode、Claude Code 等终端 Agent**负责检查本机和 VPS、配置 SSH、审查脚本、部署和验收。尽量把每个工具的会话持续下去，换工具时只交接已完成步骤和脱敏结果。
- 给 Agent 先开只读检查。安装软件、改 SSH 或防火墙、改网络、删除文件、重启之前，让它说明影响和恢复办法，由你确认。SSH 密码、私钥口令在可信终端里输入，订阅 URL 直接在可信客户端中粘贴。校园网账号、私钥、节点文件和二维码也留在自己的设备里。
- 命令块标明执行地点，供读者理解和核对。示例里的 `VPS_IP`、`VPS_IPV6`、`YOUR_USERNAME`、`YOUR_TOKEN` 由你在本地替换。让 Agent 适配自己的系统、端口、账户和版本。

<a name="step-0"></a>

## Step 0：准备工作

**本步目标**

准备一台电脑、可登录的东北大学校园网、可选的双栈 VPS、一个对话式 AI、一个能运行终端命令的 Agent，以及 FlClash 客户端。本次用的是 Apple Silicon MacBook Pro，VPS 为 Ubuntu 24.04 LTS。主要部署过程用 OpenCode，之后用 Codex 做只读审计、客户端排障和跨设备导出。

```mermaid
flowchart LR
    A["买双栈 VPS"] --> B["查本机 IPv6"]
    B --> C["首次 SSH、补查 VPS IPv6"]
    C --> D["公钥登录、审查和部署"]
    D --> E["普通用户、SSH 隧道"]
    E --> F["FlClash、验收"]
    F --> G["手机本地导入"]
```

**需要手动完成的操作**

连上校园网，在电脑打开终端与 Agent。新开一个不含凭据的项目目录，方便保留脱敏笔记。

**推荐 Agent 提示词** · [完整 P00](PROMPTS.md#p00-项目初始化)

> 我想用学校允许的方式，在自己的双栈 VPS 上做 IPv6 个人代理实验。请先识别本机系统、终端、网络和已有代理，给我从买 VPS 到客户端验收的步骤及每步成功标志。先只读。要安装、改网络、SSH、防火墙、删文件或重启时先说明影响并等我确认。遇到图形界面或密码让我操作，不要索要凭据。遇到权限限制请指出具体一层并给可行的检查。

**关键命令及说明**（本机 Mac）

```bash
sw_vers
uname -m
ssh -V
```

分别确认 macOS 版本、处理器架构与 OpenSSH 是否可用。其他系统请 Agent 选对应工具。

**成功标志**

知道自己用的系统和架构，Agent 能在本机执行只读命令。进入 Step 1。

<a name="step-1"></a>

## Step 1：购买 VPS

**本步目标**

选一台带公网 IPv4、可分配公网 IPv6、能安装 Ubuntu 22.04 LTS 或 Ubuntu 24.04 LTS 的 VPS。结账前核对带宽、每月流量、付款周期、续费价和付费选项。

| 本次 CloudCone 实例 | 核查结果 |
| --- | --- |
| 机房和系统 | 洛杉矶 DC4，KVM，Ubuntu 24.04 LTS |
| 配置 | 1 vCPU、1 GB RAM、20 GB SSD，1 个 IPv4、3 个面板分配的 IPv6 |
| 套餐与页面报价 | 黑五 `BF-26-SSD-VPS-1`。活动页 $13.89/年起，洛杉矶 DC4 配置页显示 $14.89/年，截图中的续费栏也是 $14.89/年。实付及未来续费以账单为准 |
| 带宽和月流量 | 配置页标注 1 Gb/s、3 TB/月。部署时脚本按 3072 GiB 显示，实际扣量单位和重置日以控制台为准 |

**需要手动完成的操作**

1. **注册、验证邮箱和填写资料。** 打开 [CloudCone 登录页](https://app.cloudcone.com/login)，点 **Sign up**。依次填写姓名、能收信的邮箱、公司（选填）、密码和确认密码，再按页面提示填写来源及验证码。查看条款后点 **Create My Account**。 [CloudCone 注册页](https://app.cloudcone.com/signup)

   ![图 1 CloudCone 注册表和 Create My Account 按钮](images/01-1-cloudcone-signup.png)

   图 1 · 注册页面

   打开自己收到的 CloudCone 注册邮件，确认验证链接指向 `app.cloudcone.com`，点击正文里的 **here** 完成邮箱验证。邮件找不到时先查垃圾邮件，验证链接失效时按官方指引重发。 [CloudCone 邮箱验证帮助](https://help.cloudcone.com/en-us/article/my-account-confirmation-link-doesnt-work-dulf2c/)

   ![图 2 邮箱验证邮件，here 位于正文中](images/01-2-cloudcone-email-verification.png)

   图 2 · 点击自己邮件里的 **here**

   验证后登录，在 **Profile Information** 按页面要求填写资料。`City` 填所在城市，`Address` 填地址，确认无误后点 **Save**。CloudCone 条款要求账户资料准确。 [CloudCone 服务条款第 6 节](https://cloudcone.com/policies/terms/)

   ![图 3 Profile Information 页面上的 City、Address 和 Save](images/01-3-cloudcone-profile.png)

   图 3 · 完善账户资料

2. **打开选购页，选择机房。** 平时可从 [CloudCone VPS 选购页](https://cloudcone.com/vps/) 看常规套餐。要找本次使用的套餐，打开 [2026 年黑色星期五活动页](https://pull.hello.cloudcone.com/bf-2026-ssd-vps-sale/)，在图 4 左下角的 **BF-26-SSD-VPS-1** 卡片往下找 **Deploy Server**，进入配置页。活动或库存变化时，按页面当前显示为准。 [该黑五套餐的直达配置页](https://app.cloudcone.com/vps/542/create?token=bf-26-ssd-vps-1)

   ![图 4 黑五活动页左下角的 BF-26-SSD-VPS-1 及每年 13.89 美元起价](images/01-4-cloudcone-black-friday.png)

   图 4 · 从 **$13.89/年** 的活动卡片进入配置

   在 **Datacenter** 下拉框选 **Los Angeles, CA - DC4（$14.89/年）**，周期为 **Every 12 months**。图 5 中同一套餐的 **St. Louis, MO - DC1** 显示 **$13.89/年**。选择机房后，再看右侧的年费。

   ![图 5 Datacenter 下拉框选中洛杉矶 DC4，每年 14.89 美元](images/01-5-cloudcone-datacenter.png)

   图 5 · 选择本次部署用的洛杉矶 DC4

3. **选系统，核对下单金额。** 在 **Operating Systems** 找 **Ubuntu → Select**，`Ubuntu 22.04 - x86_64` 和 `Ubuntu 24.04 - x86_64` 都可以选。按提示填写 `Hostname`，确认 **Selected template** 显示你选的版本，再核对 IPv6、机房、年费、续费和附加项目，确认后点 **Deploy Server**。 [CloudCone VPS 部署说明](https://help.cloudcone.com/en-us/article/deploy-a-virtual-private-server-54xzxw/)

   ![图 6 Ubuntu 选择入口、合计和 Deploy Server 按钮](images/01-6-cloudcone-os-deploy.png)

   图 6 · 配置页以 **22.04 LTS** 为例，本次实际部署用的是 **24.04 LTS**

   两个版本都是 LTS（长期支持版），都能提供本教程所需的 IPv6、SSH 和 systemd。主要区别是标准安全更新的剩余时间。Canonical 列出的标准安全维护期限为 **22.04 LTS 到 2027 年 5 月**、**24.04 LTS 到 2029 年 5 月**。这个日期指标准安全维护期，届时系统仍能启动运行。新装并打算长期使用的话，优先选 24.04；已经装了 22.04 也可以继续，记得在标准维护结束前安排升级或评估 Ubuntu Pro 的延长维护。部署前按 [Step 4](#step-4) 核对脚本和依赖与所选版本的兼容性。 [Ubuntu 官方发布周期](https://ubuntu.com/about/release-cycle)

4. **余额不足时先充值。** 新账户余额不足会提示充值。打开 **Billing → Add funds**，如果使用支付宝，在 **Alipay** 一栏按结账总额充值。图 7 演示单价为 $14.89 时输入 **15 美元**，点 **Add** 后按支付宝页面完成。余额到账后返回原配置页，确认机房、系统和合计，继续 **Deploy Server**。在 **Invoices** 核对账单和实际扣款。 [CloudCone 充值说明](https://help.cloudcone.com/en-us/article/how-to-add-funds-to-your-account-1n6vknv/) · [CloudCone VPS 计费说明](https://help.cloudcone.com/en-us/article/how-billing-works-for-promotional-plans-and-virtual-private-servers-19bj5lr/)

   ![图 7 Billing 下的 Add funds 和 Alipay 充值入口](images/01-7-cloudcone-add-funds.png)

   图 7 · 余额不足时从 **Add funds** 充值

5. **等待部署。** 提交订单后，CloudCone 会打开 **Order Intelligence** 页面。`PENDING` 表示 VPS 正在排队。可以看 **Position in queue** 和 **Wait time** 了解进度，订单获受理后页面会自动刷新。

   ![图 8 CloudCone 部署队列，状态为 PENDING](images/01-8-cloudcone-build-queue.png)

   图 8 · 下单后等待 VPS 部署

6. **查收服务器信息，确认开通。** 部署后，CloudCone 会把服务器信息发到注册邮箱。**VPS Information** 列出主机名和配置，**VPS Credentials** 提供公网 IP、登录用户名和初始密码。如果邮件里的用户名是 `root`（Linux 管理员账号），对应的 **Password** 就是 VPS 的初始 root 密码，供 [Step 3 首次 SSH 登录](#step-3) 时使用。CloudCone 账号密码用于登录网页面板。服务器初始密码只在可信终端输入。

   ![图 9 CloudCone VPS 开通邮件，服务器配置及登录信息的位置](images/01-9-cloudcone-deployed-email.png)

   图 9 · 开通邮件中的服务器信息和首次登录凭据

   收到邮件时 VPS 可能还要几分钟启动。部署队列结束后，页面会跳转到实例管理页。也可以从服务列表打开实例，确认页头显示 **Online**。 [CloudCone VPS 部署说明](https://help.cloudcone.com/en-us/article/deploy-a-virtual-private-server-54xzxw/)

7. **在面板启用 IPv6。** 在实例管理页左侧点 **Networking**，再点 **IP ADDRESSES** 旁的 **Enable IPv6**。图 10 里启用前已列出的是公网 IPv4 地址。

   ![图 10 CloudCone 实例管理页左侧的 Networking 和 IP ADDRESSES 旁的 Enable IPv6](images/01-10-cloudcone-enable-ipv6.png)

   图 10 · **Networking → Enable IPv6**

   点完后到左侧 **Tasks** 查看刚提交的任务。`PENDING` 表示排队，`RUNNING` 表示正在处理，`COMPLETE` 表示已完成。只要对应任务已出现在列表里，就不要重复点 **Enable IPv6**。任务还在排队或运行时，等它处理完。

   ![图 11 CloudCone Tasks 中的 PENDING、RUNNING 和 COMPLETE 状态](images/01-11-cloudcone-ipv6-task-status.png)

   图 11 · 在 **Tasks** 查看进度

   任务完成后，回到 **Networking → IP ADDRESSES**。如图 12，原有 IPv4 仍在列表中，红框标出本次新增的 3 个 IPv6 地址。确认面板已分配地址后，进入 Step 2 检查实际连通性。 [CloudCone IPv6 指南](https://help.cloudcone.com/en-us/article/how-to-attach-ipv6-addresses-on-your-virtual-private-server-13qunc5/)

   ![图 12 CloudCone IP ADDRESSES 中红框标出的三个新增 IPv6 地址](images/01-12-cloudcone-ipv6-assigned.png)

   图 12 · 面板已分配 3 个 IPv6 地址

**推荐提示词**（发给 ChatGPT） · [完整 P01](PROMPTS.md#p01-vps-套餐选择对话式-ai)

> 我会上传 CloudCone 套餐和结账的脱敏截图。请核对公网 IPv4、IPv6、可选的 Ubuntu 22.04 LTS 或 24.04 LTS、机房、规格、带宽、月流量、首次付款、续费和附加费用。分清活动价、结账价和账单，缺项就指给我看在哪里找。告诉我付款前和开通后分别要看到什么。若只看到 Pending，请判断是实例未上线还是某项后台任务在排队。由我登录和付款，不要索要账号密码或验证码。

**关键命令及说明**

购买和开通都在网页完成。首次登录 VPS 后可执行 `cat /etc/os-release` 核对实际系统版本。

**成功标志**

实例在线、能找到管理地址和 IPv6 分配记录，系统选择已确认。VPS 内是否真正有 IPv6 留到 Step 2 和 Step 3 联合核对。 [S02 实例和 IPv6 分配](SCREENSHOTS.md#s02)

**遇到问题怎么办**

刚下单时，图 8 的 `PENDING` 属于部署队列。实例上线后，DNS 和磁盘维护等后台任务也可能分别显示 `PENDING`，本次就遇到了它们隔夜仍在排队。先看实例状态、SSH 和实际网络。实例长时间未上线或后台任务影响使用时，查看 [CloudCone 状态页](https://status.cloudcone.com/)，在官方面板用工单提供任务信息，避免重复部署。见 [FAQ](FAQ.md#q01)。

<a name="step-2"></a>

## Step 2：验证 IPv6 网络环境

**本步目标**

你负责确认电脑连着要测试的校园网，并在 CloudCone 的 **Networking** 页面找到已分配的 IPv6。用 ChatGPT 看懂检查结果，让终端 Agent 跑检查。先查本机，再通过 Step 3 首次登录 VPS，补查服务端后进入部署。

### 2.1 先把提示词分别发给 ChatGPT 和 Agent

**发给 ChatGPT**

```text
我正在用自己的电脑检查校园网 IPv6，CloudCone 面板已显示分配给 VPS 的 IPv6。我会让终端 Agent 检查，再把脱敏结果发给你。请用新手能懂的话告诉我，我现在需要确认什么，以及怎么读这三项结果：本机能否通过校园网访问 IPv6、本机能否通过 IPv6 到达 VPS、VPS 能否通过 IPv6 访问公网。哪一项没有证据，请告诉我该让 Agent 补测什么。每次只给我一个下一步和它的完成标志。
```

**发给终端 Agent** · [完整 P02](PROMPTS.md#p02-ipv6-环境检测)

```text
请在我连着校园网的电脑上做一轮只读 IPv6 检查。先识别本机系统、正在使用的网络接口和代理状态，再选适合的工具检查全局 IPv6、路由，并做一次走校园网原生链路的 IPv6 HTTPS 小请求。确认不了实际路径时，标成待验证。若能从我本地提供的数据中取得自有 VPS 的 IPv6，可以顺便测试到 VPS 的 IPv6 路径，探测未回应时说明还能查什么。现在尚未首次 SSH 登录的话，VPS 内部检查留到登录后。

请分别汇报「本机公网 IPv6」「本机到 VPS 的 IPv6」「VPS IPv6 出站」，每项写「通过 / 未通过 / 待验证」、一条证据和下一步。输出用 VPS_IPV6 等占位符。不要自行关代理、改网络或防火墙、重启和安装软件。
```

### 2.2 在 Mac 上做前两项检查

1. **Mac 能否通过校园网访问 IPv6。** 连接你要测试的校园网，让 Agent 记录当前网络接口，发一笔 IPv6 HTTPS 请求，再核对请求实际走的是 Wi-Fi 还是代理的虚拟接口。只有确认走校园网原生链路，才记为通过。可以让 Agent 用下面这条命令测试，`-6` 指定 IPv6，`--noproxy '*'` 跳过 curl 的显式代理。系统 TUN 的路径还要另查。

   ```bash
   curl -6 --noproxy '*' --max-time 10 -sS -o /dev/null -w 'HTTP %{http_code}\n' https://www.cloudflare.com/
   ```

   脱敏输出示例是 `HTTP 200`。同时请 Agent 给出路由或接口证据。如果 HTTPS 报错或实际路径不清楚，先把这一项标成「未通过」或「待验证」。

2. **Mac 能否通过 IPv6 到达自己的 VPS。** 从 CloudCone 的 **Networking** 复制一条刚分配的 IPv6，在本机交给 Agent 测试已经知道的 SSH 端口。下例用默认的 22 端口，执行前替换 `VPS_IPV6` 和端口。成功表示 TCP 能到达该端口。超时可以继续查 VPS 的地址、路由和防火墙。

   ```bash
   nc -6 -vz -G 5 VPS_IPV6 22
   ```

| Agent 的反馈 | 接下来怎么做 |
| --- | --- |
| 本机走校园网原生链路的 IPv6 HTTPS 已通过，VPS 内部检查待验证 | 进入 Step 3。如果首次登录时到 VPS 的 IPv6 还没测通，可先通过 IPv4 管理入口登录 |
| 本机 IPv6 未通过，或当前代理让实际路径难以判断 | 把脱敏结果发给 ChatGPT，请它指出最该补查的一项。让 Agent 先核对当前网络、路由和代理状态。需要临时关闭代理做对照时，由你决定并操作 |
| 本机公网 IPv6 通过，但到 VPS 的 IPv6 `ping` 未回应 | 让 Agent 单独检查你自己的 VPS SSH 端口是否可经 IPv6 到达。仍无通路证据时，可先用 IPv4 SSH 登录，再查 VPS 地址和路由 |
| 已登录，但 VPS 内地址与面板不一致，或 IPv6 HTTPS 出站失败 | 让 Agent 找出证据差异，给出只读诊断和下一步。等问题定位并复测通过后再部署 |

如果面板已分配 IPv6，但系统里没有相应地址，先保留可用的管理连接，让 Agent 核对实例的地址和路由。需要调整网络配置时，先确认备份和恢复方式，再决定是否修改。

<a name="ipv6-vps"></a>

### 2.3 SSH 登录后，补查 VPS 的 IPv6 出站

检查本机 IPv6 和探测 VPS 是否可达时不需要服务器密码。补查 VPS 内部前，先按 [Step 3](#step-3) 登录。如果 SSH 提示输入服务器账号密码，由你在终端输入 Step 1 开通邮件里的 **Password**。已用密钥登录的读者可以直接继续。向 ChatGPT 或 Agent 转述时，只需说「已登录」或提供脱敏报错。

```text
我已通过 Step 3 登录 VPS，请继续补完 IPv6 检查。只读核对 VPS 系统里的 IPv6 与面板分配是否一致、是否有 IPv6 默认路由，以及从 VPS 发起的 IPv6 HTTPS 是否成功。刚才本机到 VPS 的 IPv6 如果没有结论，请一起补测。按先前的三项格式汇报证据和下一步，并说明现在是否满足进入 Step 4 的条件。配置不一致时先说明现象和检查建议，不直接改动服务器。
```

**在 Ubuntu VPS 的 SSH 会话里**执行下面的检查。前两条分别显示全局 IPv6 地址和默认路由。第三条确认 VPS 能通过 IPv6 发出 HTTPS 请求。

```bash
ip -6 addr show scope global
ip -6 route show default
curl -6 --noproxy '*' --max-time 10 -sS -o /dev/null -w 'HTTP %{http_code}\n' https://www.cloudflare.com/
```

请 Agent 对照地址列表与 CloudCone 面板，并在报告里隐藏实际地址。如果地址缺失，先用仍可用的 IPv4 管理连接排查。修复后回到 Mac 重测到 VPS 的 IPv6 连通性。

**成功标志**

- **可以去 Step 3**。Agent 已确认本机通过校园网原生 IPv6 发起 HTTPS 请求成功。VPS 内部检查可先标为待验证。
- **可以去 Step 4**。已确认本机原生 IPv6 可用、本机能经 IPv6 到达这台 VPS，且 VPS 内有与面板分配匹配的 IPv6，能通过 IPv6 发起公网 HTTPS 请求。请 Agent 分别给出这三项的证据。

<a name="step-3"></a>

## Step 3：通过 SSH 连接 VPS

**本步目标**

先用 SSH 登录自己的 VPS，再让 Agent 配好公钥登录和本机别名。公钥放到服务器，私钥留在电脑，私钥口令用来解锁本机的私钥。配好别名后，可以用 `ssh your-vps` 连接。

### 3.1 先把提示词分别发给 ChatGPT 和 Agent

**发给 ChatGPT**

```text
我已收到 CloudCone 的 VPS 开通邮件，正准备按 Agent 的提示完成首次 SSH 登录和公钥配置。我会把脱敏的终端提示发给你。请告诉我现在是核对服务器指纹、输入邮件里的服务器密码、创建 SSH 密钥，还是解锁已有私钥。我需要在哪个终端输入什么，完成后应该看到什么？一次只给我一个下一步，不要索要真实密码、口令或私钥。
```

**发给终端 Agent** · [完整 P03](PROMPTS.md#p03-ssh-连接与密钥)

```text
请协助我登录自己的 VPS 并配置 SSH 公钥登录。先检查本机 OpenSSH、现有密钥的公钥和别名，再指导我通过服务商控制台或其他可信渠道核验主机指纹。指纹不一致或无法核验时先暂停。首次登录需要服务器密码的话，我自己在终端输入。

已有合适密钥就先说明如何沿用；确实需要新建时，先告诉我你将用 ssh-keygen 创建一对 Ed25519 密钥及文件保存在哪儿。等我确认后，优先在我可操作的本机交互终端运行。每次打开新终端或执行会等待我输入的命令前，先告诉我这一窗口是在登录 VPS、创建密钥，还是用密钥重新登录，以及会出现什么提示、需要我输入哪种密码或口令。如果你无法打开交互终端，就给我这一条命令和提示说明，由我在本机运行。不要代选空口令、接受覆盖，或索要私钥和密码。

安装服务器公钥或新增 SSH 别名前，先让我确认改动范围。保留现有密钥、SSH 配置和已打开的登录会话，只把 .pub 公钥加到正确的服务器账户。完成后另开新连接，用指定密钥验证公钥登录，汇报目标用户、系统和可用的地址族。认证失败先定位原因，禁用密码登录、改 root 权限和改防火墙需另行确认。
```

### 3.2 首次登录并核对服务器

1. **在 Mac 打开一个终端窗口。** 终端命令可以让 ChatGPT 或 Agent 按你的系统、账号和端口写好。下例用 IPv4 和默认 SSH 端口 22。用户名和 VPS 地址以开通邮件或面板为准。

   ```bash
   ssh -4 -p 22 YOUR_USERNAME@VPS_IP
   ```

2. **遇到首次连接提示时，核对主机指纹。** 终端会给出密钥类型和 `SHA256:FINGERPRINT` 一类的指纹。用 CloudCone 的控制台或其他可信渠道独立核对同一类型的指纹。例如终端提示 ED25519 时，可以在已登录的 VPS 控制台运行 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`，查看该服务器的 ED25519 主机公钥指纹。两边一致才继续。指纹异常或暂时取不到可信证据时，让 Agent 先查原因。
3. **遇到服务器账号密码提示时，在原来的窗口输入。** `YOUR_USERNAME@VPS_IP's password:` 要的是开通邮件 **VPS Credentials** 里的 **Password**。用户名是 `root` 时，输入该 VPS 的初始 root 密码。键入时通常没有回显，打完按回车即可。看到远端 Shell 提示符后，请 Agent 在 VPS 上用 `whoami` 和 `cat /etc/os-release` 核对远端账号和系统。保留这个窗口，也可以用它补查 [Step 2.3 的 VPS IPv6 出站](#ipv6-vps)。

### 3.3 配好公钥，再开一个窗口验证

1. **在 Mac 上选一把密钥。** 已有合适的密钥可以沿用。需要新建时，先让 Agent 检查 `~/.ssh` 和文件名，在另一个本机窗口运行下例。`-t` 选择密钥类型，`-f` 指定保存路径。

   ```bash
   ssh-keygen -t ed25519 -f "$HOME/.ssh/YOUR_KEY_NAME"
   ```

   出现 `Enter passphrase` 时，设置这把私钥的口令，并按 `Enter same passphrase again` 再输一次。看到 `Overwrite (y/n)?` 就输入 `n`，请 Agent 改用未占用的文件名。`Your public key has been saved` 表示公钥文件已生成。

2. **把公钥交给 Agent 配置。** 让 Agent 把 `.pub` 公钥追加到 VPS 对应账号的 `~/.ssh/authorized_keys`，再在 Mac 的 `~/.ssh/config` 增加类似 `your-vps` 的别名。私钥一直留在 Mac。请 Agent 核对别名里的主机、用户名、端口和密钥路径。
3. **在 Mac 另开一个终端测试。** 第一条命令显示别名实际采用的设置。第二条发起公钥认证，`-v` 会显示认证结果。需要验证地址族时，请 Agent 分别加 `-4` 或 `-6` 实测。

   ```bash
   ssh -G your-vps
   ssh -v -o IdentitiesOnly=yes -o PreferredAuthentications=publickey your-vps
   ```

   如果出现 `Enter passphrase for key`，输入这把私钥的口令。日志出现 `using "publickey"` 且进入预期的远端账号，说明公钥登录成功。遇到 `Permission denied` 时保留旧会话，先核对远端用户名、是否装了对应的公钥，以及本机实际选中的密钥。 [FAQ](FAQ.md#q02)

**成功标志**

- **首次登录成功**。终端进入预期的 VPS，Agent 核对了远端用户和系统。已有 SSH 会话可以用于补查 Step 2。
- **公钥登录配置完成**。保留原会话，再开一个连接，用别名和指定私钥登录成功。Agent 确认用的是公钥认证，新的连接可以进入正确的账户。IPv4 或 IPv6 只写实际验证过的结果。回到 [Step 2](#step-2) 补查 IPv6，全部通过后再进 [Step 4](#step-4)。

本次先通过密码登录排查，在确认公钥可双栈登录后才做 SSH 密码登录加固和 UFW 配置。后来也用恢复可用的 noVNC 控制台独立核对了主机指纹。加固需要单独决定，保留能用的会话和恢复通道后再做。

**可选备份**（macOS）

在「磁盘工具」创建加密 DMG，把私钥副本放进去，推出后重新挂载验证确实能读取正确文件。`hdiutil isencrypted "$HOME/SSH-Backup.dmg"` 可查镜像是否加密，路径需换成自己的。只看到 `encrypted: YES` 时，还要核对镜像确实装进了私钥。本次历史有一次 `private-key-count: 0`，最终备份可恢复性待确认。保留正在使用的原密钥，并单独保存备份口令。

<a name="step-4"></a>

## Step 4：部署 sing-box

**本步目标**

让 sing-box 提供 Hysteria2 和 TUIC 节点。先让 ChatGPT 帮你看懂安装方案，再让终端 Agent 在自己的 VPS 上审查、部署和验收。订阅和管理入口保留在 VPS 回环地址，之后通过 SSH 隧道访问。

### 4.1 先发提示词，等 Agent 出审查结果

**发给 ChatGPT**

```text
我已经通过 SSH 和 IPv6 检查，准备参考 SkYFly2233/NEU-campus-free 在自有 VPS 上部署 sing-box。请用新手能懂的话介绍安装前要确认什么。等我发来 Agent 的脱敏审查摘要后，请帮我看懂脚本版本、会改的服务和端口、SSH 是否保留、管理和订阅是否只在 VPS 本机监听、出错怎么恢复。若还缺证据，请告诉我让 Agent 补查哪一项，以及什么时候可以确认安装。
```

**发给终端 Agent** · [完整 P04](PROMPTS.md#p04-安装脚本安全审查)

```text
请只读审查 SkYFly2233/NEU-campus-free 的 README、安装脚本、sb-user、模板和二次下载。结合我已能 SSH 登录的 VPS，核对系统、CPU 架构、已装服务、磁盘、端口和防火墙。固定候选版本或提交，核对 SHA256 和官方 sing-box 归档，列出实际安装命令、依赖及改动清单。

请特别标出脚本会不会动 SSH、UFW、Netplan，是否会启动默认 nginx、开放额外端口或启用 WARP。请说明怎样让管理和订阅始终只监听回环、怎样保留现有 SSH 会话，以及失败后怎么恢复。最后给我「可以确认安装 / 需要补查」、理由和下一步。本轮只做审查，不执行安装或改 VPS。
```

拿到审查报告后，按顺序核对三项。

1. **看版本。** 请 Agent 写明脚本对应的版本或提交、文件 SHA256 和二次下载的来源。Ubuntu 的 CPU 架构要与官方归档一致。哈希和 Shell 语法检查能核对文件与语法，脚本行为和二次下载还要审阅。
2. **看影响范围。** 请 Agent 列出将安装或启动的服务、节点 UDP 端口和防火墙变更。重点核对默认 nginx 是否可能占用端口，以及订阅和管理服务是否绑定 VPS 的回环地址。
3. **看恢复路径。** 确认现有 SSH 会话可保留，服务商控制台可用，知道要备份哪些文件以及安装失败时怎样恢复。审查项查清后，再发送下一段。

### 4.2 用户确认后，让 Agent 安装并验收

保留当前 SSH 会话，确认还有可用的恢复入口。你负责确认安装范围、依赖、允许的端口和回滚方法。

**推荐 Agent 提示词** · [完整 P05](PROMPTS.md#p05-经确认后正式部署)

```text
SSH 和双栈已通过。我只授权执行刚确认的脚本版本、参数及变更范围。请在安装前复核脚本哈希、官方归档架构、回环绑定、UFW 策略和恢复方案。确认一致后部署 Hysteria2、TUIC 和所需订阅服务，保持现有 SSH 可用，管理和订阅始终只在回环访问。

安装后逐项验收配置、sing-box、sb-user-web、流量采集定时器、回环 TCP、预期节点 UDP、防火墙及新开的 SSH 连接。每项给出「通过 / 未通过 / 待验证」和一条证据，最后告诉我能否进入 Step 5。请给出脱敏摘要。遇到超时、未授权变更、哈希不符或异常监听时先停下，说明已执行到哪一步和最小排查方案。不要关防火墙、改 SSH 权限、改 Netplan 或重启。
```

### 4.3 看 Agent 的输出，确认是否完成

安装命令由 Agent 按刚审查的版本写出。执行结束后先看它返回的验收摘要。遇到超时，先核对服务、监听和安装日志，找出进程停在哪一步，再决定是否重试。

| 检查项 | 本次部署的成功标志 |
| --- | --- |
| 配置和服务 | sing-box 配置校验通过。`sing-box`、`sb-user-web`、`sb-user-collect.timer` 逐项显示 `active` |
| 订阅与后端 | nginx 的 `8443/TCP` 和 `sb-user-web` 的 `18081/TCP` 均只监听回环 |
| 节点监听和防火墙 | 当前已创建节点的 UDP 端口有监听，实际监听与批准的端口相符。UFW 保持启用，入站规则符合安装方案。Step 5 创建普通用户后，再核对其端口 |
| SSH | 另开一个 SSH 连接，仍可用预期账号登录 VPS |

四项都通过，就可以继续 Step 5。如果 Agent 只报告了 sing-box 已启动，继续让它补验其余项。安装超时、监听异常或某项没通过时，先把脱敏结果交给 ChatGPT，请它帮你找出应优先补查的一项，再让 Agent 核实实际状态。 [通用排障](FAQ.md#general)

**关键命令参考**（先在 Mac 审查文件，再在 VPS 验收服务）

需要运行的命令可以让 ChatGPT 或 Agent 根据实际环境写好。下面两条在本机下载并审阅脚本后使用。`shasum` 计算文件哈希，供你和预期值比对。`bash -n` 检查 Shell 语法。脚本实际行为和二次下载仍需审查。

```bash
shasum -a 256 sing-box.sh sb-user.py
bash -n sing-box.sh
```

安装命令由 Agent 根据已审查的脚本版本和 VPS 环境写出。先核对归档架构、参数和文件哈希，确认后再执行。 [sing-box 官方发布](https://github.com/SagerNet/sing-box/releases)

以下为 Ubuntu VPS 上常用的只读验收命令。第一条检查 sing-box 配置，路径按实际安装调整。`systemctl is-active` 的每一行都应为 `active`。两条 `ss` 分别查看 TCP 和 UDP 监听，`ufw status` 查看防火墙规则。需要管理员权限时，用已获授权的账号加 `sudo`。

```bash
/etc/sing-box/sing-box check -C /etc/sing-box/conf
systemctl is-active sing-box sb-user-web sb-user-collect.timer
ss -lntp
ss -lunp
ufw status verbose
```

<a name="step-5"></a>

## Step 5：创建普通用户并获取订阅

**本步目标**

用 `sb-user` 准备一个供客户端日常使用的普通用户，取得它的订阅。订阅是一份可更新的配置，里面可能引用一份单独的节点列表，称为 `provider`。

### 5.1 先复制提示词

**发给 ChatGPT**

```text
我已完成 sing-box 服务验收，接下来要给自己的客户端准备一个普通用户。请告诉我需要决定哪些事，比如用户名、个人流量额度，以及怎么从 Agent 的脱敏结果确认权限、订阅和节点列表都正常。如果结果只显示 HTTP 200，或主配置里看不到节点，请告诉我应该让 Agent 补查什么。一次只给我一个下一步，不要索要真实订阅地址或节点凭据。
```

**发给终端 Agent** · [完整 P06](PROMPTS.md#p06-创建普通用户与检查订阅)

```text
请先只读检查我的 VPS 上 sb-user 的版本行为、现有用户和端口。告诉我首个用户是否会成为管理员、有没有合适的普通用户可沿用、当前版本的额度参数怎么填，以及新增用户会改哪些 UDP 监听和 UFW 规则。需要新增时，先让我确认用户名、额度和变更范围，再创建普通用户。

在 VPS 回环上验证该用户已启用且角色正确、节点端口就绪、主订阅可解析。如果主配置通过 proxy-providers 引用节点列表，请再验证实际被引用的列表和节点数量。真实订阅 URL 只让我从自己的可信终端或受保护文件复制。请按角色、端口、主订阅、节点列表逐项汇报状态和下一步，别把 URL、密码、Token、二维码或原始响应输出到聊天。
```

### 5.2 确认普通用户，再复制订阅

1. **核对账号。** 让 Agent 在 VPS 用 `sb-user --help` 和 `sb-user list` 检查当前版本及已有用户。已有合适的普通用户可以沿用。若首个用户会自动成为管理员，先确定管理员和日用账号，再指定普通用户名和个人额度。
2. **核对节点。** 请 Agent 确认普通用户已启用，让它比对该用户的 UDP 监听与 UFW 规则。本次普通用户的 Hysteria2 和 TUIC 分别监听 UDP `30001` 和 `40001`。
3. **核对两次读取。** 让 Agent 在 VPS 回环请求主订阅，确认返回 HTTP 200 且正文能解析为配置 YAML。主配置含 `proxy-providers` 时，请它继续读取被引用的节点列表，确认也返回 HTTP 200、能解析且有预期节点。若收到网页、权限错误或空列表，先查对应账号、请求路径和节点生成结果。
4. **在可信终端里复制 Clash 订阅。** 在 `sb-user show` 的私有输出里找 Clash 订阅 URL。本次路径形如 `http://127.0.0.1:8443/user/YOUR_TOKEN/clash-campus-free`。将真实 URL 留在自己的设备上，等 Step 6 建好隧道后，在 Step 7 粘贴到 FlClash。

**成功标志**

Agent 确认普通用户已启用、角色正确，节点的 UDP 监听及 UFW 规则相符。VPS 回环上的主订阅可以解析，引用的 provider 也能取到预期节点。你知道从哪里安全复制自己的订阅 URL，可以进入 [Step 6](#step-6)。

**关键命令参考**（VPS）

可以让 Agent 按当前版本写出对应命令。先用 `--help` 查看本机版本支持的用法，`list` 查看现有用户及用量，汇报时只用匿名摘要。

```bash
sb-user --help
sb-user list
```

下面是本次 `sb-user` 版本的写法，供核对。已有管理员、且你确认需要新增时，才用 `add` 创建普通用户。该版本的 `0` 表示不设个人额度，VPS 套餐的总流量限制仍适用。`add` 和 `show` 可能返回凭据，示例用 `umask 077` 限制新文件权限，并用 `set -C` 防止覆盖已有文件。

```bash
(umask 077; set -C; sb-user add YOUR_USERNAME 0 > "$HOME/YOUR_USERNAME-created.private")
(umask 077; set -C; sb-user show YOUR_USERNAME > "$HOME/YOUR_USERNAME-subscription.private")
```

<a name="step-6"></a>

## Step 6：建立 SSH 本地端口转发

**本步目标**

`127.0.0.1` 指当前设备自己。SSH 隧道让 Mac 上的 `127.0.0.1:8443` 连到 VPS 的 `127.0.0.1:8443`，FlClash 借它更新订阅。代理节点的实际连接走 VPS 的公网 UDP 端口。

### 6.1 先复制提示词

**发给 ChatGPT**

```text
我的 VPS 上订阅已经可以从服务器本机访问。现在要用 SSH 隧道，让电脑上的 FlClash 读取回环订阅。请告诉我前台终端会看到什么，什么时候应该保留窗口，以及怎么判断 Agent 已验证主订阅和节点列表。如果端口被占用、终端一直等待或取不到订阅，请根据我发来的脱敏状态给出一个下一步。不需要我发完整 URL 或私钥口令。
```

**发给终端 Agent** · [完整 P07](PROMPTS.md#p07-ssh-本地端口转发)

```text
我有已核验的 VPS SSH 别名，Step 5 的订阅在 VPS 回环上可用。请先核对本机端口、监听进程，以及 VPS 订阅实际使用的协议和回环端口。已经有健康隧道时先验证并沿用，端口被别的进程占用时先报告，不要终止或改配置。

请根据我的环境写出 OpenSSH 命令，并在本机前台交互终端启动仅绑定回环的转发，启用 ExitOnForwardFailure。执行前告诉我哪个窗口用来跑隧道，若提示私钥口令由我在该窗口输入。如果你无法用交互终端，把这一条命令交给我运行。启动后从另一个窗口检查监听是否属于 SSH，再用实际的本机回环地址验证主订阅和 provider。只汇报监听状态、HTTP 状态码、解析结果和下一步。不要显示真实订阅 URL 或正文，也不要擅自做自动重连、钥匙串或持久配置。
```

### 6.2 用两个 Mac 终端建立并验证隧道

1. **在 Mac 检查端口。** 用下方 `lsof` 命令看 `8443/TCP` 的监听。看到已有进程时，先让 Agent 确认它是否是通往自己 VPS 的健康隧道。发现其他进程时，请 Agent 核对主订阅和 provider 对本地端口的要求。
2. **在窗口 A 启动前台隧道。** 执行下方 `ssh -N` 命令。若出现 `Enter passphrase for key`，在这里输入 Mac 私钥的口令。SSH 保持运行且窗口没有返回命令提示符时，保留该窗口。
3. **在窗口 B 验证。** 再运行一次 `lsof`，预期看到 `ssh` 在 `127.0.0.1:8443` 监听。让 Agent 从 Mac 的回环地址重新读取主订阅和 provider。若已有监听但取不到订阅，请它检查隧道另一端的回环服务、订阅路径及 provider 的端口。 [FAQ](FAQ.md#q06)

**关键命令参考**（Mac）

有 `lsof` 的系统可以用第一条检查本地端口占用。第二条用 OpenSSH 前台建立回环转发。`-N` 只做转发，`ExitOnForwardFailure=yes` 让建立转发失败时明确退出。两侧地址、端口和别名可以让 Agent 根据实际环境写好。

```bash
lsof -nP -iTCP:8443 -sTCP:LISTEN
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8443:127.0.0.1:8443 your-vps
```

Agent 的脱敏输出可以长这样。

```text
Mac 监听        ssh | 127.0.0.1:8443 | LISTEN
主订阅          HTTP 200 | 配置 YAML 可解析
provider       HTTP 200 | 节点列表可解析，数量符合预期
```

**成功标志**

本机的回环监听和两次订阅读取均通过。保持窗口 A 运行，再去 [Step 7](#step-7)。如果关闭窗口、按 `Ctrl+C` 或重启 Mac，下次同步前重新运行 SSH 隧道并验证。

<a name="step-7"></a>

## Step 7：在 FlClash 导入订阅

**本步目标**

把订阅加到 Mac 的 FlClash，选好生效的配置、策略组和节点，再用一笔网页请求验证。本次客户端版本是 `0.8.99`。让 ChatGPT 根据你实际看到的界面指路，让终端 Agent 检查隧道和客户端运行状态。

### 7.1 先复制提示词

**发给 ChatGPT**

```text
我已建立 SSH 隧道，要在 Mac 的 FlClash 导入自己的订阅。请根据我的客户端版本和脱敏界面，每次告诉我下一步点哪里以及成功后会看到什么。顺序是添加 URL、同步、启用配置、选择生效的策略组和节点、用一个网页验证。若同步失败或网页能打开但看不到节点命中，请告诉我该让 Agent 核对什么。订阅地址由我自己粘贴到 FlClash。
```

**发给终端 Agent** · [完整 P08](PROMPTS.md#p08-flclash-导入与连接检查)

```text
请先只读检查我的 Mac 架构、FlClash 版本、SSH 隧道、主订阅与节点列表。需要安装时，请告诉我在官方 Release 选哪个构建，由我安装。我会在 FlClash 里粘贴订阅、更新并启用配置。不能操作图形界面时，告诉我应点哪个菜单和应该看到什么。

请协助确认当前生效的配置、策略组和实际选中的 IPv6 Hysteria2 节点，保留证书验证。由我确认后启用系统代理，并用一笔小的网页请求测试。请从 FlClash 连接记录或获准查看的运行状态判断该请求命中了哪个节点。分开汇报订阅同步、配置选中、实际请求这三项，有缺口只指出下一项该查什么。TUN 需要时另说明影响，等我确认。不要输出真实订阅 URL、节点凭据或原始配置。
```

### 7.2 添加订阅、手动同步并启用

1. **安装对应版本。** Agent 如果提示还没安装，从 FlClash Release 下载与你的 Mac 匹配的构建。Apple Silicon 选 arm64，Intel 选 x64。下图为本次使用的 0.8.99。 [FlClash v0.8.99](https://github.com/chen08209/FlClash/releases/tag/v0.8.99)
2. **添加 URL。** 保持 Step 6 的 SSH 隧道。在左侧打开「配置」，点右下角「添加配置」，从 URL 导入入口粘贴 Step 5 拿到的普通用户订阅。
3. **同步和选中配置。** 点右上角的同步按钮，在对应卡片检查更新时间是否变为本次时间。再点击卡片，看到卡片高亮后进入「代理」页。图 13 的「6 小时前」是拍图时的上次更新时间。若手动同步后时间没更新，或客户端报错，请 Agent 复查本机回环监听、主订阅和 provider。 [FAQ](FAQ.md#q04)

![图 13 Mac FlClash 配置页中的添加配置、同步按钮和高亮配置卡片](images/07-1-flclash-mac-config.png)

图 13 · ① 添加配置，② 同步，③ 查看更新时间并选中配置

### 7.3 在代理页选择节点

1. 点左侧的地球图标进入「代理」，打开这份配置里的「节点选择」。选一张 Hysteria2 卡片，确认卡片高亮。图 14 的地址与主机名已换成节点编号。
2. 可以点「延迟测试」，等卡片显示毫秒数。请 Agent 核对测试网站的规则实际进入哪个策略组。如果请求走「自动选择」，要在下一节的连接记录里确认实际出站节点。

![图 14 Mac FlClash 代理页中的节点选择、选中的 IPv6 Hysteria2 卡片和延迟测试按钮](images/07-2-flclash-mac-node.png)

图 14 · ① 节点选择，② 高亮的 Hysteria2 节点，③ 延迟测试

<a name="flclash-live-connections"></a>

### 7.4 开启系统代理，查看实时连接

1. 回到「仪表盘」，打开「系统代理」，确认显示「已开启」。虚拟网卡（TUN）按需开启。遇到校园认证或查询异常，先请 Agent 检查分流。 [FAQ](FAQ.md#q03)

   ![图 15 Mac FlClash 仪表盘的系统代理开关和实时连接入口](images/07-3-flclash-mac-system-proxy.png)

   图 15 · ① 系统代理开关，② 左侧的实时连接入口

2. 在浏览器打开一个会按规则走代理的小网页，再切到「实时连接」。按域名和刚才的访问时间找请求。顺着域名下方的箭头读到最后一项，它显示这笔请求实际用到的节点。图 16 的请求经「自动选择」命中 Hysteria2。若看到 `DIRECT` 或链尾是另一个节点，请 Agent 检查对应规则和生效组，再重新打开网页测试。

   ![图 16 Mac FlClash 实时连接里的请求域名和链路末尾的 Hysteria2 节点](images/07-4-flclash-mac-live-connection.png)

   图 16 · ① 找到刚访问的域名，② 看链路末尾的实际节点

**成功标志**

FlClash 显示订阅更新成功，新配置已启用，预期节点已加载。一笔成功的网页请求在连接记录里命中了选定的 Hysteria2 节点。接着到 [Step 8](#step-8) 核实实际传输的地址族和校园网计费。

**关键命令参考**（本机 Mac）

`uname -m` 查看 Mac 的处理器架构，`scutil --proxy` 查看 macOS 系统代理配置。实际请求走了哪条规则，仍以 FlClash 的连接记录为准。其他系统可以让 Agent 写对应的检查命令。

```bash
uname -m
scutil --proxy
```

<a name="step-8"></a>

## Step 8：验证 IPv6 连接及实际计费

**本步目标**

分别回答代理能否使用、Mac 到 VPS 是否走 IPv6、学校账户是否扣了这次流量。

**推荐 Agent 提示词** · [完整 P09](PROMPTS.md#p09-ipv6-路径与计费验证)

> 请用一次小请求核对 FlClash 的实际节点、协议和出口是否符合我的 VPS。按对应节点端口区分 IPv6 和 IPv4；只有我同意抓包时，才在自有 VPS 做短时、限端口的观察，并只汇报计数、协议、地址族和时间窗口。分开报告代理功能、Mac 到 VPS 的 IPv6 证据以及意外 IPv4 回退。我会在学校上网明细按设备的校园网 IP 和测试时段核对入流量与消费额，没有有效对照就标待验证。保持现有配置，不公开地址、订阅和原始抓包。

**需要手动完成的操作**

1. **确认测试请求。** 在 Mac 记下时间，打开一个小网页，从 [Step 7 的实时连接](#flclash-live-connections)确认域名和链路末尾的节点。延迟卡片用于看节点检测结果，实际请求看连接记录。
2. **核对 Mac 到 VPS 的地址族。** 同意在自己的 VPS 上做短时抓包后，等 Agent 开始按节点端口观察，再在 Mac 发一笔请求。让 Agent 用测试时间、端口和客户端来源归属核对观察结果，只保留脱敏摘要。
3. **在学校的上网明细核对是否记账。** 打开 [东北大学上网明细](https://ipgw.neu.edu.cn:8800/log/detail)，用自己的校园网账户登录。若登录后回到首页，在左侧选择 **日志 → 上网明细**。
   - 测试时记下起止时间和本机连接校园网时分到的 IP。用页面上的 **上线时间** 和 **下线时间** 筛选，再在 **IP地址** 列找与这台设备及测试时段对应的会话。
   - 等学校统计更新后，核对该会话的 **入流量** 与 **消费额**。消费额显示 `0.00` 时也要看入流量，少量流量可能同时对应 `0.00`。同一会话里的 IPv4 直连或后台流量仍可能出现在明细里。若几种流量混在一起，单独做一轮小流量对照再判断。

![图 17 东北大学上网明细，显示时间筛选、IP地址、入流量和消费额列](images/08-1-neu-internet-usage-details.png)

图 17 · 东北大学自助服务平台的「上网明细」。界面示意图基于实拍截图脱敏制作，用来说明查询入口和字段位置。

做计费对照时，记录终值后再跨设备传输截图或文件。

**关键命令及说明**（VPS，受权时的代表性检查）

```bash
sudo timeout 20 tcpdump -ni any -c 20 'udp dst port 30001'
```

该示例将观察限制在普通用户的一个端口和短时间，现场用自己的端口。对照客户端操作时间和源地址归属，分辨 `IP6` 和 `IP`；如有其他活动连接，缩小范围再判断。不要保存或发布原始抓包。只有已经装好且有权限的情况下才用 `tcpdump`。

| 要确认什么 | 怎样判断 | 本次结果 |
| --- | --- | --- |
| 代理可用 | 实际请求成功，连接记录和出口符合所选节点 | Mac 已验证 |
| Mac 到 VPS 用 IPv6 | 节点实际命中与 VPS UDP 端口的地址族证据相符 | Hysteria2 UDP `30001` 历史短时抓到 20 个预期的 IPv6 入站包。该次样本范围内均为 IPv6，其他端口、协议或时段需分别测 |
| 校园账户计费 | 等明细更新后，按测试设备的校园网 IP 和会话时间核对入流量与消费额 | **已成功免流（本次长时间测试）**。我核对了校园网上网明细，没有看到这部分 IPv6 测试流量计入学校账户 |

学校的校园网使用说明把访问 IPv6 资源列为不计流量。出口查询网站显示的是网站看到的地址，即使显示 IPv4，客户端到 VPS 的代理链路仍可能是 IPv6。学校 IPv6 查询页若一直刷新，先排查校内分流，再用独立方法核对链路。 [学校校园网使用说明](https://xwb.neu.edu.cn/_s242/10010/mainm.psp) · [FAQ](FAQ.md#q03)

**成功标志**

确认代理能用、客户端到 VPS 的实际链路走 IPv6，并能在学校上网明细里找到测试设备的会话、核对这次流量是否记账。换设备、换网络或改配置后，按对应的设备和时段重新核对。

<a name="step-9"></a>

## Step 9：手机和平板配置

**本步目标**

手机上的 `127.0.0.1` 指手机自己，Mac 的 SSH 隧道只在 Mac 上。给移动设备做独立本地配置，可以沿用现有节点，修改服务器端节点后需要重新导出和导入。

**推荐 Agent 提示词** · [完整 P10](PROMPTS.md#p10-手机和平板本地导入)

> 我电脑订阅用 SSH 回环隧道。请在我自己设备上，根据当前客户端版本，把已有节点制作成私有的独立文件。Android FlClash 用内嵌节点和规则的 YAML，iPhone/iPad 官方 sing-box 用本地 JSON，保留 SNI 和证书验证。用兼容核心校验，不公开配置或二维码，不改 VPS 或对外开放订阅。请指导我手动传输、导入、选节点及测试，并分别报告文件校验与真机连接。Android IPv6 全超时先看 App IPv6 覆写；iOS 根据设备和版本指路，未实测结果标出来。

**需要手动完成的操作**

### 可选工具 · 微信输入法

如果经常在 Mac 和手机或平板之间切换，可以在两端安装微信输入法，打开各自的跨设备设置，按提示关联自己的设备。

- **跨设备复制粘贴。** 在 Mac 复制公开测试网址，到手机或平板的浏览器粘贴打开。手机上的脱敏报错文字也可以粘贴回 Mac，方便交给 ChatGPT 或 Agent 排查。
- **隔空传送。** 打开微信输入法的「隔空传送」，选中文件和已关联的接收设备。适合把手机上的脱敏截图或测试记录快速传回 Mac。 [微信输入法版本记录](https://apps.apple.com/cn/app/%E5%BE%AE%E4%BF%A1%E8%BE%93%E5%85%A5%E6%B3%95/id1618175312?platform=ipad)

在 Mac 上也可以打开访达（Finder），右键点击要发送的文件，选择菜单靠下的「隔空传送」。下面的 Android 步骤从这个入口继续。

![图 18 Mac 访达的文件右键菜单，蓝色高亮的是微信输入法的隔空传送入口](images/09-3-wetype-finder-send.png)

图 18 · 在访达里右键点击文件，选蓝色高亮的「隔空传送」。示例文件名已遮盖。

<a name="android-flclash-ipv6"></a>

### Android · FlClash 导入 YAML 并开启 IPv6

1. **在 Mac 导出独立配置。** 请 Agent 把节点和必要规则内嵌到一个 `.yaml` 文件，保留证书校验，用兼容的 Mihomo 核心检查，并告诉你保存位置。请它确认文件不再依赖 Mac 上的 `127.0.0.1:8443` 订阅或节点列表。
2. **把 YAML 保存到手机。** YAML 内含节点凭据。微信输入法会优先尝试设备直连，直连不可用时可能经服务器协助传输。如果接受这种方式，在 Mac 访达右键点击 YAML，按图 18 选「隔空传送」，再选已关联的 Android 手机。收到后，把文件保存到手机的「下载」或其他能找到的目录。希望全程本地传输时，可以用 USB 和支持 Android 文件传输的工具，将文件复制到同一目录。 [微信输入法隐私政策](https://wxkeyboardcms-1258476243.file.myqcloud.com/page/article/index/4.html)

3. **在 FlClash 导入并选中。** 打开底部「配置」，点「添加配置 → 通过文件导入」。在系统文件选择器里打开刚才保存的目录，选中收到的 `.yaml` 文件。找不到时，先到手机的文件管理器确认保存位置和后缀，再回 FlClash 选择。导入后回到「配置」页，点新卡片，确认它已高亮。 [FlClash 中文界面文本](https://github.com/concord-net/FlClash/blob/main/arb/intl_zh.arb)
4. **在 FlClash 开启 IPv6。** 在底部点「工具」，进入「基础配置」，打开 **IPv6** 开关，确认滑块在右侧。即使导入的 YAML 已写有 `ipv6: true`，也要确认这个开关已打开。本次使用的版本里，FlClash 的基础配置会覆盖 YAML 中的 IPv6 设置。

   <img src="images/09-4-flclash-android-tools.png" alt="图 19 Android FlClash 工具页，黄色框标出工具标签和基础配置入口" width="280">
   <img src="images/09-5-flclash-android-ipv6.png" alt="图 20 Android FlClash 基础配置页，黄色框标出已开启的 IPv6 开关" width="280">

   图 19 · 从「工具」进入「基础配置」。图 20 · 打开 IPv6 开关。

5. **启动并测试节点。** 在「仪表盘」启动 FlClash，首次启动时按系统提示允许 VPN 连接。进入「代理 → 节点选择」，点右下角的延迟测试按钮。如果 YAML 已成功导入，但 IPv6 节点全部超时，先检查上一步的 IPv6 开关，开启后再测。本次开启后，原先超时的 IPv6 节点恢复，8 个节点均测得延迟。
6. **验证一次网页访问。** 在实际生效的策略组选定要测试的节点，打开一个会按规则走代理的网页，再核对连接记录里的实际节点。

![图 21 Android FlClash 节点选择页，圈出选中的 IPv6 Hysteria2 和绿色延迟读数](images/09-1-flclash-android-delay.png)

图 21 · ① 选中的 IPv6 Hysteria2，② 该节点的延迟读数

### iPhone 和 iPad · 官方 sing-box 导入 JSON

1. **准备本地文件。** 按官方 Apple 客户端页面确认设备的安装条件。本次 iPad 使用的是 **sing-box MT**。让 Agent 校验独立 `.json` 与客户端核心兼容，并保留 SNI 和证书验证。本次用了公钥指纹。用微信输入法或隔空投送等方式把 JSON 传入「文件」App，准备切换前先停用设备上的其他代理 VPN。 [官方 Apple 客户端](https://sing-box.sagernet.org/clients/apple/) · [官方 TLS 配置](https://sing-box.sagernet.org/configuration/shared/tls/)
2. **在仪表页导入。** 点「配置」旁的 `＋`，选「从文件导入」，选刚收到的 JSON，再点「创建」。回到仪表页，确认下拉框选中刚导入的配置，卡片显示「本地」。
3. **启动和测试。** 点右下角三角按钮，按系统提示允许 VPN 配置。应用启动后，在「组」里选测试节点。本次测试配置只代理 Google 相关域名。iPad 用 IPv4 Hysteria2 打开了指定网页，切换到 IPv6 节点后也打开了该网页。

![图 22 iPad sing-box MT 仪表页，标出添加配置按钮、本地标记和启动按钮](images/09-2-sing-box-ipad-profile.png)

图 22 · ① 添加配置，② 确认已选择本地配置，③ 启动

**关键命令及说明**（本机，已具备兼容核心时）

```bash
sing-box check -c ./YOUR_IOS_CONFIG.json
```

检查 iOS JSON 能否被相应版本的核心读取。Android YAML 由兼容的 FlClash/Mihomo 核心检查。配置通过后仍需要真机验证。

**成功标志**

Android 已验证独立 YAML 导入与节点检测恢复。实际网页请求和链路地址族需在相应设备上再验证。iPad 已验证 sing-box JSON 导入和指定测试网页访问。iPhone 可参考相同的本地导入流程，**iPhone 真机待验证**。

**遇到问题怎么办**

Shadowrocket 本次已导入节点，试过 IPv4/IPv6 Hysteria2 和 IPv4 TUIC，实际访问未成功。证书与指纹兼容是当时的排查方向，具体失败原因待验证。保持证书验证开启。 [FAQ](FAQ.md#q08)

<a name="maintenance"></a>

## 日常维护

- **剩余流量和费用**。CloudCone 后台查已用、剩余、重置日和续费。`sb-user list` 查看用户统计。面板和服务端统计口径可能不同，预算按账单和面板判断，确认超用政策、自动续费与付费附加项。 [CloudCone VPS 计费](https://help.cloudcone.com/en-us/article/how-billing-works-for-promotional-plans-and-virtual-private-servers-19bj5lr/)
- **服务安全**。VPS 用 `systemctl is-active sing-box sb-user-web sb-user-collect.timer`、`systemctl --failed`、`ss -lntup` 和 `ufw status verbose` 检查服务及监听，评估安全更新和可恢复备份。任何实际更新先检查变更影响和恢复方式。
- **订阅刷新**。先恢复本机 SSH 隧道，再更新 Mac FlClash。移动端独立文件只在需要变更时重新导出并导入。避免上传任何凭据文件。

**推荐 Agent 提示词** · [完整 P12](PROMPTS.md#p12-日常维护)

> 请只读巡检我自己的 VPS 和本机客户端。核对版本、服务、定时器、UFW、监听、双栈 SSH、隧道、订阅和 provider，概括用户流量、待评估更新、磁盘与备份。告诉我在 CloudCone 面板哪里核对剩余流量、重置日、续费和附加费用。发现异常给出最小修复和验收方法，由我批准后再做。不要打印真实地址、凭据或完整日志。

[回到目录](#目录)
