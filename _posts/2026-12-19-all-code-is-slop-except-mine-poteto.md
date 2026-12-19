---
layout: post
title: "别再迷信“软件工厂”了：从 @poteto 的演讲看 Agent 时代的代码底座与确定性工程"
subtitle: "精读 Lauren Tan 的推文与《All Code Is Slop (Except Mine)》演讲：单月 11,000 个 PR、0.5% 回滚率背后的倒金字塔法则"
date: 2026-12-19
author: "WdBlink"
catalog: true
tags:
  - AI Agent
  - 工程实践
  - 软件架构
  - 工作流
---

前阵子刚在博客里系统梳理过 Lauren Tan（`@poteto`）开源的 [pstack 套件](/2026/12/08/pstack-skills-guide/)，这几天刷到她发的一条热推，直接点名希望“软件工厂（Software Factory）”这个词早点死掉。

她的理由很尖锐：这个词已经被过度泛化，稀释成了一个什么都能往里装、却什么都说不清的空心词。与其天天空谈“建软件工厂”，不如把话讲具体——**到底用哪些扎实的工程手段，才能让 Coding Agent 稳定产出好代码？**

推文下面她附了一张很传神的宇航员梗图，一句话就把这个概念打回了原形：

![宇航员梗图：wait "software factory" is just good software engineering?](/img/in-post/2026-12-19-poteto-slop/01-software-factory-meme.jpg)

随推文一起贴出来的，还有她在 AI Engineer Code Summit 2026 上的一场 17 分钟演讲，标题起得相当带劲：**《All Code Is Slop (Except Mine)》**（所有代码都是糊弄出来的垃圾，除了我的）。

我把整场演讲连带幻灯片和逐字稿从头到尾看了一遍。看完之后最大的感受是：这场分享不仅把我之前拆解 `pstack` 时的零散拼图全接上了，也把我过去几个月在实践 Agent 工作流时反复琢磨的一些隐约直觉，用极硬核的一线生产数据给彻底讲透了。

---

## 一、核心矛盾不是“写得够不够快”，而是“你敢不敢在睡梦里让它合并 PR”

演讲一上来，Lauren 抛出了几组让人坐直身子的数据：

- 她个人在一个月内（10 月）往生产环境合入了 **3,127 个 PR**（从 3 月的 68 个一路爬升到 10 月的 3,127 个，很多 PR 甚至是她睡觉的时候跑完合入的）；
- 她所在的 SpaceXSI Grok Bot 团队，10 月单月合入了 **10,926 个 PR**，5 个月累计 23,370 次合入，10 月有 **227 位同事**提交了至少一个 PR（其中包含大量并不熟悉全部上下文的“顺手贡献者”），客户端保持在大约每天切一版稳定发布的节奏。

![Grok Bot 团队 10 月单月合入 10,926 个 PR](/img/in-post/2026-12-19-poteto-slop/02-grokbot-11k-prs.webp)

按常识想，这种合入速度加上这么多人并发往里塞 Agent 写的代码，仓库早该沦陷成一锅垃圾了。可实际指标却反着走：

- 随着 PR 数量暴涨，团队的 **PR 回滚率（revert rate）反而下降并稳定在 0.5% 左右**；
- 体验也没有被堆垮。对比 5 月上线初期，作为一款 Electron 桌面应用，Grok Bot 的冷启动耗时降了 **39%**（2,304 ms → 1,395 ms），长对话场景下的中位打字延迟降了 **65%**（8.4 ms → 2.9 ms），切换短对话快了 **44%**（88 ms → 49 ms）。她也挺坦诚，顺手把退步的指标也亮了出来——比如窗口缩放从 3.0 ms 涨到 6.9 ms，闲置内存从 488 MiB 涨到 545 MiB，启动 JS+CSS 体积涨了不少，并不报喜不报忧。

![Grok Bot 性能指标对比：冷启动 -39%、长对话打字延迟 -65%，也坦诚列出内存与缩放耗时增长](/img/in-post/2026-12-19-poteto-slop/03-velocity-without-compromise.webp)

她由此提出一个我很认同的判断：以前团队里极少数超高产的“写码机器”（比如传闻一个周末重写 Google Maps 的 Bret Taylor）是稀缺异类；但有了 Agent 之后，**每个人都能轻松成为写码机器**。软件工程师真正的核心工作，已经变成了：**如何在产出量暴增的同时，维持甚至抬高代码质量？**

解这个题的关键，不是去买什么号称一键自动化的“软件工厂”产品，而是**建立信任（Trust）**——不是盲目放权，而是把工程精力投进 Agent 所处的运行环境里，把大多数人卡死在里面的“低信任循环”，扭转成“高信任循环”：

- **低信任循环**：Agent 写出一堆 slop → 人类肉眼 review 挑错 → 打回返工 → 再挑错；
- **高信任循环**：Agent 在强约束环境下写出默认靠谱的代码 → Agent 自己跑验证发现问题 → 自己修完拿出证据。

---

## 二、Poteto 倒金字塔：把尽可能多的“判断”推向确定性

既然要把时间投进 Agent 的运行环境，时间到底该花在哪一层？

Lauren 在演讲里画了一张 **The Poteto Pyramid**——一张**倒置的金字塔**。越往上，面积越宽、投入比重应该越大、单次执行的成本越低、结果越确定；越往下，成本越高、越依赖模糊判断：

![The Poteto Pyramid：从代码库架构、静态分析到验证、自然语言规则与人工审查的倒金字塔](/img/in-post/2026-12-19-poteto-slop/04-poteto-pyramid.webp)

| 层级（自上而下） | 核心手段 | 特性与成本 |
| --- | --- | --- |
| **1. Codebase** | 良好的 API 设计、清晰架构、持续重构 | **确定性最高**，改一次，此后所有 Agent 永久受益 |
| **2. Static Analysis** | Lint 规则、类型系统、编译器、自动化测试、CI | **确定性检查**，运行前直接把错误拦在门外 |
| **3. Verification** | 运行时验证（Runtime）、形式化验证（Formal） | 检查真实行为与关键不变量，确认 Agent 没理解偏 |
| **4. Prose** | Rules、Skills、`AGENTS.md`、Prompt | 依赖模型判断，需用 Evals 严格评估是否真有效 |
| **5. Human Review** | 人工代码审查 | **成本最高、最难扩展**，应收缩到审查关键证据 |

对照她在推文里整理的那份 **7 层工程实践清单**，整个体系其实一目了然：

1. **Codebase shape（让正确的写法顺手、错误的写法难写）**：善用类型系统与 refinement types，让非法状态根本无法表示；通过重构打造深层模块和清晰边界；跨仓库批量修改用操作语法树的 codemod，而不是脆弱的查找替换；果断删掉死代码和遗留 API，不给 Agent 抄错的机会。
2. **Static analysis（在跑起来之前就抓出问题）**：类型检查、自定义 lint 规则、格式化工具；架构与 import 边界检查、依赖规则；死代码与未使用 export 检测。
3. **Testing（在具体样例上检验行为）**：重集成与端到端测试（少堆脆弱的单元测试）；snapshot / golden tests；property-based testing 与 fuzzing；model-based、differential testing（比对两套实现）与 contract tests；甚至用 mutation testing 去反过来检验你的测试是不是真能抓到 bug。
4. **Formal methods（对所有可能输入做数学级证明）**：用 TLA+ 做状态机模型检查，用 Lean / Coq 做证明助手，用 Z3 等 SMT solver 与契约式设计（design by contract）。
5. **Runtime（核查生产与真实运行里到底发生了什么）**：运行时校验、断言与不变量检查；确定性仿真测试（如 FoundationDB 和 Antithesis 的做法）与 record & replay；可观测性、tracing、feature flags 与金丝雀发布。
6. **The feedback loop（把上述所有能力接进 Agent 闭环）**：CI 门禁、确定且可复现的构建、沙箱环境、极速测试循环与 Evals。
7. **Agent judgment（只有工具实在做不了的事，才留给自然语言）**：Rules、Skills、Prompt 与人工审查。

这张清单背后有一句极戳要害的话：**把 Agent 的判断尽量推向确定性，不仅结果更可预测、Token 效率高得多（因为校验靠你自己的代码和工具链完成，不用反复让大模型用推理去猜），而且你完全不会被任何厂商的专有产品锁定——因为这套“工厂”就是你自己的代码。**

至于最后那一小层非得靠自然语言（Rules / Skills）做判断的部分，也绝不能凭感觉往里堆，而应该跑 **Evals** 去做严格对照，确认它们到底是在帮忙，还是在拖后腿。

---

## 三、代码即记忆：为什么“园艺思维”决定了 Agent 的上限

整场演讲里最让我拍案叫绝的，不是宏大叙事，而是 Lauren 从 Cursor 和 Grok Bot 两个真实大型客户端项目里踩出来的几个血淋淋的例子。

### 1. 代码库是 Agent 最大的输入，临时补丁会像杂草一样蔓延

Lauren 用了一个很形象的比喻：**以前我们一天 review 三个同事的 PR，现在面对的是每天 300 个由 Agent 涌进来的 PR。代码像活物一样高速生长，工程师的工作越来越像“园艺（Gardening）”——你的架构约束是混凝土骨架，新代码顺着它长，而你得不断拔掉杂草。**

为什么非拔不可？因为**代码库本身就是 Agent 看到的最大的上下文（Code is memory）**。只要你在仓库里留了一个权宜之计（workaround），下一个 Agent 读代码时就会以为这是项目里“约定俗成的正统写法”，于是照抄一遍；抄的人越多，它看起来越像规范，最后彻底失控。

她举了个在 Cursor 时期真实发生的惨案：

- **9 月 9 日**：有个 Agent 为了修一个界面闪烁问题，随手塞了一句 `setTimeout(() => release(id), 0)`，并在旁边留下注释 `// release later, in case it comes back`（理由是“彻底修的话改动太大”）；
- **10 月 3 日**：这个零延迟定时器补丁被复制到共享模块里；
- **10 月 17 日**：短短一个多月，代码库里长出了 **183 个定时器**。

![Quick fixes considered harmful：一个零延迟 setTimeout 临时补丁在一个多月内扩散成 183 个定时器](/img/in-post/2026-12-19-poteto-slop/05-quick-fixes-183-timers.webp)

大量 `setTimeout`、`requestAnimationFrame` 和 `requestIdleCallback` 在后台疯狂创建和销毁，本质上是在给 VS Code 的命令式风格和 React 的声明式风格之间的架构冲突打补丁；结果频繁触发 JavaScript 的 Major GC，把整个客户端拖得卡顿不堪。

### 2. 需要“微妙拿捏”的 API，注定会长出 Slop

**“Nuance tends to lead to slop — just design better APIs.”** 这页 PPT 我盯了很久。

最经典的例子就是 React 的 `useEffect`。它当然有合理用途，但业内常调侃“用好 `useEffect` 需要一个博士学位”——它极度依赖开发者对边界和时机的微妙判断。人类工程师尚且容易写烂，Agent 更是屡用屡错。

在为 Grok Bot 打造的客户端框架 **Dune**（她形容它像 Electron 版的 Next.js）里，团队没有选择在 `AGENTS.md` 里苦口婆心写三大段“何时该用、何时不该用 `useEffect`”，而是**直接在业务代码里彻底禁掉 `useEffect`**，只允许框架内部极少数底层 API 使用。一刀切完，这一整类问题就从代码审查里永久消失了。

另一个同样干脆的设计是**用目录结构直接给 Agent 传递上下文**。以前在 Electron 应用里，Agent 经常一不小心把主进程（main）的代码 import 进渲染进程（renderer），跑出一堆长任务把界面卡死。在 Dune 里，他们直接把顶层目录明明白白命名为 `electron-main/` 和 `electron-renderer/`，公共类型统一放进 `shared/`，再配合依赖图分析器和 Lint 规则彻底禁止两个目录之间任何互相 import（连只引类型也不行）。目录名先给 Agent 提供了直觉上下文，即使 Agent 没看懂，静态检查也会立刻把它拦住。

### 3. 为什么他们禁掉了 99% 的注释，还严防 Agent 乱写 Markdown

这一段相当反直觉，但细想极其真实。

Lauren 发现 Agent 特别喜欢用代码注释和 Markdown 文档干两件坏事：
1. **给敷衍补丁写“免罪声明”**：上面那个 `setTimeout` 之所以能蔓延到 183 处，很大程度是因为每处补丁旁边都附了一段写得头头是道的注释，解释为什么这里“必须”这么凑合，骗过了后续所有 Agent；
2. **过度放大某次小纠偏**：你随口提醒它一句特例，它反手写进 Markdown，从此当成不可违背的铁律。

而且注释最大的问题是**它不可强制执行（not enforceable）**——很快就会过期，人懒得看，写得再语重心长也拦不住下一个 Agent 犯同样的错。

所以 Grok Bot 团队采取了一个非常激进的做法：**禁掉 99% 的代码注释**（代码库里的注释从 7 月 31 日的 **65,824 条**一路清到了演讲时的 **1,227 条**）。取而代之的，是把原本想写在注释里的提醒，统统变成**带着清晰报错指引的 Lint 规则**——平时不占上下文，只有在 Agent 真的踩雷那一刻才弹出来，明确告诉它去修根因而不是打补丁。

![Comments are liabilities：代码库注释从 65,824 条清理至 1,227 条](/img/in-post/2026-12-19-poteto-slop/06-comments-are-liabilities.webp)

从 7 月到 11 月 1 日，他们的自定义 Lint 规则从 **7 条**一路涨到了 **167 条**。**每纠偏 Agent 一次，就把它固化成一条确定性检查，或者干脆改掉容易犯错的 API。** 这样做久了，你会发现人工 Code Review 里要操心的事越来越少，最后大部分常规 PR 都可以放心交给 Agent 自己合入。

![Whenever you correct your agent：自定义 Lint 规则从 7 月的 7 条阶梯式增长到 11 月的 167 条](/img/in-post/2026-12-19-poteto-slop/07-lint-rules-167.webp)

---

## 四、70% 的 Token 花在验证上：测试与形式化验证的黄金时代

当代码规范和边界约束交给了架构与静态分析，人类审查的重点也随之转移了——从逐行盯着 diff，收缩成了**审查验证产物（verification artifacts）**：录屏视频、截图、状态流转图和形式化证明。

演讲里展示了他们正在叠加的几层验证手段：

1. **Runtime Verification + Feature Map + 专用 CLI**：
   仅仅让 Agent 能把程序跑起来还不够。如果你说“帮我改一下左侧边栏里那个小功能”，Agent 往往不知道怎么操作界面才能走到那个页面。Grok Bot 团队维护了一份站在用户视角的 **Feature Map**（类似应用的功能地图：有什么功能、用户怎么点进去、什么状态能证明它没坏），让人和 Agent 拥有同一套词表；同时在验证 Skill 里封装了基于 Chrome DevTools Protocol 的**专用命令行工具（CLI）**，Agent 每次验证直接复用这套经过测试的驱动去点击、快照、存 `proof.png`，省掉了大量摸索操作界面浪费的 Token。

![Runtime verification：Feature Map + 专用 CLI，让 Agent 驱动真实应用自证正确](/img/in-post/2026-12-19-poteto-slop/08-runtime-verification.webp)

2. **形式化验证（TLA+ 与 Lean）+ 基于属性的 UI 测试（Bombadil）**：
   运行一次软件录个视频，终究只能覆盖一条执行路径。于是他们把以前看起来“高不可攀”的重武器搬了出来：
   - 用 **TLA+** 给跨设备、跨平台的消息通知流建状态机模型，穷举检查在所有可能的状态组合下核心规则会不会被打破；
   - 用 **Lean** 给自研的虚拟化列表算法做数学证明，确保核心算法层面不会出现闪烁或抖动；
   - 用 **Bombadil** 对界面做基于属性的自动化探索测试（Property-based UI testing）。
   Lauren 也说得很克制：形式化验证不是银弹，它只是环境里的又一层防护网，但已经实打实帮他们抓出了不少肉眼极难发现的隐藏 Bug。

![Formal verification：用 TLA+ 检查状态机完备性，用 Lean 证明核心算法实现](/img/in-post/2026-12-19-poteto-slop/09-formal-verification.webp)

3. **产品意图的对齐**：
   哪怕测试全绿，还有一个问题绕不开——Agent 到底有没有理解你真正想要的交互逻辑？为此她在 `pstack` 里做了 `/statechart` Skill，把实现从用户视角可视化成状态机，和截图、录屏摆在一起审，一旦某个状态跳转不符合预期，一眼就能指出来。

让我印象极深的一个数字来自演讲里引用的工程师 Cindy Sridharan（`@copyconstruct`）：半年前她还吐槽合入的 AI PR 里潜伏着各种隐蔽 Bug，修起来比自己写还慢；半年后她补齐了验证体系，现在的日常 Token 消耗里，**70% 都花在验证补丁上，只有 20%–30% 花在生成代码上**。Lauren 当场确认，她自己的 Token 分配比例也差不多如此。

她有句话总结得特别漂亮：**这些测试与验证方法其实没有一个是新发明，全都是软件工程里早就存在的老家伙；只是以前理解、编写和维护它们的成本太高，绝大多数团队用不起。而 Agent 把测试与验证的维护成本打下来了——我们正在进入一个软件测试与验证的黄金时代。**

---

## 五、别去自动化一个烂循环：先修内环，再谈外环

演讲最后，Lauren 给所有急着“搭建软件工厂、一把梭哈全自动”的团队泼了一盆极清醒的冷水：

> **Don't automate a bad loop.（千万别去自动化一个糟糕的循环。）**

![Don't automate a bad loop：先从低信任循环升级到高信任循环，再挂接自动触发器扩展为“工厂”](/img/in-post/2026-12-19-poteto-slop/10-dont-automate-bad-loop.webp)

如果你的内循环本身就在不断产出糊弄代码，你在外层套上自动化触发器、拉起几百个云端 Agent 并行狂跑，得到的不会是产能奇迹，而是**成倍放大的垃圾代码，以及飞速燃烧的修复 Token 账单**。

正确的顺序非常朴素：
1. 先把 Agent 反复犯的错变成 Lint 规则，拦住新增；
2. 顺手清掉仓库里旧的反模式，别让下一个 Agent 继续照抄；
3. 把验证闭环建扎实，让 Agent 能自己跑起来、自己查错、自己拿出证据。

只有等这个**内循环（Inner Loop）**本身已经“默认靠谱”了，再去接**外循环（Outer Loop）**的自动化才真正有威力。比如 Grok Bot 团队现在每切一个新版本，系统就会自动拉起云端 Agent 项目，像真实用户一样对整个构建版本做全量 Fuzz 探索测试，抓到 Bug 后自动提修复 PR、甚至直接 **Automerge**。

听起来很疯狂，但敢这么干的底气，全来自前面六个月在 Dune 框架、167 条 Lint 规则和多层验证体系上一点点攒出来的确定性。

---

## 六、落回我自己的几点共鸣

看完这条推文和这场演讲，我最大的感觉是**和自己过去几个月踩出来的体感严丝合缝地对上了**。

之前在整理 [8 月关于 Dynamic Flow 的复盘](/2026/08/25/dynamic-flow-agent-boundaries-and-context/) 和 [10 月与大模型研发朋友的深聊](/2026/10/11/llm-capability-self-iteration-dialogue/) 时，我就反复意识到两件事：一是纯靠自然语言写越来越长的 Prompt / Rules / Skills，边际收益递减得极快，还很容易被模型当成噪声或拖慢节奏；二是个人和团队真正能沉淀下来的长期护城河，其实不是“写了多花哨的提示词”，而是**可复用的确定性约束、可运行验证的沙箱环境，以及清晰的验收标尺**。

Lauren 的倒金字塔，相当于把这件事在大型工程实践里画出了最清晰的坐标系。

当然，对于我自己的独立工具或中小规模项目，没必要一上来就硬套 TLA+ 或上百个云端并发 Agent，但有四条完全可以立刻落到日常开发里的动作：

1. **忍住往 `AGENTS.md` 里顺手加规则的冲动**：每次发现自己又在纠正 Agent 同一个毛病，先停三秒问一句——这件事能不能改成更难用错的 API、类型约束、目录边界，或者一条 20 行的自定义 Lint / 检查脚本？
2. **定期给代码库“除草”**：做完重构或者换了方案，旧的兼容代码、废弃脚本、临时补丁第一时间删干净，不让它们留在仓库里误导下一轮 Agent。
3. **把验证脚本和 Feature Map 当一等公民维护**：就像我现在给个人网站维护的那套自动校验脚本一样，让 Agent 改完之后必须能自己拉起服务、跑完所有路由和关键交互检查、拿出真凭实据再交活，把 Token 花在验证上比花在反复返工上划算得多。
4. **少追玄乎的新名词，多磨自己的代码底座**：所谓“软件工厂”也好，其他层出不穷的新概念也罢，扒掉包装之后，核心还是同一件事——**最好的工厂，从来不是买来的黑盒产品，而是你用自己的代码、测试与约束一点点长出来的工程底座。**

---

### 参考资料

- 原推文：[Lauren Tan (@poteto) on X — about "software factory"](https://x.com/poteto/status/2130046873268334977)
- 完整演讲视频：[All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI (YouTube)](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- 官方章节笔记与逐字稿：[AI Engineer Talks — All Code Is Slop (Except Mine)](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- 演讲中提到的开源插件套件：[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)
