## 开场：为什么「别人的代码都是 slop」

**SECTION_NOTE**
- 举手互动：谁看过别人的代码并觉得「全是垃圾」——讲者自己也一样
- 上个月个人推了 3,000 个 PR 进生产；agent 时代人人都能是「编码机器」
- 论点：元问题是在产能暴涨时维持甚至提高质量；靠的不是「软件工厂」，而是投资 agent 环境、建立可验证的信任
**END_SECTION_NOTE**

![赞助商页：AWS、Devin、Databricks、Exa 与 Factory、Sonar（可直接跳过）。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide01.webp)

![标题页：「所有代码都是垃圾（除了我写的）」，署名 poteto（aka Lauren Tan），Grok Bot @ SpaceXSI。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide02.webp)

**[00:01 – 00:28]**
**EN:** [music] All right. Um, so again, I'm my name is Poteto. Uh, I work on Grok Bot at SpaceXSI. And can I ask you a quick show of hands? How many of you have ever looked at code that somebody else wrote and you thought that's all slop?
**中文：** 好，那我再自我介绍一下：我叫 Poteto，在 SpaceXSI 的 Grok Bot 团队工作。先请大家举个手——有多少人曾经看别人写的代码，心里想「这不全是垃圾（slop）吗」？

**[00:28 – 00:36]**
**EN:** Well, I have too. But today, I'm going to convince you that you can turn that slop into gold.
**中文：** 我也一样。但今天我想说服大家：这些垃圾是可以变成金子的。

![个人 PR 曲线：3 月 68 个 → 10 月 3,127 个，八个月合计 10,732 个；7→8 月从 1,113 翻倍到 2,401。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide03.webp)

**[00:42 – 00:52]**
**EN:** Uh, and so I did something crazy last month and I shipped 3,000 pull requests to production. Now, before agents, we never really cared about volume. uh except for the outliers.
**中文：** 上个月我干了件挺疯的事——往生产环境推了 3,000 个 PR。在有 agent 之前，我们其实不太在意「量」，只有极少数例外。

![「质量与数量」：人人都能成为编码机器，新的元问题是「快而不牺牲质量」。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide04.webp)

**[00:52 – 01:11]**
**EN:** And at my previous company, we call these people coding machines. People like Bret Taylor, who famously rewrote all of Google Maps uh in a weekend, just an insanely productive engineer. Uh and well, with agents, anyone can now be a coding machine. And my thesis is that the job of a software engineer, the meta
**中文：** 我上一家公司管这种人叫「编码机器」。比如 Bret Taylor——传说他一个周末重写了整个 Google Maps——那种产能高到离谱的工程师。而在 agent 时代，任何人都可以变成编码机器。我的核心论点是：软件工程师这份工作，它的元问题……

**[01:13 – 01:20]**
**EN:** of being a software engineer is figuring out how to maintain or even improve the quality of your code while massively increasing your productivity.
**中文：** ……这份工作的元问题，是在大幅提升产能的同时，如何维持、甚至提高代码质量。

![信任 vs agent 数量：头几个 agent 信任陡升，到数百上千个时趋平——她就是在这条曲线的「frontier」上工作。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide05.webp)

![低信任循环（agent 写、人查、问题回给 agent，多数人卡在这）对比高信任循环（agent 自己写、自己查）。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide06.webp)

**[01:20 – 01:39]**
**EN:** To get there, some people like to call this a software factory. Uh, but I like to keep it simple and I think of it as all about trust. not blind trust, but investing in your agents environment so you can trust that your agents are going to do the right thing. Now, it takes quite a lot of
**中文：** 为了走到这一步，有人喜欢把这事叫「软件工厂」。但我更愿意讲得朴素一点：本质上是「信任」。不是盲信，而是把资源投进 agent 的运行环境里，让你可以相信 agent 会做对的事。这需要相当多的……

**[01:42 – 01:59]**
**EN:** effort to get there. Um, and it took me 6 months to get to a point where I could ship thousands of pull requests, a lot of them in my sleep, but it's certainly possible and it will take you much less time than I did. So, let's start by talking about how we move from a low trust environment to a high trust one.
**中文：** ……投入。我花了六个月，才走到能一个月推几千个 PR 的状态，其中很多是在我睡觉时推的。但这条路一定走得通，而且你会比我快得多。所以先聊：怎么从一个「低信任」的环境，走到「高信任」的环境。

## 倒金字塔：工程时间该花在哪一层

**SECTION_NOTE**
- 最宽两层是确定性的：代码库（API/架构/重构）＋静态分析（lint/类型/编译器/测试/CI）
- 往下是验证（形式化 + 运行时）→ 文字层（rules/skills/AGENTS.md）→ 最小的人工评审
- 原则：能用代码表达的约束就不要写成文字，可复现性更高、也更值得信任
**END_SECTION_NOTE**

![Poteto 倒金字塔全图：codebase / static analysis / verification / prose / human review，成本向下递增。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide07.webp)

**[01:59 – 02:22]**
**EN:** So this inverse pyramid is how I think about where to spend time on your agents environment. The first two layers are deterministic. So using your code itself. So things like good API design architecture refactoring or using lint rules, type systems, compilers or you know different kinds of testing. And you can use both
**中文：** 这个倒金字塔，就是我判断「时间该花在 agent 环境哪一层」的方式。上面两层是确定性的，也就是靠代码本身：好的 API 设计、架构、重构；以及 lint 规则、类型系统、编译器、各类测试。

**[02:25 – 02:41]**
**EN:** of these layers together to constrain what agents can do and force them to do the right thing by default. Verification, both runtime and formal, are great tools to layer on to find bugs and check properties and the invariance in your system that you want to hold true and also help you check whether or
**中文：** 这两层结合起来，可以约束 agent 能做什么，让「做对的事」成为默认结果。再往下是验证——运行时验证与形式化验证——用来找 bug、检查你希望始终成立的性质与不变量，也能帮你确认……

![金字塔中层特写：verification（formal, runtime）夹在静态分析与文字层之间。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide08.webp)

**[02:44 – 02:52]**
**EN:** not the agent understood your goals and your intent. And then finally, you want to layer with a little bit of prose. So things like rules, skills, agents.md, things that
**中文：** ……agent 到底有没有理解你的目标和意图。最后再薄薄铺一层「文字」：rules、skills、AGENTS.md 这类东西——用于那些……

## 代码库是最大的输入：把工程当园艺

**SECTION_NOTE**
- agent 的输出取决于输入质量，代码库是它看到的最大输入之一
- 2024 年一次评 3 个 PR，现在像 300 个；每个工程师背后是几百上千个 agent
- 代码库与护栏是混凝土基础；workaround、反模式会被下一个 agent 当既定模式照抄——像花园里的杂草
**END_SECTION_NOTE**

![「代码就是记忆」：代码库是 agent 最大的输入之一，所以每次纠正都要变成可重跑的检查。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide09.webp)

**[02:56 – 03:15]**
**EN:** require judgment. But let's start with your codebase. Agents generate their outputs based on their inputs. And so the the quality of the input really matters. And it just so happens that your codebase is one of the largest inputs. So whenever you're correcting your agent, think about how you can make that a deterministic check
**中文：** ……仍需要人来判断的地方。但先从代码库说起。agent 的输出取决于它的输入，所以输入质量非常关键；而代码库恰好是它最大的输入之一。所以每次你纠正 agent 时，先想想能不能把这个纠正变成一次确定性检查，

**[03:17 – 03:24]**
**EN:** instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code and it lets you trust it more.
**中文：** 而不是往 rules 或 AGENTS.md 里再加一行——写进代码里可复现性高得多，你也才更敢信任它。

**[03:24 – 03:44]**
**EN:** And the analogy that I like to use is that your codebase is kind of like a garden. You know, code used to arrive a few pull requests at a time. And uh I remember going into work in 2024 and reviewing the three pull requests that my colleagues wrote and today that number is more like 300. So
**中文：** 我喜欢用的类比是：代码库就像一座花园。以前代码是一次几个 PR 地到来——我记得 2024 年去上班，评审同事写的三个 PR；今天这个数字更像是三百个。

**[03:48 – 04:01]**
**EN:** uh you know every engineer is now a team of hundreds or even thousands of agents and code is arriving so rapidly that it almost feels like a continuous stream and it almost feels organic like a living thing.
**中文：** 现在每个工程师背后都是一支几百甚至几千个 agent 的队伍，代码到来的速度快得像一条连续不断的流，甚至有点像有机体、像活的东西。

**[04:01 – 04:15]**
**EN:** And in this analogy, your codebase, the constraints that you impose, the guardrails that you put up are the concrete foundations that the new code that your agents write grow around just like uh the building in this picture.
**中文：** 在这个类比里，你的代码库、你施加的约束、你竖起的护栏，就是那些混凝土基础——agent 写的新代码会绕着它们生长，就像图里这栋楼。

![「每一次复制都让下一次复制更可能」：一个 workaround 长成一片，被当成既定模式。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide10.webp)

**[04:15 – 04:29]**
**EN:** And so in many ways, the job of being a software engineer is kind of becoming like gardening because code is the biggest input for agents. It means that any workarounds, um, anti-patterns, deprecated code, tech debt,
**中文：** 所以在很多方面，软件工程师的工作正在变成「园艺」——因为代码是 agent 最大的输入。这意味着任何 workaround、反模式、废弃代码、技术债……

**[04:33 – 04:47]**
**EN:** it's now likely to be just copied by the next agent since it looks like the established pattern in your codebase. And uh, it's like you have some weeds or pests growing in your garden and then they spread everywhere before you know it.
**中文：** ……现在都很可能被下一个 agent 原样照抄，因为在它看来那就是你代码库里的既定模式。就像花园里长出的杂草和害虫，一转眼就蔓延到到处都是。

![「是的，你有时还是该读代码」——因为留下来的代码就是下一个 agent 的范本。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide11.webp)

**[04:47 – 04:58]**
**EN:** So you want to make your codebase as pristine as possible so that agents are always copying the good stuff. All right, let's look at some real examples.
**中文：** 所以你要把代码库打理得尽可能干净，让 agent 永远在抄好的那部分。好，我们看几个真实例子。

## Dune：把反复出现的评审意见写进框架

**SECTION_NOTE**
- Dune 是自研客户端框架（「Electron 应用界的 Next.js」），价值在于内置约束与 lint
- useEffect 在产品代码中被禁，只允许在 Dune API 内部——需要细腻判断的东西往往生产 slop
- 用目录结构给上下文：electron-renderer / electron-main 两个顶层目录 + 依赖图分析器禁跨目录 import
**END_SECTION_NOTE**

**[04:58 – 05:18]**
**EN:** Uh so Dune is a client framework that we created for Grok Bot to implement this idea for organic architecture. It's not really that interesting technically. Uh you can kind of think of Dune as um kind of like Next.js for Electron apps. But the interesting part of Dune is that it has a lot of constraints and lint rules that we've
**中文：** Dune 是我们为 Grok Bot 自研的客户端框架，用来落实「有机架构」这个想法。它技术上其实没什么稀奇的——你可以把 Dune 理解成 Electron 应用界的 Next.js。但它有意思的地方在于，它内置了大量约束和 lint 规则，我们把……

![「细腻判断往往通向垃圾——那就把 API 设计好」：useEffect 就是反面教材。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide12.webp)

**[05:20 – 05:39]**
**EN:** encoded uh a lot of the lessons that we've learned building desktop applications. And one such lesson is that anything that requires nuance to use well often leads to slop. Uh you know your classic example is uh you know useEffect in React, right? It has its use cases uh but it's often misused. You know some
**中文：** ……构建桌面应用时学到的教训都编码进去了。其中一条是：任何「要用得好就需要细腻判断」的东西，往往都会生产垃圾。经典例子就是 React 的 useEffect。它确实有适用场景，但经常被误用。

**[05:41 – 06:02]**
**EN:** people joke that you need a PhD to use useEffect. Um and in other words, it really requires a lot of nuance to use it well and agents are not good at using it. Um so our solution has been to just ban it in product code and it's really only allowed in some places inside of Dune APIs and effectively this problem has now
**中文：** 有人开玩笑说，想用好 useEffect 得有个博士学位。换句话说，它需要大量细腻的判断，而 agent 恰恰不擅长这个。所以我们的做法是：在产品代码里直接禁用，只允许在 Dune API 内部的少数位置使用。结果这个问题……

**[06:04 – 06:12]**
**EN:** been categorically eliminated and we never need to catch that during code review again. Another interesting pattern that we use is context through directory structure.
**中文：** ……被类别性地消灭了，我们再也不用在代码评审里抓它。另一个我们常用的手法，是用目录结构来提供上下文。

**[06:12 – 06:24]**
**EN:** Uh so one anti-pattern that we saw with Cursor which is an electron app is that agents would often import main thread code into the renderer thread which would cause long tasks and jank.
**中文：** 我们在 Cursor（同样是个 Electron 应用）上看到的一个反模式是：agent 经常把主线程的代码 import 进渲染线程，导致长任务和卡顿。

![「目录结构也是一种上下文」：electron-renderer 与 electron-main 连类型都不许互引，公共类型走 shared/。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide13.webp)

**[06:24 – 06:47]**
**EN:** So in uh Grok Bot and in Dune we've made this very very conventional. Uh we have these two top level directories literally called electron renderer and electron main and imports between them are forbidden or banned by our dependency graph analyzer and some lint rules. And again you know these are simple lint rules to set up but it means
**中文：** 所以在 Grok Bot 和 Dune 里，我们把这个约定做得非常显眼：有两个顶层目录，字面就叫 electron-renderer 和 electron-main，两者之间的 import 被依赖图分析器和几条 lint 规则禁止。这些都是很简单的 lint 规则，但它意味着……

![「阻止 agent 写没人要的 markdown」：人问「依据呢」，机器人答「我编的」。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide14.webp)

**[06:49 – 07:09]**
**EN:** one less thing that we need to review and think about uh you know during code review. And then one more surprising thing that I've seen is agents using markdown. So things like documentation, uh, code comments, rules or skills, and they use this as a place to write down their justifications for not doing the right
**中文：** ……代码评审里少了一件要盯着、要思考的事。还有一个让我意外的现象：agent 会用 markdown——文档、代码注释、rules、skills——来给自己的「没做对的事」写辩护理由。

## 注释、定时器与「禁掉 99% 的注释」

**SECTION_NOTE**
- agent 会写辩护性 markdown，也会把小修正过度反应成铁律
- Cursor 定时器案例：setTimeout/rAF/rIC 糊住 VS Code 命令式与 React 声明式的架构冲突，引发 major GC 与卡顿
- Grok Bot 禁掉 99% 注释：会过时、没人读、不可执行、还留下逃生口；改用 lint 报错在违规当场指回根因
**END_SECTION_NOTE**

**[07:11 – 07:19]**
**EN:** thing, or I don't know if you've ever seen this, but they'll over rotate on some small correction that you made, and they treat it like a hard rule that can never be broken ever again.
**中文：** 或者不知道你们见没见过这种：你给了一个小修正，它就直接过度反应，把你那句话当成永远不可打破的铁律。

![「快捷修复有害」时间线：9/9 一个 setTimeout 补闪烁 → 10/3 被复制进共享模块 → 10/17 已经有 183 个定时器。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide15.webp)

**[07:19 – 07:38]**
**EN:** And here's another example from Cursor. So agents really loved using imperative timers. So things like setTimeout, requestAnimationFrame, requestIdleCallback. And they were using these as quick fixes because they were really patching over an architecture clash between uh VS Code's imperative style
**中文：** 再看 Cursor 的另一个例子。agent 特别爱用命令式定时器——setTimeout、requestAnimationFrame、requestIdleCallback——把它们当快速补丁，因为它其实是在糊一个架构冲突：VS Code 的命令式风格……

**[07:41 – 07:59]**
**EN:** and React's declarative style. So our choice of architecture actually made both the client and the agent performance much worse. And if you've ever done any performance work in JavaScript, you'll know that when you have tons of timers being rapidly created and destroyed causes a lot of uh major garbage collection, which causes a
**中文：** ……和 React 的声明式风格之间的冲突。结果我们的架构选择，反而让客户端和 agent 的性能都变得更差。如果你做过 JavaScript 性能优化就知道，大量定时器被快速创建、销毁，会引发频繁的 major GC，

![「注释是负债」：7 月 31 日 65,824 条注释，讲时只剩 1,227 条。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide16.webp)

**[08:01 – 08:18]**
**EN:** lot of lag and jank. Uh but the worst part is that agents wrote a lot of code comments like you can see in red here explaining why this quick fix was justified and before you know it, we had timers spreading everywhere and the you know the performance of the app really suffered.
**中文：** ……带来大量延迟和卡顿。但最糟的部分是：agent 还写了大量代码注释——就是图里标红的部分——解释这个快速修复为什么「合理」。不知不觉间定时器到处都是，应用性能严重受损。

**[08:18 – 08:38]**
**EN:** Now in Grok Bot uh we learned our lesson there and we decided to just ban 99% of comments uh because they go stale easily uh you know humans just really don't bother reading the comment slop anyway and again it gives an agent an escape hatch to justify not doing the right thing because it's hard. Um and
**中文：** 在 Grok Bot 我们吸取了教训，决定干脆禁掉 99% 的注释。原因是：注释很容易过时；人根本懒得读这些注释垃圾；而且它给了 agent 一个逃生口，用来给「因为难所以没做对」找理由。

**[08:41 – 08:52]**
**EN:** the worst part about comments though is that they're not enforceable. So what seems well-intentioned, you know, like I'm going to tell the next agent not to do something, never ends up actually being anything that you can trust. So in
**中文：** 但注释最糟的地方在于它不可执行。出发点是好的——「我要提醒下一个 agent 别这么干」——可它最终从来不是一个你能信任的东西。

**[08:56 – 09:08]**
**EN:** Grok Bot and in Dune, uh we now have lint rules that give uh good and very helpful error messages telling the agent to fix the root cause, the real problem, uh rather than just patch around it.
**中文：** 所以在 Grok Bot 和 Dune 里，我们现在用 lint 规则给出清晰、有用的报错信息，明确告诉 agent 去修根因、修真正的问题，而不是绕着它打补丁。

**[09:08 – 09:27]**
**EN:** And so our general principle is that every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture. And if you do this enough times, you'll find that you have just less things to look out
**中文：** 我们的一般原则是：每一次纠正 agent，都要把它转化成某种确定性检查；或者去想怎么通过更好的 API 设计、更好的架构，在代码层面彻底消除这个问题。这样做足够多次之后，你会发现要盯着的东西越来越少。

![「每当你纠正 agent」：lint 规则从 7 月的 7 条爬到 11 月的 167 条——每条纠错都变成一条规则或一次根因消除。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide17.webp)

**[09:29 – 09:38]**
**EN:** for in code review. And at some point you realize there's nothing left to review and you can just let agents merge their most of their own pull requests.
**中文：** 到某个时刻你会意识到：已经没什么可评审的了，你可以让 agent 自己合并它的大部分 PR。

## 验证：让 agent 自己跑起来并证明它做对了

**SECTION_NOTE**
- 评审收缩成「看验证产物」：视频、截图、状态机图、形式化结论
- 运行时验证 = 自己跑代码 + 人类调试工具（CDP）；feature map 给共享词汇，自定义 CLI 省 token 且可测
- 形式化验证：TLA+ 查关键流程、Lean 验证虚拟化库、Bombadil 做 UI 属性测试；「抓到不少 bug，但不是万能药」
**END_SECTION_NOTE**

**[09:38 – 09:58]**
**EN:** All right. Uh moving on. Verification is also a really big part of how we make our agents more autonomous and also increase our confidence and trust in their work. And our code review process has now really shrunk into looking at verification artifacts instead. So things like videos, screenshots, diagrams, formal verification.
**中文：** 接着往下。验证也是让 agent 更自主、同时让我们更信任它们工作的重要一环。现在我们的代码评审，其实已经收缩成「看验证产物」——视频、截图、图、形式化验证结果。

**[09:58 – 10:17]**
**EN:** Um, and the most basic example of this is runtime verification. Uh, which is just a fancy way of saying giving your agent a way to run the code for itself and use debugging tools that you know, human developers use as well, like the Chrome DevTools protocol. Um, in our runtime verification skills, we have
**中文：** 最基本的例子是运行时验证——说白了就是给 agent 一条路，让它能自己把代码跑起来，并用人类开发者也在用的调试工具，比如 Chrome DevTools Protocol。在我们的运行时验证 skills 里，有一个东西叫……

**[10:19 – 10:33]**
**EN:** this thing that we call a feature map. And that's basically kind of like a site map of all of the features that are available in your application from the user's point of view. And so with this, agents don't need to guess when you say, you know, the thingy in the left sidebar. It gives you some shared
**中文：** ……feature map（功能地图）。它大概相当于一张站在用户视角的站点地图，列出应用里所有功能。有了它，当你说「左边栏那个东西」时，agent 不用猜。它给了双方一套共享的……

![运行时验证 = 功能地图 + CLI：`app aria-click --accessible-name "Settings"` / `app snapshot` / `app screenshot proof.png`。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide18.webp)

**[10:35 – 10:46]**
**EN:** vocabulary. And we also make use of custom CLIs inside these skills so that uh agents can reuse the CLI and the driver every time which cuts down on token usage and is also testable.
**中文：** ……词汇表。我们还会在 skills 里内置自定义 CLI，让 agent 每次都复用同一个 CLI 和 driver——既省 token，也可测试。

![形式化验证：TLA+ 建状态机模型并检查规则成立；Lean 写代码证明并检查每一步逻辑。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide19.webp)

**[10:46 – 11:06]**
**EN:** Um and then recently we've also started looking at formal verification. Uh so we now use TLA+ to do some model checking of major user flows such as uh notifications across multiple devices and platforms. Uh we use Lean as well for proving certain algorithms. Uh for example, we have our own we wrote our
**中文：** 最近我们也开始试形式化验证。现在用 TLA+ 对主要用户流程做模型检查，比如跨设备、跨平台的通知；也用 Lean 证明某些算法。

**[11:08 – 11:16]**
**EN:** own custom virtualization library and we use Lean there to check that we don't have you know flickering or jittering problems. Um and we're still experimenting with this approach.
**中文：** 比如我们自研的虚拟化列表库，就用 Lean 去验证不会出现闪烁或抖动问题。这套方法我们还在实验阶段。

**[11:16 – 11:33]**
**EN:** Overall it seems very promising. Uh we've already found quite a few bugs uh with formal verification. Um but it's certainly not a silver bullet and we're treating it as another tool, another layer in our agents uh environment.
**中文：** 总体来看很有前景——形式化验证已经帮我们找到不少 bug。但它绝不是万能药，我们只把它当作 agent 环境里又一个工具、又一层。

**[11:33 – 11:48]**
**EN:** Uh and then this is a very fast video but uh another thing that we just started looking at is property based testing as well for UIs. Uh so we use this library called Bombadil. Um and this has also caught a few UI bugs for us already.
**中文：** 然后这段视频放得很快——另一件我们刚开始试的事，是对 UI 做基于属性的测试（property-based testing）。我们用的库叫 Bombadil，它已经帮我们抓到几个 UI bug。

## 70% 的 token 花在验证上

**SECTION_NOTE**
- Cindy Sridharan 的转折：六个月前不敢信任 agent，缺的是验证流程；现在 70% token 用于验证，20–30% 用于生成
- 这些技术都不新，只是过去太贵（难懂、难写、难维护），agent 把成本压了下来
- 验证还能回答「产品应该怎么工作」；statechart skill 把状态机按用户视角可视化，配合视频/截图评审
**END_SECTION_NOTE**

![Cindy Sridharan（5 月 15 日）：多个 AI 生成的 PR 带着隐蔽 bug 被合入，修它们多花了好几天和大量人工验证。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide20.webp)

**[11:48 – 12:03]**
**EN:** Okay. Okay, so zooming out, I saw this tweet from Cindy and six months ago she said that she was talking about not being able to trust her agents because of subtle bugs that were getting merged.
**中文：** 好，往外拉一层。我看到 Cindy 的一条推文：六个月前她说，自己没法信任 agent，因为一些很隐蔽的 bug 被合进了主干。

![Cindy 的 11 月 5 日复盘：六个月前缺的就是验证流程；如今 70% 的 token 花在验证补丁，仅 20–30% 用于生成。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide21.webp)

![她的测试矩阵（重绘版）：上线前 20 项、部署、发布、发布后各阶段分别该跑什么。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide22.webp)

**[12:03 – 12:20]**
**EN:** And really what was missing for her in being able to trust her agents was the verification process. And now 6 months later, she says that 70% of her daily tokens go into verification. And I'd say that that tracks with what I see as well, that most of my token usage goes to verification.
**中文：** 她当时缺的，正是验证流程。六个月后她说，现在每天 70% 的 token 都花在验证上。这跟我的观察一致——我大部分的 token 也花在验证上。

![同一张矩阵的另一版：上线前/部署/发布/发布后四栏并列。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide23.webp)

**[12:20 – 12:39]**
**EN:** And if you really look closely at our process, none of these things here are new or novel techniques that we've never had before. These are just good software engineering tools, but ones that might have been prohibitively expensive to use before as they were hard to understand or write or maintain. But agents drastically cut
**中文：** 如果仔细看我们的流程，这里没有任何一项是前所未见的新技术。它们都只是好的软件工程工具，只不过过去用起来的成本高到不现实——难理解、难写、难维护。

**[12:42 – 12:50]**
**EN:** this cost down. And really, we're entering a golden age of software testing and verification because agents let us test everything to a much greater degree than used to be economical.
**中文：** 而 agent 把这个成本大幅压了下来。说真的，我们正在进入软件测试与验证的黄金时代——agent 让我们能把一切测到远超过去经济上可行的程度。

**[12:50 – 13:09]**
**EN:** And then formal verification can also help you better reason about how your product should work and whether your agents really understand your intent and goals. Uh I made this new skill called statechart uh in my plug-in pstack uh which helps you visualize state machines from uh from the user's point of view.
**中文：** 形式化验证还能帮你更好地推理「产品应该怎么工作」，以及 agent 是否真的理解你的意图和目标。我在自己的插件 pstack 里做了一个叫 statechart 的 skill，可以把状态机以用户视角可视化出来。

![「ok so what」——从「怎么评审」转向「回报是什么」。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide24.webp)

**[13:12 – 13:29]**
**EN:** Uh, and I find this much easier to review alongside the videos and screenshots that we provide. Um, and so that's been great. Sorry for the flashbang. Uh, okay. Now, let's look at what the promised land looks like. What do you get in return for all of this, uh, you know, investment?
**中文：** 配合我们提供的视频和截图一起看，评审起来轻松很多，效果很好。（抱歉刚才那下闪屏。）好，现在来看看「应许之地」长什么样——这些投入，回报是什么？

## 一万一千个 PR 之后

**SECTION_NOTE**
- 团队一个月 11,000 个 PR，约每天一个稳定版；十月约 227 人至少提交一个 PR
- 回滚比例反而下降、稳定在 0.5% 左右（只计回滚，后续 PR 修掉的 bug 不计入）
- 性能相比发布时全面提升：启动、输入、开新会话、切会话更快（仍是 Electron，自认有天花板）
**END_SECTION_NOTE**

![团队 PR 曲线：6 月 809 → 10 月 10,926，五个月合计 23,370；十月一个月占近一半。](https://yangtongxueruc.github.io/yang-collection/ep/lauren-tan-all-code-is-slop/slides/slide25.webp)

**[13:29 – 13:50]**
**EN:** So, on the Grok Bot team, our velocity is uh, taking off and rapidly increasing. And last month, our team shipped a ridiculous 11,000 pull requests to production, which is a wild number. And our pace of releasing the client has also increased. And we cut a new stable version about once a day.
**中文：** 在 Grok Bot 团队，我们的交付速度正在起飞、快速上升。上个月团队往生产推了 11,000 个 PR——这个数字很离谱。发布节奏也变快了，大概每天切一个稳定版。

**[13:50 – 14:06]**
**EN:** And then the core team is also shipping much more. And we also have uh a lot more casual or drive by contributors who don't always have a lot of context uh but they're also contributing. Um, and in October we had about 227 people who
**中文：** 核心团队交付得更多；同时也有更多「顺手提交」的贡献者——他们未必有多少项目上下文，但同样在贡献代码。十月份大约有 227 个人……

**[14:10 – 14:19]**
**EN:** contributed at least one pull request. So despite this velocity accelerating, you might be thinking to yourself like, isn't this going to be chaos? You know, isn't this going to be a bunch of slop?
**中文：** ……至少提交了一个 PR。速度涨成这样，你可能会想：这不会变成一团乱吗？不会变成一堆垃圾吗？

**[14:19 – 14:40]**
**EN:** But actually, the number of uh PRs that get reverted has actually gotten lower on a relative basis and it's steady at about half a percent. But I think the really interesting thing about this shipping pace and this volume of pull requests is that the performance of Grok Bot has stayed not just stable but has improved on multiple dimensions
**中文：** 但事实上，被回滚的 PR 占比反而下降了，稳定在 0.5% 左右。我觉得这波交付速度与 PR 量真正有意思的地方在于：Grok Bot 的性能不只是稳定，而是在多个维度上都有提升，

**[14:42 – 15:01]**
**EN:** compared to when we launched. So startup typing, opening new chats, switching chats, all of this has gotten faster and keep in mind Grok Bot is still an Electron app for now. Uh so there is a ceiling, right? But it's already much faster than many other agent UIs out there. And for an Electron app with this
**中文：** 相比刚发布时——启动、输入、开新会话、切会话，全都更快了。别忘了 Grok Bot 目前仍然是 Electron 应用，是有天花板的；但它已经比市面上很多 agent UI 快得多。对一个 Electron 应用来说，在这么高的……

**[15:05 – 15:21]**
**EN:** high velocity and this many people contributing, I'd say that's pretty good. So before you jump into building out a software factory and you know automating everything that you can, whenever you correct your agent, try and do it by improving your codebase first. you know, start with a lint rule to prevent new
**中文：** ……交付速度和这么多人参与的情况下，我觉得这相当不错了。所以在你们冲进去建「软件工厂」、把能自动化的全自动化之前——每次纠正 agent 时，先试着从改进代码库入手：先用一条 lint 规则防止……

## 行动顺序：先修地基，再谈自动化

**SECTION_NOTE**
- 顺序：lint 阻止扩散 → 清理旧模式 → 验证做扎实 → 再自动化外层循环
- 内层循环在生产 slop 时，自动化只会放大 slop，并吞掉更多 token
- 地基做好后：切版本自动起 Cursor 项目模糊测试、按 bug 开 PR 并 automerge，因为 PR 默认就是好的
**END_SECTION_NOTE**

**[15:23 – 15:29]**
**EN:** occurrences of anti-patterns and then clean up those uh old patterns as well and then make sure that your verification story is really strong.
**中文：** ……反模式再次出现；然后也把那些旧的坏模式清理掉；再确认你的验证体系足够扎实。

**[15:29 – 15:46]**
**EN:** A lot of this work is a prerequisite to automation anyway. And if your inner coding loop uh produces slop, then automating that loop just produces more slop and you need to throw more and more and more tokens at the problem, which we all know is very expensive.
**中文：** 这些工作本来就是自动化的前提。如果你的内层编码循环本身在生产垃圾，那么把它自动化只会生产更多垃圾，你还得往这个问题里砸越来越多的 token——我们都知道那有多贵。

**[15:46 – 16:07]**
**EN:** And once you've made these investments into you know code into your codebase static analysis runtime and formal verification you'll start to find that many things become possible with these foundations and that you can really easily build your own factory on top of these foundations and when you're ready is a great way to
**中文：** 而一旦你在代码库、静态分析、运行时与形式化验证上做了这些投入，你会发现很多事在这些地基之上都变得可能——你可以在上面轻松搭起自己的「工厂」。等你准备好的时候……

**[16:09 – 16:18]**
**EN:** build that uh outer loop. We have tons of connectors, routines that can kick off cursor cloud agents and projects uh which let you orchestrate hundreds or even thousands of agents.
**中文：** ……那是一种搭「外层循环」的好方式。我们有很多 connectors、routines，可以拉起 Cursor 云端 agent 和项目，让你能编排几百甚至几千个 agent。

**[16:18 – 16:37]**
**EN:** And as a quick example, you know, whenever we cut a new release now, Grok Bot will automatically spin up a new cursor project for us that will fuzz the entire application, the entire build, and it will find bugs uh by running the app and using it like a real user. And then it's going to open fixed PRs for each of those bugs that it finds
**中文：** 举个简单例子：现在每次切新版本，Grok Bot 都会自动起一个 Cursor 项目，对整个应用、整个构建做模糊测试——它像真实用户那样使用应用来发现 bug，然后为每个 bug 开一个修复 PR，

**[16:39 – 16:52]**
**EN:** and it's going to automerge it as uh crazy as that sounds. And that's because our code base is good enough that pull requests tend to just be good by default. And most product code that we land no longer really requires deep human review.
**中文：** 然后自动合并——听起来很疯狂。之所以敢这么做，是因为我们的代码库足够好，PR 默认就是好的；我们落地的绝大多数产品代码，已经不再需要深度人工评审。

**[16:52 – 17:12]**
**EN:** So when you have solid foundations and good organic architecture, you can turn slop into gold and you can ship with high quality uh high velocity without compromising on quality. My name is Poteto, also known as Lauren. Thanks you again for listening to my talk.
**中文：** 所以当你有扎实的地基和好的有机架构，你就能把垃圾变成金子——高速交付，同时不牺牲质量。我叫 Poteto，也叫 Lauren。再次感谢大家听我的分享。