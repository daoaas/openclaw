# clawc V1 需求分析报告

> 基于需求文档：`clawc-files/clawc_商业计划书_重写版_最终.docx`、`clawc-files/clawc_V1_开发方案总文档_服务化增强修订版.docx`  
> 基于当前仓库状态：OpenClaw `2026.4.10`，分析时间 `2026-04-11`

## 1. 先说结论

一句话结论：

**OpenClaw 已经非常适合做 `clawc` 的底座，但它现在还是“通用 Agent 操作系统”，不是“现成的投研服务系统”。**

这意味着：

- `clawc` 想要的多 Agent、定时调度、多渠道触达、技能、插件、任务跟踪、记忆、控制台，这些底座能力，OpenClaw 已经有了。
- 但 `clawc` 真正最核心的业务能力，例如：
  - 研究对象档案
  - 服务规则层
  - WatchTask / ServiceTask
  - 面向用户的 Today Briefing / What We're Watching / Alerts & Follow-up
  - 研究审核流与服务化分发逻辑

  这些在当前项目里还**不是现成业务模块**，需要新增一层 `clawc` 自己的领域系统。

所以更准确的判断是：

- **OpenClaw 适合承载 `clawc`**
- **但 `clawc` 不能只靠配置就完成**
- **应该采用“OpenClaw 通用底座 + clawc 业务层插件/模块”的方式建设**

---

## 2. 需求文档到底要求系统成为什么

从两份需求文档里，`clawc` 的目标并不是“做一个金融聊天机器人”，也不是“做一个资讯网站”，而是：

**做一个持续替高价值决策者盯市场、在关键时刻主动交付研究判断的智能投研团队。**

对系统的核心要求，可以归纳为 8 组：

1. **多用户角色服务**
   - CEO / 企业主
   - 高净值客户 / 家办
   - 专业投资者

2. **主动式服务，而不是被动问答**
   - 晨间 briefing
   - 盘中异常打断
   - 晚间复盘
   - 持续跟踪

3. **服务规则层**
   - P0 / P1 / P2 / P3 优先级
   - 打扰阈值
   - 静默合并
   - 跟踪退出条件

4. **研究对象与研究资产**
   - ResearchObject
   - ResearchProfile
   - Event
   - InsightUpdate

5. **服务对象与任务对象**
   - UserProfile
   - WatchTask
   - ServiceTask
   - DeliveryTask
   - ReviewTask

6. **Agent + SOP 驱动**
   - 平台级 Agent
   - 资产级 Agent
   - 专属 Agent + 共享 Agent 并存
   - 生产型 SOP + 服务型 SOP

7. **多渠道分发**
   - 网站 / 前台
   - 邮件
   - Telegram
   - 企业微信 / 微信 / Lark

8. **最小产品触点**
   - Today Briefing
   - What We’re Watching
   - Alerts & Follow-up
   - Service Settings

换句话说，需求文档想要的不是一个“工具集合”，而是一个**有节奏、有优先级、有跟踪逻辑、有服务感的投研服务系统**。

---

## 3. 当前 OpenClaw 项目本质上是什么

当前 OpenClaw 的本质，更接近：

- 一个 **多 Agent 运行时**
- 一个 **多渠道消息网关**
- 一个 **自动化调度平台**
- 一个 **技能 / 插件平台**
- 一个 **带记忆与控制 UI 的 Agent 操作系统**

和 `clawc` 的关系可以这样理解：

```mermaid
flowchart TD
    A["OpenClaw 通用底座"] --> A1["Agent 运行时"]
    A --> A2["多渠道网关"]
    A --> A3["Cron / Heartbeat / Webhook"]
    A --> A4["技能系统"]
    A --> A5["插件系统"]
    A --> A6["任务与运行日志"]
    A --> A7["记忆系统"]
    A --> A8["控制 UI"]

    B["clawc 业务层"] --> B1["研究对象档案"]
    B --> B2["服务规则层"]
    B --> B3["WatchTask / ServiceTask"]
    B --> B4["Review / Delivery 业务流"]
    B --> B5["用户触点页面"]
    B --> B6["投研专用 Agent 模板"]

    A --> B
    B --> C["最终投研服务产品"]
```

这也是为什么我不建议把 `clawc` 的业务逻辑直接散落改进到 OpenClaw core 里。

更好的方向是：

- **尽量复用 OpenClaw 现有底座**
- **把 clawc 的业务域能力做成独立插件或独立模块**
- **只有在插件能力不够时，才补 OpenClaw 的通用扩展接口**

这和当前仓库本身的架构边界也是一致的：`docs/plugins/architecture.md`、`docs/plugins/building-plugins.md` 明确强调，业务特化能力优先走插件边界，而不是往 core 里塞硬编码。

---

## 4. 我这次重点分析了哪些代码区域

为了把需求和代码真正对上，我重点分析了下面这些模块：

| 模块             | 主要位置                                                                                                                              | 作用                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Agent 运行与会话 | `src/agents`、`docs/concepts/agent-loop.md`                                                                                           | Agent 执行主循环、会话、工具调用      |
| 多 Agent 路由    | `src/routing/resolve-route.ts`、`docs/channels/channel-routing.md`                                                                    | 决定消息进入哪个 agent、哪个 session  |
| 定时调度         | `src/cron/service.ts`、`src/cron/types.ts`、`docs/automation/cron-jobs.md`                                                            | 晨报、晚报、提醒、独立任务            |
| 心跳机制         | `src/config/zod-schema.agent-runtime.ts`、`docs/gateway/heartbeat.md`                                                                 | 周期性检查、主会话唤醒                |
| 任务与流程账本   | `src/tasks/task-registry.ts`、`src/tasks/task-registry.types.ts`、`src/tasks/task-flow-registry.types.ts`、`docs/automation/tasks.md` | 跟踪后台任务和流程状态                |
| 插件系统         | `src/plugins`、`docs/plugins/architecture.md`、`docs/plugins/building-plugins.md`                                                     | 扩展渠道、工具、HTTP 路由、命令       |
| 技能系统         | `skills/`、`docs/tools/skills.md`、`docs/tools/clawhub.md`                                                                            | 给 agent 注入特定工作能力             |
| 记忆系统         | `extensions/memory-core/index.ts`、`docs/concepts/memory.md`、`docs/reference/memory-config.md`                                       | 长期记忆、检索、知识沉淀              |
| 控制 UI          | `ui/src/ui/navigation.ts`、`ui/src/ui/app.ts`、`src/gateway/control-ui-routing.ts`                                                    | 当前后台与控制台界面                  |
| 渠道能力         | `docs/channels/index.md`、`extensions/telegram`、`extensions/feishu` 等                                                               | Telegram / Lark / Slack / WhatsApp 等 |

---

## 5. 总体判断表：需求如何被满足

下面这张表最重要。它直接回答：每一类需求，当前项目处于什么状态。

### 5.1 总览表

| 需求能力                                 | 当前状态   | 结论                                                                |
| ---------------------------------------- | ---------- | ------------------------------------------------------------------- |
| 多 Agent 隔离与路由                      | 已具备     | 可以直接作为 `clawc` 的多角色 / 多对象 agent 底座                   |
| 定时晨报、晚报、异常提醒                 | 已具备底座 | `cron + heartbeat` 已经够用，但内容逻辑要业务化                     |
| Telegram / Feishu / Lark 触达            | 已具备     | 可以直接使用                                                        |
| 企业微信                                 | 需额外插件 | 当前仓库未内建，需要社区插件                                        |
| 微信私聊                                 | 需额外插件 | 当前是外部插件形式                                                  |
| 邮件正式投递                             | 部分具备   | 有技能与第三方插件路线，但仓库里没有明确内建“邮件服务通道”主链      |
| 技能与插件扩展                           | 已具备     | 很适合补 `clawc` 业务能力                                           |
| 长期记忆与知识沉淀                       | 已具备底座 | 可用于研究记忆，但不等于结构化 ResearchProfile                      |
| 研究对象档案                             | 缺失       | 需要新增业务模型                                                    |
| 服务规则层                               | 缺失       | 需要新增业务规则引擎                                                |
| WatchTask / ServiceTask                  | 缺失       | 需要新增领域对象与状态机                                            |
| ReviewTask（投研审核）                   | 部分具备   | 有审批 / 任务机制，但没有投研内容审核业务流                         |
| DeliveryTask（服务化分发）               | 部分具备   | 有任务和消息发送，但没有 send_reason / suppression_group 等业务字段 |
| Today Briefing / What We're Watching     | 缺失       | 当前 UI 是控制台，不是用户服务前台                                  |
| 后台运营页面（研究对象、审核、运行日志） | 部分具备   | 运行日志、cron、agent 管理已有基础，但不是 `clawc` 业务后台         |

### 5.2 用一句更直白的话总结

**底盘已经有了，方向盘和车门也有了，但“投研服务业务本身”还没有装上去。**

---

## 6. 哪些需求已经是当前项目内建能力

这一部分是 `clawc` 可以直接站在上面的现成能力。

### 6.1 多 Agent 与多会话隔离

当前项目已经具备：

- 多 agent 配置
- 每个 agent 独立 workspace
- 不同渠道 / 账号 / 群 / 线程路由到不同 agent
- 每个 agent 独立 session key 与上下文

关键位置：

- `src/routing/resolve-route.ts`
- `docs/channels/channel-routing.md`
- `src/config/zod-schema.agent-defaults.ts`

这意味着 `clawc` 很容易先搭出：

- `ceo-briefing`
- `macro-watch`
- `equity-research`
- `crypto-watch`
- `ops-review`
- `delivery-agent`

这样的 agent 分工体系。

### 6.2 定时调度、唤醒与自动运行

当前项目已经内建：

- `cron` 调度
- `heartbeat` 周期唤醒
- main session / isolated session / custom session
- 定时任务运行记录
- 结果投递或延迟到下次 heartbeat

关键位置：

- `src/cron/service.ts`
- `src/cron/types.ts`
- `docs/automation/cron-jobs.md`
- `docs/gateway/heartbeat.md`

这非常适合直接承接：

- 晨间 briefing
- 晚间 digest
- 盘中轮询
- 异常事件后续跟进
- 每日 / 每周复盘

### 6.3 多渠道消息触达

当前已经可以直接支撑：

- Telegram
- Feishu / Lark
- Slack
- Discord
- WhatsApp
- 其他大量消息渠道

关键位置：

- `docs/channels/index.md`
- `README.md`
- `extensions/telegram`
- `extensions/feishu`

这对 `clawc` 很关键，因为需求文档明确说：

- 网站是内容中枢
- 邮件是正式服务通道
- Telegram / 企业微信 / Lark / 微信是贴身触达通道

其中 Telegram、Feishu/Lark 这部分，OpenClaw 已经能直接承接。

### 6.4 技能系统与插件系统

当前项目已经有非常成熟的：

- Skills 机制
- ClawHub 安装与升级机制
- 插件注册与发现机制
- 插件自定义工具 / HTTP 路由 / 命令 / 渠道能力

关键位置：

- `docs/tools/skills.md`
- `docs/tools/clawhub.md`
- `docs/plugins/building-plugins.md`
- `docs/plugins/architecture.md`
- `src/plugins`
- `skills/`

这意味着 `clawc` 不必把所有事情都做进 core：

- 可以用 skill 快速补工作能力
- 可以用 plugin 补长期业务能力

### 6.5 记忆系统

当前项目已经具备：

- `MEMORY.md`
- `memory/YYYY-MM-DD.md`
- `memory_search`
- `memory_get`
- 可选的 `memory-wiki`
- 语义搜索和长期记忆沉淀

关键位置：

- `extensions/memory-core/index.ts`
- `docs/concepts/memory.md`
- `docs/reference/memory-config.md`

这对 `clawc` 很有价值，因为它天然适合保存：

- 用户偏好
- 跟踪历史
- 历史判断
- 研究过程中形成的上下文

但要注意：

**它能做“记忆”，不等于已经做了“结构化研究档案”。**

### 6.6 后台控制和运行观测

当前项目已经有：

- overview
- channels
- instances
- sessions
- cron
- skills
- agents
- logs

这些控制台能力。

关键位置：

- `ui/src/ui/navigation.ts`
- `ui/src/ui/app.ts`

这意味着：

- `clawc` 不必从零做一个“系统管理后台”
- 但如果要做“投研业务后台”，仍然要新增业务页面

---

## 7. 哪些需求可以主要靠配置和 Agent 设置实现

这一类不是“已经有完整成品”，但**基本不需要写很多新代码**。

### 7.1 多角色服务编排

可以靠这些配置完成：

- `agents.list`
- `bindings`
- `agents.defaults.skills`
- `agents.list[].skills`
- `agents.defaults.model`
- `agents.list[].heartbeat`

可行做法：

| 目标         | 建议做法                                          |
| ------------ | ------------------------------------------------- |
| CEO 晨报     | 单独 agent，轻量技能集，固定早晨 cron             |
| 盘中异常监控 | 单独 watch agent，短 prompt，Telegram / Lark 直达 |
| 深度研究     | isolated cron + 专属 workspace + 更强模型         |
| 人工审核     | 单独 `ops-review` agent 或人工 review 阶段        |

### 7.2 晨报 / 晚报 / 轻提醒

可以直接用：

- `cron`
- `heartbeat`
- `isolated` session
- `announce` 投递

已存在的调度能力足以支撑：

- 每天 07:00 晨报
- 每天 20:00 晚报
- 盘中每 30 分钟轮询
- 高风险时立即触发

### 7.3 渠道分发策略

可通过现有渠道配置与路由完成：

- Telegram 给高优先级提醒
- Feishu / Lark 给团队协作触达
- WebChat / 控制台给内部运营

### 7.4 研究记忆与用户记忆

可先用：

- `MEMORY.md`
- `memory/`
- `memory-wiki`
- `agents.defaults.memorySearch`

来承接早期记忆层。

也就是说，V1 前期完全可以先不写复杂知识图谱，只先把：

- 用户关注点
- 研究对象跟踪历史
- 过去重要判断
- 待验证假设

沉到 memory 层里。

---

## 8. 哪些需求建议使用仓库自带技能，而不是额外从 ClawHub 安装

这点很重要。

从工程稳健性来看，`clawc` 的核心路径**不应该过度依赖陌生第三方 skill**。  
优先建议使用当前仓库里已经有的、自带的、可控的技能。

### 8.1 推荐优先使用的内建技能

| 技能                 | 用途                             | 适合对应需求                        |
| -------------------- | -------------------------------- | ----------------------------------- |
| `skills/blogwatcher` | 监控博客 / RSS / Atom            | 跟踪公司博客、官方公告、研究源      |
| `skills/gog`         | Gmail / Calendar / Docs / Sheets | 邮件收发、日报草稿、Google 文档归档 |
| `skills/himalaya`    | IMAP / SMTP 邮件                 | 邮件收发的通用方案                  |
| `skills/summarize`   | URL / PDF / 视频摘要             | 事件摘要、研报提炼、链接速读        |
| `skills/nano-pdf`    | PDF 处理                         | 研报 / 文件解析                     |
| `skills/taskflow`    | 流程执行                         | 把研究步骤做成标准流程              |
| `skills/clawhub`     | 搜索 / 安装 ClawHub 技能         | 继续补充外部能力时使用              |

结论：

**只要目标是先把 `clawc V1` 跑起来，很多功能不需要先去找第三方技能，先用仓库自带技能就够了。**

---

## 9. 哪些需求可以考虑使用 ClawHub 额外技能

这里要分清楚：

- **核心业务能力**：不建议重度依赖第三方 skill
- **补充型能力 / 过渡期能力**：可以用 ClawHub 技能加速

下面这些是我检索到的、和需求有关系的 ClawHub 技能路线。  
但请注意：**技能质量参差不齐，生产使用前必须人工审查。**

### 9.1 适合“补能力”而不是“压主链”的 ClawHub 技能

| 技能                                                                               | 适合用途                             | 适用建议                             |
| ---------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------ |
| [`find-skills-for-clawhub`](https://clawhub.ai/skills/find-skills-for-clawhub)     | 继续发现可用技能                     | 适合做技能发现，不直接承担业务主链   |
| [`lel-mail`](https://clawhub.ai/skills/lel-mail)                                   | 邮件读写                             | 仅适合作为过渡方案，需重点审查安全性 |
| [`openclaw-msgraph`](https://clawhub.ai/skills/openclaw-msgraph)                   | Outlook / Microsoft Graph 邮件与日历 | 如果客户体系偏微软生态，可考虑       |
| [`webhook-robot`](https://clawhub.ai/skills/webhook-robot)                         | 通过 webhook 发送消息到企业微信等    | 适合做轻量提醒，不适合作为完整主渠道 |
| [`openclaw-feishu-workspace`](https://clawhub.ai/skills/openclaw-feishu-workspace) | Feishu Docs / Wiki / Bitable 协作    | 适合做团队内部协作与文档沉淀         |

### 9.2 对 `clawc` 的实际建议

更务实的建议是：

- **邮件主链**：优先 `gog` / `himalaya` 或邮件插件，不要把正式邮件主链完全压在第三方 skill 上
- **企业微信轻提醒**：可以先用 `webhook-robot`
- **团队协作文档**：可以用 `openclaw-feishu-workspace`
- **技能发现**：用 `find-skills-for-clawhub`

也就是说，ClawHub skill 更适合：

- 快速补位
- 非核心路径
- 原型期加速

而不是直接承担 `clawc` 的核心服务闭环。

---

## 10. 哪些需求需要额外 ClawHub 插件

这一部分比 skill 更重要，因为很多渠道型能力更适合走 plugin。

### 10.1 企业微信 / 微信 / 邮件

| 需求     | 当前状态                   | 建议插件                                                           |
| -------- | -------------------------- | ------------------------------------------------------------------ |
| 企业微信 | 仓库未内建                 | `@wecom/wecom-openclaw-plugin`                                     |
| 微信私聊 | 外部插件形态               | `@tencent-weixin/openclaw-weixin`                                  |
| 邮件通道 | 当前仓库里没有明确内建主链 | `clawhub:email` 或 `clawhub:bee-push-email-plugin`，或自建邮件插件 |

具体依据：

- 企业微信社区插件：`docs/plugins/community.md`
- 微信插件说明：`README.md`、`docs/channels/index.md`
- ClawHub 当前可见邮件插件：
  - `https://clawhub.ai/plugins/email`
  - `https://clawhub.ai/plugins/bee-push-email-plugin`

### 10.2 这里的判断很关键

对于 `clawc` 来说：

- **Telegram / Feishu / Lark**：直接用现有内建渠道
- **企业微信 / 微信**：插件补齐
- **邮件**：如果只是早期 MVP，可先 skill 方案；如果要走正式服务主链，建议插件化

原因很简单：

- skill 更像“让 agent 会用一个工具”
- plugin 更像“让系统拥有一个正式能力面”

对于“正式服务通道”，plugin 更像长期正确方向。

---

## 11. 哪些需求在当前项目里明显缺失，必须新增开发

这部分就是 `clawc` 真正的业务层。

### 11.1 ResearchObject / ResearchProfile

需求文档要求：

- 研究对象主表
- 研究档案与研究记忆
- 对象级持续跟踪

当前项目现状：

- 有通用 memory
- 有 agent workspace
- 有 session
- **但没有“研究对象”这个业务实体**

因此必须新增。

### 11.2 Service Policy / 服务规则层

需求文档要求：

- P0 / P1 / P2 / P3
- interruption_threshold
- cadence_rule
- suppression_rule
- channel_rule

当前项目现状：

- 有 cron
- 有 heartbeat
- 有任务
- 有渠道
- **但没有“服务规则层”这个业务判断引擎**

因此必须新增。

### 11.3 WatchTask / ServiceTask

需求文档要求：

- WatchTask 表示系统持续盯什么
- ServiceTask 表示系统此刻要为哪个用户执行哪类服务动作

当前项目现状：

- 有 `TaskRecord`
- 有 `TaskFlowRecord`
- 有 cron 任务
- **但没有 WatchTask / ServiceTask 这种业务语义对象**

而且现有字段明显不够：

- `src/tasks/task-registry.types.ts` 没有 `service_priority`
- 没有 `send_reason`
- 没有 `suppression_group`
- 没有 `interruption_level`
- 没有 `watch_target`
- 没有 `exit_condition`

所以这部分不能只靠“复用 TaskRecord”解决。

### 11.4 ReviewTask（投研审核）

当前项目有很多“审批 / approval”机制，但这些更偏：

- 命令审批
- 插件审批
- 执行审批

而 `clawc` 需要的是：

- 研究更新审核
- 高风险提醒审核
- 观点变化审核
- 外发前人工点审

这是**业务审核流**，不是同一种东西。

所以：

- 现有 approval 机制可借鉴
- 但 `ReviewTask` 仍需要独立业务开发

### 11.5 DeliveryTask（服务化分发）

当前项目有消息发送、cron announce、任务投递。

但需求文档要求的 `DeliveryTask` 还需要：

- 为什么发：`send_reason`
- 发到什么程度：`service_priority`
- 是否继续跟踪：`requires_follow_up`
- 是否需要降噪合并：`suppression_group`
- 是否属于打断：`interruption_level`

这些都是当前系统里不存在的业务字段。

### 11.6 用户侧最小产品触点

当前控制 UI 的定位是：

- chat
- overview
- channels
- sessions
- cron
- skills
- agents
- logs

这说明它是**控制台**，不是 `clawc` 的用户服务前台。

需求文档里要求的：

- Today Briefing
- What We’re Watching
- Alerts & Follow-up
- Service Settings

当前都没有。

因此这一层需要新增开发。

---

## 12. 最推荐的实现方式：用“clawc 业务插件层”承接，而不是硬改 core

这是本报告最关键的架构建议。

### 12.1 推荐架构

```mermaid
flowchart LR
    A["OpenClaw Core"] --> B["调度/路由/消息/记忆/任务底座"]
    B --> C["clawc-service 插件"]
    C --> C1["ResearchObject / ResearchProfile"]
    C --> C2["ServicePolicy"]
    C --> C3["WatchTask / ServiceTask / ReviewTask / DeliveryTask"]
    C --> C4["研究 / 审核 / 分发 API"]
    C --> C5["用户触点页面或插件路由"]
    C --> D["Telegram / Feishu / Email / WeCom 分发"]
```

### 12.2 为什么推荐这样做

原因有 5 个：

1. **符合 OpenClaw 当前架构边界**
2. **避免把投研业务污染到通用 core**
3. **以后更容易单独演进 `clawc`**
4. **更容易接第三方渠道与技能**
5. **更容易在未来把 `clawc` 拆成独立产品**

---

## 13. 具体应该改哪些代码位置，新增哪些模块

这一部分直接对应后续开发。

## 13.1 第一优先：新增 `clawc-service` 业务插件

建议新增一个插件目录，例如：

```text
extensions/clawc-service/
  package.json
  openclaw.plugin.json
  index.ts
  src/domain/
  src/store/
  src/policy/
  src/tools/
  src/http/
  src/jobs/
  src/views/
```

建议职责如下：

| 目录          | 职责                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| `src/domain/` | 定义 `ResearchObject`、`ResearchProfile`、`ServicePolicy`、`WatchTask`、`ServiceTask`、`ReviewTask`、`DeliveryTask` |
| `src/store/`  | SQLite / JSON 存储与查询                                                                                            |
| `src/policy/` | P0-P3、打扰控制、节奏规则、合并规则                                                                                 |
| `src/tools/`  | 给 agent 用的业务工具，例如“创建研究对象”“生成 briefing”“升级告警”                                                  |
| `src/http/`   | 提供业务 API 或插件页面路由                                                                                         |
| `src/jobs/`   | 和 `cron` / `heartbeat` 对接的任务编排                                                                              |
| `src/views/`  | 若走插件自带页面，可放前端资源或页面模板                                                                            |

### 13.2 第二优先：研究对象与档案模块

建议在 `extensions/clawc-service/src/domain/` 新增：

- `research-object.ts`
- `research-profile.ts`
- `event.ts`
- `insight-update.ts`
- `user-profile.ts`

建议最少字段包括：

- `ResearchObject`
  - id
  - name
  - type
  - tags
  - status
  - ownerAgentId
  - sharedAgentType

- `ResearchProfile`
  - objectId
  - thesis
  - riskPoints
  - watchItems
  - lastMajorView
  - sourceMap
  - memoryRefs

这一步完成后，系统才算真的有“研究对象”。

### 13.3 第三优先：服务规则层

建议新增：

- `extensions/clawc-service/src/policy/service-policy.ts`
- `extensions/clawc-service/src/policy/priority-engine.ts`
- `extensions/clawc-service/src/policy/suppression-engine.ts`
- `extensions/clawc-service/src/policy/cadence-engine.ts`

主要实现：

- P0 / P1 / P2 / P3 判断
- `interruption_threshold`
- `suppression_group`
- 节奏窗口判断
- 跟踪退出条件

这一步是从“会发消息”变成“像服务系统一样发消息”的关键。

### 13.4 第四优先：WatchTask / ServiceTask / DeliveryTask / ReviewTask

建议新增：

- `watch-task.ts`
- `service-task.ts`
- `delivery-task.ts`
- `review-task.ts`

为什么不直接改 `src/tasks/task-registry.types.ts`？

因为 `src/tasks/task-registry.types.ts` 当前是**通用任务账本**，适合记录：

- subagent
- acp
- cli
- cron

它不是 `clawc` 的业务表。

更好的做法是：

- `clawc` 自己维护业务任务表
- 必要时把执行过程镜像到 OpenClaw 的通用 task ledger

也就是说：

- **业务真相在 `clawc-service`**
- **执行观测在 `src/tasks`**

### 13.5 第五优先：服务主链编排

建议新增：

- `extensions/clawc-service/src/jobs/watch-runner.ts`
- `extensions/clawc-service/src/jobs/service-runner.ts`
- `extensions/clawc-service/src/jobs/digest-runner.ts`
- `extensions/clawc-service/src/jobs/review-runner.ts`

建议主流程如下：

```mermaid
sequenceDiagram
    participant Event as "事件源"
    participant Watch as "WatchTask"
    participant Policy as "ServicePolicy"
    participant Service as "ServiceTask"
    participant Review as "ReviewTask"
    participant Delivery as "DeliveryTask"
    participant User as "用户"

    Event->>Watch: 触发关注对象变化
    Watch->>Policy: 判断优先级/节奏/是否打断
    Policy->>Service: 生成服务动作
    Service->>Review: 高风险或高等级进入审核
    Review->>Delivery: 审核通过
    Delivery->>User: 发送晨报/提醒/跟进
    User-->>Service: 打开/忽略/回复
    Service->>Watch: 更新后续跟踪状态
```

### 13.6 第六优先：邮件正式通道

这里有三种路线：

#### 路线 A：先用 skill

适合 MVP：

- `skills/gog`
- `skills/himalaya`

优点：

- 快
- 不用先写插件

缺点：

- 更像 agent 调工具
- 不像系统级正式通道

#### 路线 B：上现成社区插件

候选：

- `clawhub:email`
- `clawhub:bee-push-email-plugin`

优点：

- 系统化程度更高

缺点：

- 第三方质量需要审查

#### 路线 C：自己做 `extensions/clawc-email`

最稳健，适合正式版。

建议目录：

```text
extensions/clawc-email/
  package.json
  openclaw.plugin.json
  index.ts
  src/send.ts
  src/templates.ts
  src/archive.ts
```

### 13.7 第七优先：用户侧和后台页面

这里有两条路线。

#### 路线 A：独立插件页面 / 独立前台

优先推荐。

因为当前控制 UI 是通用控制台，不适合直接塞很多 `clawc` 业务页面。

可利用：

- `api.registerHttpRoute(...)`
- `/plugins/...` 路由

关键依据：

- `docs/plugins/architecture.md`
- `src/gateway/control-ui-routing.ts`

#### 路线 B：直接扩展控制 UI

如果一定要把 `clawc` 页面并入现有控制 UI，需要动这些位置：

- `ui/src/ui/navigation.ts`
- `ui/src/ui/app.ts`
- `ui/src/ui/app-settings.ts`
- `ui/src/i18n/locales/en.ts`

然后再同步生成多语言 locale。

我不推荐把 `Today Briefing`、`Watch Center`、`Review Center` 强行做成 OpenClaw 默认 tab，除非这个仓库以后本来就要把 `clawc` 作为官方产品层。

---

## 14. 当前已有模块，哪些可以“借用”，哪些不能“硬套”

这是实施时最容易误判的地方。

### 14.1 可以直接借用的

| 现有模块                                   | `clawc` 可借用方式               |
| ------------------------------------------ | -------------------------------- |
| `src/routing`                              | 做多角色 / 多对象 agent 路由     |
| `src/cron`                                 | 做晨报、晚报、轮询、异常后续跟踪 |
| `src/tasks`                                | 做运行账本、后台执行追踪         |
| `extensions/memory-core`                   | 做用户记忆和研究记忆底座         |
| `skills/`                                  | 补收集、摘要、邮件、文档能力     |
| `extensions/telegram`、`extensions/feishu` | 作为主分发渠道                   |

### 14.2 不能直接硬套的

| 现有模块         | 为什么不能直接替代                           |
| ---------------- | -------------------------------------------- |
| `TaskRecord`     | 只是一种通用后台任务记录，不等于 ServiceTask |
| `TaskFlowRecord` | 只是一种流程跟踪，不等于投研审核流           |
| approval 机制    | 更偏执行审批，不等于研究内容审核             |
| `MEMORY.md`      | 是记忆文本，不等于结构化 ResearchProfile     |
| 控制 UI          | 是通用控制台，不等于用户服务前台             |

---

## 15. 推荐的 V1 落地路线

为了降低风险，我建议按 4 层推进。

### Phase 0：先用现有 OpenClaw 做出可运行原型

目标：

- 不写太多新代码
- 先验证服务节奏和渠道

做法：

- 配 `agents.list`
- 配 `bindings`
- 配 `heartbeat`
- 配 `cron`
- 用 Telegram / Feishu 先发
- 用 `gog` / `himalaya` 做邮件草稿或发送
- 用 `blogwatcher` / `summarize` 做采集与摘要

这一步可以先做“假业务层 MVP”。

### Phase 1：补 `clawc-service` 业务插件

目标：

- 让研究对象、服务规则、WatchTask、ServiceTask 落地

这一步完成后，系统才开始真的像 `clawc`。

### Phase 2：补审核与正式分发

目标：

- ReviewTask
- DeliveryTask
- 邮件正式通道
- 高风险升级

### Phase 3：补用户触点和运营后台

目标：

- Today Briefing
- What We’re Watching
- Alerts & Follow-up
- Review Center
- Research Objects 页面

---

## 16. 需求 fulfillment 角度的最终判断

如果按需求文档来判断，当前项目可以分成 5 类能力：

### 16.1 已内建

- 多 Agent
- 多渠道
- 路由
- cron
- heartbeat
- 插件
- skills
- 记忆
- 后台控制台
- 任务与运行记录

### 16.2 配置即可

- 角色分工
- 晨报 / 晚报
- 盘中轮询
- Telegram / Lark 触达
- 基础研究记忆
- 多对象 agent 分工

### 16.3 可用额外技能补齐

- 邮件收发过渡方案
- RSS / 博客源监控增强
- 文档沉淀与协作
- 外部技能发现

### 16.4 可用额外插件补齐

- 企业微信
- 微信私聊
- 邮件正式通道

### 16.5 必须开发

- ResearchObject
- ResearchProfile
- ServicePolicy
- WatchTask
- ServiceTask
- ReviewTask
- DeliveryTask 的服务化字段
- 用户触点页面
- 业务后台页面
- 投研专用 Agent 模板与 SOP 模板管理

---

## 17. 最终结论

如果目标是：

**“把当前 OpenClaw 项目直接当成 clawc 成品”**

那答案是：

**还不行。**

如果目标是：

**“把当前 OpenClaw 作为 clawc 的底座，在其上补一个投研服务业务层”**

那答案是：

**非常可行，而且路径很清晰。**

最推荐的技术策略是：

1. **用 OpenClaw 承接通用底座**
2. **新增 `clawc-service` 插件承接投研领域模型**
3. **渠道优先用 Telegram / Feishu，企业微信和邮件走插件补齐**
4. **先做可运行原型，再做正式业务层**
5. **尽量避免把 clawc 业务逻辑硬塞进 OpenClaw core**

这会让整个系统更稳，也更符合当前仓库自己的架构哲学。

---

## 18. 我给后续开发的直接建议

如果下一步要进入真正开发，我建议先从这 6 个任务开始：

1. 在 `extensions/` 下建立 `clawc-service` 插件骨架
2. 先落 `ResearchObject / ResearchProfile / UserProfile / WatchTask / ServiceTask`
3. 做 `ServicePolicy` 规则引擎最小版（P0-P3、节奏、打扰、跟踪）
4. 用 `cron + Telegram` 先跑通晨报 / 晚报 / 异常提醒
5. 邮件先用 `gog` 或 `himalaya` 跑 MVP，再决定是否上邮件插件
6. 用户侧页面优先独立做，不要一开始强绑到 OpenClaw 默认控制 UI

如果按这个顺序走，`clawc V1` 会比较顺。
